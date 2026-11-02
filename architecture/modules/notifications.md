# Arquitectura de Notificaciones y Temporizador — Caprichómetro

Este documento describe la arquitectura técnica del temporizador de 5 minutos y el sistema de notificaciones locales push para Android e iOS.

---

## 1. Regla de Negocio

* Toda duda publicada en Caprichómetro tiene una ventana de votación cerrada de **exactamente 5 minutos** (`5 * 60 * 1000L = 300.000 ms`).
* El tiempo de expiración se calcula tomando como referencia el `caprice.timestamp` (epoch millis):
  $$\text{triggerTime} = \text{caprice.timestamp} + 300.000\text{ ms}$$
* Si el usuario sale de la aplicación, minimiza la pantalla o bloquea el dispositivo, la aplicación debe notificarle en el momento exacto en que la votación finalice:
  > **Título:** *¡Votación cerrada!*  
  > **Texto:** *Tus amigos ya han opinado sobre: "[pregunta]". Entra a ver el veredicto final.*
* Al pulsar la notificación, la app se abre directamente en la pantalla de veredicto (`ResultScreen`).

---

## 2. Diagrama de Arquitectura y Secuencia

```mermaid
sequenceDiagram
    autonumber
    actor Usuario
    participant UI as ActivePollScreen / MainActivity
    participant Scheduler as PollNotificationScheduler
    participant OS as Sistema Operativo (AlarmManager)
    participant Receiver as PollExpiredReceiver
    participant Helper as PollNotificationHelper

    Usuario->>UI: Publica o visualiza duda activa (Caprice)
    UI->>Scheduler: schedulePollExpiration(context, caprice)
    Scheduler->>OS: setAndAllowWhileIdle(RTC_WAKEUP, timestamp + 5 min)
    Note over Usuario,OS: El usuario bloquea el móvil o sale de la app
    OS-->>Receiver: Dispara alarma a los 5 minutos exactos
    Receiver->>Helper: showPollClosedNotification(context, question, capriceId)
    Helper->>Usuario: Muestra Notificación Push (Prioridad Alta)
    Usuario->>UI: Pulsa notificación -> Abre ResultScreen
```

---

## 3. Implementación Técnica en Android

Bajo la **Arquitectura Hexagonal**, los componentes del sistema operativo residen en `infrastructure/notification/`:

1. **`PollNotificationScheduler.kt`:**
   - Calcula el `requestCode` estable a partir del `timestamp` y la pregunta para evitar programar alarmas duplicadas cuando el capricho local recibe su ID de Firestore.
   - Utiliza `alarmManager.setAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, ...)` para despertar al dispositivo incluso en reposo (Doze mode) sin requerir permisos intrusivos de alarmas exactas.
2. **`PollExpiredReceiver.kt`:**
   - `BroadcastReceiver` no exportado (`android:exported="false"`), sin consumo de batería en reposo. Se activa únicamente cuando vence el temporizador.
3. **`PollNotificationHelper.kt`:**
   - Registra el canal de alta importancia `caprice_poll_channel`.
   - Utiliza un identificador fijo `NOTIFICATION_ID = 1001` para que cualquier reemisión actualice la notificación en lugar de apilar tarjetas duplicadas.
   - Envuelve el despacho en un bloque seguro `try-catch (SecurityException)`.

---

## 4. Guía de Equivalencia para iOS (UserNotifications)

Para mantener la experiencia idéntica entre plataformas, la implementación en `Caprichometro-iOS` debe utilizar el framework `UserNotifications`:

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
