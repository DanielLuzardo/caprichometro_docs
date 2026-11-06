# Arquitectura de Notificaciones y Temporizador — Caprichómetro

Este documento describe la arquitectura técnica del temporizador de 5 minutos, las notificaciones locales de tu propia encuesta y los avisos de caprichos de amigos (con apertura directa por ID) en Android e iOS, incluyendo una guía rápida de qué hace cada clase.

---

## 1. Reglas de Negocio de los Avisos

1. **Ventana de votación de 5 minutos (`300.000 ms`):**
   - Toda duda publicada tiene un tiempo de cierre exacto calculado como `expirationTimestamp = caprice.timestamp + 300_000`.
2. **Notificaciones de tu propia duda (Android e iOS):**
   - **Al publicar (*Inicio*):** *"¡Duda en marcha! ⏳ — Ya queda menos para saber si es un capricho o no. ¡Tus amigos tienen 5 min!"*
   - **A los 5 minutos (*Cierre*):** *"¡Votación cerrada! — Tus amigos ya han opinado sobre: '[pregunta]'..."* (funciona aunque la app esté cerrada o el móvil bloqueado).
3. **Notificaciones de caprichos de tus amigos y apertura por ID:**
   - **Con la app abierta (*En vivo*):** Escucha en Firestore las nuevas publicaciones (`timestamp > inicio`) de tus amigos aceptados y lanza el aviso local `"@usuario ha subido un capricho"`.
   - **Al abrir la app tras estar fuera (*Recuperación `limit = 1`*):** Consulta únicamente el último capricho de cada amigo aceptado y avisa **una sola vez** si aún no estaba registrado en el historial local del dispositivo (aunque ya haya cerrado).
   - **Al tocar cualquier notificación (*Deep-Link por ID*):** Lee el `capriceId` incluido en la notificación, descarga ese documento exacto (`caprices/{id}`) y abre su detalle.

---

## 2. Diagramas de Flujo (con explicación de cada clase)

### 2.A Flujo de Avisos de Tu Propia Duda (Creación + Alarma de 5 Minutos)

```text
[ 📝 Usuario publica su duda en CapriceScreen / CreateCapriceView ]
         │
         ▼
[ ⏱️ ActivePollScreen.kt / ScheduleCapriceNotificationsUseCase.swift — Inicia cuenta atrás 05:00 ]
         │
         ├───────────────────────────────────────────────────────────┐
         │ (1. Aviso inmediato al crear)                             │ (2. Programa cierre a +5 min)
         ▼                                                           ▼
[ 🔔 PollNotificationHelper.kt /                           [ ⏰ PollNotificationScheduler.kt (Android) /
     UserNotificationsCapriceRepository.swift ]                 UNTimeIntervalNotificationTrigger (iOS) ]
  (Muestra banner: "¡Duda en marcha! ⏳")                    (Registra alarma exacta en el Sistema Operativo)
                                                                     │
    ═════════════════════════════════════════════════════════════════╪══════════════════════════════
         📱 El usuario cierra la app o bloquea la pantalla del móvil │ (Transcurren 5 minutos)
    ═════════════════════════════════════════════════════════════════╪══════════════════════════════
                                                                     ▼
                                                           [ 📡 PollExpiredReceiver.kt (Android BroadcastReceiver)
                                                                / Centro de Notificaciones de iOS ]
                                                             (El SO despierta el receptor en el minuto 5)
                                                                     │
                                                                     ▼
                                                           [ 📲 Notificación Emergente: "¡Votación cerrada!" ]
                                                             (Incluye capriceId y recipientUserId en el payload)
                                                                     │
                                                                     ▼ (3. El usuario toca la notificación)
                                                           [ 🎯 MainActivity.kt / CapriceNotificationRouter.swift ]
                                                             (Abre el veredicto en ResultScreen o el detalle por ID)
```

### 2.B Flujo de Avisos de Caprichos de Amigos y Apertura Exacta por ID

```text
[ 🚀 Usuario con sesión iniciada entra en la app (LoggedInView / MainActivity) ]
         │
         ├───────────────────────────────────────────────────────────┐
         │ A) RECUPERACIÓN AL ENTRAR (Estaba fuera)                  │ B) ESCUCHA EN VIVO (App abierta)
         ▼                                                           ▼
[ 🧠 NotifyFriendCapriceUseCase ]                          [ 🧠 ObserveFriendCapricesUseCase ]
  ├── Pide a GetCapricesUseCase solo el último               ├── Escucha en FirestoreCapriceObservationRepository
  │   capricho de cada amigo (limit = 1)                     │   nuevos caprichos de amigos (timestamp > inicio)
  └── Consulta CapriceNotificationHistoryRepository          └── Cuando un amigo publica uno nuevo en directo:
      (SharedPreferences / UserDefaults) para no repetir              │
         │                                                           │
         └──────────────────────────────┬────────────────────────────┘
                                        ▼ (Si no se había notificado antes para esta cuenta)
              [ 🔔 Muestra notificación local: "@amigo ha subido un capricho" ]
                (Guarda ID + fecha en el historial local y adjunta capriceId al aviso)
                                        │
                                        ▼ (El usuario toca la notificación en la barra del sistema)
              [ 🧭 CapriceNotificationRouter / MainActivity (onCreate / onNewIntent) ]
                (Recoge capriceId + recipientUserId y espera a que la sesión esté lista)
                                        │
                                        ▼
              [ 🧠 GetNotificationCapriceUseCase ──> ☁️ FirestoreCapriceDetailsRepository ]
                (Descarga el documento exacto caprices/{capriceId} y verifica permisos de amistad)
                                        │
                                        ▼
              [ 📱 NotificationCapriceView / ActivePollScreen — Muestra el capricho exacto del amigo ]
```

