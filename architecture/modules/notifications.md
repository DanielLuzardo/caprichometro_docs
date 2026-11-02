# Arquitectura de Notificaciones y Temporizador — Caprichómetro

Este documento describe la arquitectura técnica del temporizador de 5 minutos y el sistema de notificaciones locales push para Android e iOS.

---

## 1. Regla de Negocio

* Toda duda publicada en Caprichómetro tiene una ventana de votación cerrada de **exactamente 5 minutos** (`5 * 60 * 1000L = 300.000 ms`).
* **Notificación de Inicio (Creación de duda):**
  Al pulsar *Publicar*, la aplicación emite una notificación local inmediata confirmando el inicio de la votación:
  > **Título:** *¡Duda en marcha! ⏳*  
  > **Texto:** *Ya queda menos para saber si es un capricho o no. ¡Tus amigos tienen 5 min!*
* **Notificación de Cierre (Fin de votación):**
  Al cumplirse los 5 minutos exactos (calculados con `triggerTime = caprice.timestamp + 300.000 ms`), la app notifica la finalización tanto si el usuario está en la app como si está en segundo plano o con la pantalla bloqueada:
  > **Título:** *¡Votación cerrada!*  
  > **Texto:** *Tus amigos ya han opinado sobre: "[pregunta]". Entra a ver el veredicto final.*
* Al pulsar la notificación de cierre, la app se abre directamente en la pantalla de veredicto (`ResultScreen`).

---

## 2. Diagramas del Flujo y Caso de Uso

### A. Flujo de Componentes y Alarma

```text
[ 👤 Usuario crea duda ]
         │
         ▼
[ 📱 ActivePollScreen ]
         │
         ├────────────────────────────────────────┐
         │ (1. Programa alarma a +5 min)          │ (Temporizador visual 05:00)
         ▼                                        ▼
[ ⏰ PollNotificationScheduler ]            [ ⏱️ Cuenta atrás en pantalla ]
         │                                        │
         │ (Registra PendingIntent en SO)         │
         ▼                                        │
[ 🤖 AlarmManager (Sistema Operativo) ]           │
         │                                        │
    ═════╪════════════════════════════════════════╪═════════════════════════
         │ [ Móvil bloqueado / App en segundo plano ]
    ═════╪══════════════════════════════════════════════════════════════════
         │
         │ (2. Transcurren los 5 minutos exactos)
         ▼
[ 📡 PollExpiredReceiver ] (BroadcastReceiver en background)
         │
         │ (3. Construye notificación con canal prioritario)
         ▼
[ 🔔 PollNotificationHelper ]
         │
         │ (4. Despacha aviso push al usuario)
         ▼
[ 📲 Notificación Emergente: "¡Votación cerrada!" ]
         │
         │ (5. El usuario pulsa la notificación)
         ▼
[ 🏁 ResultScreen ("El veredicto") ]
```

### B. Diagrama de Secuencia del Caso de Uso

```mermaid
sequenceDiagram
    autonumber
    actor Usuario
    participant App as App (ActivePollScreen)
    participant Sistema as Sistema Operativo (Alarma)
    participant Notif as Gestor de Notificaciones
    participant Veredicto as Pantalla de Veredicto (ResultScreen)

    Usuario->>App: Publica o entra en su duda activa
    App->>Sistema: Programa alarma a los 5 minutos exactos (+300.000 ms)

    Note over Usuario,Sistema: El usuario minimiza la app o bloquea el móvil

    Sistema-->>Notif: Suena la alarma en el minuto 5
    Notif->>Usuario: Muestra notificación emergente: "¡Votación cerrada!"
    Usuario->>Veredicto: Pulsa la notificación y entra a ver el veredicto final
```

---

## 3. Implementación Técnica en Android

Bajo la **Arquitectura Hexagonal**, los componentes del sistema operativo residen en `infrastructure/notification/`:

1. **`PollNotificationScheduler.kt`:**
   - Calcula un `requestCode` estable derivado de la hora (`timestamp`) y el texto de la duda, impidiendo duplicar alarmas cuando Firebase actualiza el ID local por el ID remoto.
   - Utiliza `alarmManager.setAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, ...)` para despertar al dispositivo incluso en reposo (Doze mode) sin requerir permisos especiales ni intrusivos.
2. **`PollExpiredReceiver.kt`:**
   - `BroadcastReceiver` no exportado (`android:exported="false"`), sin consumo de recursos en segundo plano. Se activa únicamente cuando vence el temporizador.
3. **`PollNotificationHelper.kt`:**
   - Registra el canal de alta importancia `caprice_poll_channel`.
   - Utiliza un identificador fijo `NOTIFICATION_ID = 1001` para que cualquier reemisión actualice la notificación en lugar de apilar tarjetas duplicadas en la barra del sistema.
   - Envuelve el despacho en un bloque seguro `try-catch (SecurityException)`.
4. **`ActivePollScreen.kt`:**
   - Utiliza claves estables en `LaunchedEffect(caprice?.timestamp, caprice?.question)` para ejecutar la programación una sola vez al entrar en la pantalla.

---

## 4. Guía de Equivalencia para iOS (UserNotifications)

Para mantener la experiencia idéntica entre plataformas, la implementación en `Caprichometro-iOS` debe utilizar el framework nativo `UserNotifications`:

1. **Solicitud de Permiso:**
   ```swift
   UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .sound, .badge]) { granted, error in }
   ```
2. **Programación del temporizador:**
   ```swift
   let content = UNMutableNotificationContent()
   content.title = "¡Votación cerrada!"
   content.body = "Tus amigos ya han opinado sobre: \"\(caprice.question)\". Entra a ver el veredicto final."
   content.sound = .default

   let remainingSeconds = max(1, (caprice.timestamp + 300_000 - Int64(Date().timeIntervalSince1970 * 1000)) / 1000)
   let trigger = UNTimeIntervalNotificationTrigger(timeInterval: TimeInterval(remainingSeconds), repeats: false)
   let request = UNNotificationRequest(identifier: "caprice_poll_notification", content: content, trigger: trigger)

   UNUserNotificationCenter.current().add(request)
   ```
