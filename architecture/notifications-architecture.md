# Arquitectura de Notificaciones y Temporizador — Caprichómetro

Este documento describe la arquitectura técnica del temporizador de 5 minutos y el sistema de notificaciones locales para Android e iOS.

---

## 1. Regla de Negocio

* Toda duda publicada en Caprichómetro tiene una ventana de votación cerrada de **exactamente 5 minutos** (`5 * 60 * 1000L = 300.000 ms`).
* El tiempo se calcula de forma absoluta tomando como referencia `caprice.timestamp` (milisegundos Unix epoch):
  $$\text{triggerTime} = \text{caprice.timestamp} + 300.000\text{ ms}$$
* Si el usuario sale de la aplicación, minimiza la pantalla o bloquea el dispositivo, la aplicación debe notificarle en el momento exacto en que la votación finalice:
  > **Título:** *¡Votación cerrada!*  
  > **Texto:** *Tus amigos ya han opinado sobre: "[pregunta]". Entra a ver el veredicto final.*
* Al pulsar la notificación, la app debe abrirse directamente en la pantalla de veredicto (`ResultScreen`).

---

## 2. Diagrama de Arquitectura y Flujo

```
[ ActivePollScreen ] 
       │ (al publicar o abrir la pantalla)
       ▼
[ PollNotificationScheduler ] ──── Programa alarma exacta en el SO (+5 min)
                                              │ (cuando el reloj alcanza +5 min)
                                              ▼
                                   [ PollExpiredReceiver ] (BroadcastReceiver)
                                              │
                                              ▼
                                   [ PollNotificationHelper ] (NotificationManager)
                                              │
                                              ▼
                                      📲 Notificación Local Push
                                   (al pulsar -> abre ResultScreen)
```

### Diagrama de Secuencia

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

## 3. Implementación en Android

Bajo la **Arquitectura Hexagonal**, la lógica del sistema operativo Android reside en la capa `infrastructure/notification/`:

### A. Programador (`PollNotificationScheduler.kt`)
* **Ubicación:** `app/src/main/java/com/example/caprichometro/infrastructure/notification/PollNotificationScheduler.kt`
* **Responsabilidad:** Calcula el tiempo restante y registra un `PendingIntent` en el `AlarmManager` con `setAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, ...)` para superar las restricciones de ahorro de energía (Doze mode).
* **Manejo de expiración:** Si `remainingMillis <= 0`, despacha la notificación inmediatamente sin programar alarma.

### B. Receptor del Sistema (`PollExpiredReceiver.kt`)
* **Ubicación:** `app/src/main/java/com/example/caprichometro/infrastructure/notification/PollExpiredReceiver.kt`
* **Responsabilidad:** `BroadcastReceiver` no exportado (`android:exported="false"`), invocado exclusivamente por el sistema cuando vence la alarma. Extrae los extras `EXTRA_CAPRICE_QUESTION` y `EXTRA_CAPRICE_ID` y delega la emisión a `PollNotificationHelper`.

### C. Helper y Canal (`PollNotificationHelper.kt`)
* **Ubicación:** `app/src/main/java/com/example/caprichometro/infrastructure/notification/PollNotificationHelper.kt`
* **Responsabilidad:**
  * Crea el canal de notificaciones `caprice_poll_channel` (*"Votaciones de Caprichos"*) con importancia alta.
  * Construye el `NotificationCompat.Builder` con estilo `BigTextStyle`, icono corporativo `ic_caprichometro_logo` y `PendingIntent` hacia `MainActivity` con flag `EXTRA_NAVIGATE_TO = "result"`.
  * Publica la notificación de forma segura atrapando posibles excepciones de seguridad.

### D. Permisos y Manifiesto
* Requiere en `AndroidManifest.xml`:
  ```xml
  <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

  <receiver
      android:name=".infrastructure.notification.PollExpiredReceiver"
      android:exported="false" />
  ```
* En `MainActivity.kt` se solicita dinámicamente el permiso `POST_NOTIFICATIONS` en Android 13+ (API 33+) mediante `rememberLauncherForActivityResult(ActivityResultContracts.RequestPermission())`.

---

## 4. Guía de Equivalencia para iOS (UserNotifications)

Para mantener la experiencia idéntica entre plataformas, la implementación homóloga en iOS (`Caprichometro-iOS`) debe utilizar `UserNotifications`:

1. **Solicitud de Permiso:**
   ```swift
   UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .sound, .badge]) { granted, error in ... }
   ```
2. **Programación del temporizador de 5 minutos:**
   ```swift
   let content = UNMutableNotificationContent()
   content.title = "¡Votación cerrada!"
   content.body = "Tus amigos ya han opinado sobre: \"\(caprice.question)\". Entra a ver el veredicto."
   content.sound = .default

   let remainingSeconds = max(1, (caprice.timestamp + 300_000 - Int64(Date().timeIntervalSince1970 * 1000)) / 1000)
   let trigger = UNTimeIntervalNotificationTrigger(timeInterval: TimeInterval(remainingSeconds), repeats: false)
   let request = UNNotificationRequest(identifier: caprice.id, content: content, trigger: trigger)

   UNUserNotificationCenter.current().add(request)
   ```

---

## 5. Pruebas Unitarias

Las pruebas unitarias automatizadas se ubican en `app/src/test/java/com/example/caprichometro/notification/PollNotificationTest.kt` y verifican:
* La constante de duración es exactamente 300.000 ms (5 min).
* `calculateTriggerTime` preserva la precisión del timestamp original.
* `isPollExpired` discrimina correctamente entre estados pendientes y finalizados.
* Consistencia de claves y nombres de canal.