---

## 3. Guía Rápida de Clases de Notificaciones (¿Qué hace cada archivo?)

### A. Clases en Android (Dominio, Aplicación e Infraestructura)

| Clase (`.kt`) | Capa | ¿Qué hace en una frase? |
| --- | --- | --- |
| `CapriceObservationRepository.kt` | Domain | Puerto para escuchar en tiempo real nuevos caprichos publicados por un amigo mientras la app está abierta. |
| `CapriceNotificationHistoryRepository.kt` | Domain | Puerto para guardar y consultar en preferencias locales el último capricho notificado por amigo. |
| `CapriceDetailsRepository.kt` | Domain | Puerto para descargar un capricho concreto por su `capriceId` al pulsar una notificación. |
| `ObserveFriendCapricesUseCase.kt` | Application | Escucha en vivo las publicaciones de todos los amigos aceptados mientras la sesión está en primer plano. |
| `NotifyFriendCapriceUseCase.kt` | Application | Recupera al arrancar el último capricho (`limit = 1`) de cada amigo y avisa una vez si no estaba en el historial. |
| `GetNotificationCapriceUseCase.kt` | Application | Descarga el capricho por `capriceId`, valida permisos de amistad/bloqueo y resuelve su autor. |
| `FirestoreCapriceObservationRepository.kt` | Infrastructure | Adaptador Firestore con `addSnapshotListener` y filtro por `timestamp > sinceTimestamp` (sin índice compuesto). |
| `SharedPreferencesCapriceNotificationHistoryRepository.kt` | Infrastructure | Adaptador que guarda en `SharedPreferences` el último `capriceId` y fecha notificados por cuenta y amigo. |
| `FirestoreCapriceDetailsRepository.kt` | Infrastructure | Adaptador que consulta el documento `caprices/{capriceId}` en el servidor Firestore (`Source.SERVER`). |
| `PollNotificationHelper.kt` | Infrastructure | Despacha notificaciones de inicio, cierre de duda y nuevo capricho de amigo con PendingIntents por ID. |
| `PollNotificationScheduler.kt` | Infrastructure | Programa la alarma exacta de 5 minutos en el `AlarmManager` del sistema (`setAndAllowWhileIdle`). |
| `PollExpiredReceiver.kt` | Infrastructure | `BroadcastReceiver` que despierta en segundo plano a los 5 minutos y dispara la notificación de cierre. |
| `ActivePollScreen.kt` | UI / Presentation | Inicia la cuenta atrás visual, programa la alarma propia de 5 min y muestra dudas de amigos (`Duda de @amigo`). |
| `MainActivity.kt` | UI / Presentation | Escucha en vivo caprichos de amigos, lanza recuperación y gestiona la apertura exacta por `capriceId`. |

### B. Clases en iOS (e implementación equivalente para paridad Android)

| Clase (`.swift` / equivalente) | Capa | ¿Qué hace en una frase? |
| --- | --- | --- |
| `CapriceNotificationRepository` | Domain | Puerto para programar los dos avisos locales (inicio y cierre a +5 min) de un capricho propio. |
| `FriendCapriceNotificationRepository` | Domain | Puerto para emitir la notificación local `"@usuario ha subido un capricho"`. |
| `CapriceNotificationHistoryRepository` | Domain | Puerto para leer y guardar en preferencias locales cuál fue el último capricho notificado de cada amigo. |
| `CapriceObservationRepository` | Domain | Puerto para escuchar en tiempo real nuevos caprichos publicados por un amigo mientras la app está abierta. |
| `CapriceDetailsRepository` | Domain | Puerto para descargar un único capricho exacto por su `capriceId` al tocar una notificación. |
| `ScheduleCapriceNotificationsUseCase` | Application | Solicita permiso de notificaciones y registra el aviso inmediato y el temporizador de 5 minutos. |
| `ObserveFriendCapricesUseCase` | Application | Escucha en paralelo a todos tus amigos aceptados mientras tienes la app abierta y avisa si suben algo nuevo. |
| `NotifyFriendCapriceUseCase` | Application | Comprueba en el historial local si el capricho del amigo ya fue anunciado y, si es nuevo, lanza el aviso y lo registra. |
| `GetNotificationCapriceUseCase` | Application | Descarga el capricho por `capriceId`, comprueba que pertenece a ti o a un amigo aceptado y adjunta su `@username`. |
| `UserNotificationsCapriceRepository` | Infrastructure | Adaptador iOS que usa `UNUserNotificationCenter` y `UNTimeIntervalNotificationTrigger` para mostrar los banners. |
| `UserDefaultsCapriceNotificationHistoryRepository` | Infrastructure | Guarda en disco (`UserDefaults` / `SharedPreferences`) el último `capriceId` y `timestamp` notificado por cuenta y amigo. |
| `FirestoreCapriceObservationRepository` | Infrastructure | Abre el `SnapshotListener` en Firestore (`userId == friendId` y `timestamp > start`) para detectar caprichos en vivo. |
| `FirestoreCapriceDetailsRepository` | Infrastructure | Lee directamente el documento `caprices/{id}` desde el servidor de Firestore. |
| `FriendCapriceNotificationsViewModel` | UI / Presentation | Arranca la recuperación inicial (`limit = 1`) y mantiene viva la escucha de amigos mientras la sesión está en primer plano. |
| `CapriceNotificationRouter` + `NotificationCapriceView` | UI / Presentation | Guarda el `capriceId` pulsado en el banner del sistema y abre la pantalla de ese capricho exacto. |
