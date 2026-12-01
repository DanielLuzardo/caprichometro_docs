# Arquitectura de Notificaciones y Temporizador — Caprichómetro

Este documento describe la arquitectura técnica del temporizador de 5 minutos, las notificaciones locales de tu propia encuesta y los avisos en vivo/recuperados de caprichos y decisiones finales de amigos (con apertura directa por ID) en Android e iOS.

---

## 1. Reglas de Negocio de los Avisos

1. **Ventana de votación de 5 minutos (`300.000 ms`):**
   - Regla pura compartida (`PollTiming.POLL_DURATION_MILLIS` en Android / `expirationTimestamp` en iOS): toda duda publicada cierra exactamente en `caprice.timestamp + 300_000`.
2. **Notificaciones de tu propia duda (Android e iOS):**
   - **Al publicar (*Inicio*):** *"¡Duda en marcha! ⏳ — Ya queda menos para saber si es un capricho o no. ¡Tus amigos tienen 5 minutos!"*. Incluye `capriceId` y `recipientUserId` en su payload/deep-link.
   - **A los 5 minutos (*Cierre*):** *"¡Votación cerrada! — Tus amigos ya han opinado: '[pregunta]'..."* (funciona aunque la app esté cerrada o el móvil bloqueado). En Android `PollNotificationScheduler` unifica `getPollRequestCode(caprice)` entre programación y cancelación y comprueba `canScheduleExactAlarms()` (Android 12+) con respaldo `setAndAllowWhileIdle()`, solicitando permiso `POST_NOTIFICATIONS` en Android 13+.
3. **Notificaciones de caprichos y decisiones finales de amigos (Android e iOS):**
   - **Con la app abierta (*Escucha unificada en vivo*):**
     - Android agrupa ambos eventos en **1 único listener Firestore por amigo** (`ObserveFriendCapricesUseCase.observeAllUpdates` → `FirestoreCapriceObservationRepository.observeFriendUpdates`): detecta altas (`ADDED` con `timestamp > sinceTimestamp` → `"@usuario ha subido un capricho"`) y cambios de decisión final (`MODIFIED` con `finalDecision` 1 o 2 y `finalDecisionAt > sinceTimestamp` → `"@usuario ya tomó una decisión"`), reduciendo a la mitad las escuchas abiertas respecto a listeners separados.
     - iOS aplica la misma separación de eventos sobre **1 único listener por amigo** (`ObserveFriendCapricesUseCase.observeAllUpdates` → `FirestoreCapriceObservationRepository.observeFriendUpdates`): filtra el snapshot inicial por fechas y procesa altas y decisiones finales posteriores. La consulta se ordena por `timestamp` descendente y limita a los diez caprichos más recientes, igual que Android. Mantiene el filtro de audiencia y el historial. Una decisión modificada en un documento fuera de esos diez puede no llegar por el listener en vivo.
     - Filtrado por audiencia selectiva (`caprice.isVisibleTo(currentUserId)`): nunca notifica caprichos o decisiones donde el receptor fue excluido de `visibleToUserIds`.
   - **Al abrir la app tras estar fuera (*Recuperación en segundo plano de arranque*):**
     - Tras liberar la compuerta de arranque del feed inicial (para no competir en frío), Android e iOS recuperan eventos recientes de cada amigo aceptado y guardan puntos de control separados. En ambas plataformas la recuperación consulta hasta 20 caprichos recientes por amigo, filtra la audiencia y elige el capricho y la decisión final más recientes pendientes. `limit(10)` del listener en vivo y `limit(20)` de recuperación son límites separados.
   - **Al tocar cualquier notificación (*Deep-Link exacto por ID*):**
     - Lee `capriceId` (extra `EXTRA_CAPRICE_ID` o URI `caprichometro://caprice/{capriceId}`), `EXTRA_NAVIGATE_TO` (`"active"`, `"result"`, `"friend_poll"`) y `recipientUserId`. `GetNotificationCapriceUseCase` descarga el documento `caprices/{capriceId}` desde el servidor, valida autor/amistad/bloqueo/audiencia y abre `ActivePollScreen` o directamente `ResultScreen` (si `navigateTo == "result"` o `PollTiming.isPollExpired`).

---

## 2. Diagramas de Flujo (con explicación de cada clase)

### 2.A Flujo de Avisos de Tu Propia Duda (Creación + Alarma de 5 Minutos)

```text
[ 📝 Usuario publica su duda en CapriceScreen / CreateCapriceView ]
         │
         ▼
[ ⏱️ ActivePollScreen.kt (con PollTiming) / ScheduleCapriceNotificationsUseCase.swift ]
         │  Inicia cuenta atrás 05:00 con PollTiming.remainingMillis(...)
         ├──────────────────────────────────────────────────────────────────────┐
         │ (1. Aviso inmediato al crear)                                        │ (2. Programa cierre a +5 min)
         ▼                                                                      ▼
[ 🔔 PollNotificationHelper.showCapriceCreatedNotification /          [ ⏰ PollNotificationScheduler.kt (Android) /
     UserNotificationsCapriceRepository.swift ]                            UNTimeIntervalNotificationTrigger (iOS) ]
  (Banner "¡Duda en marcha! ⏳" con capriceId y recipientUserId)       (getPollRequestCode unificado + alarma en SO)
                                                                                │
    ════════════════════════════════════════════════════════════════════════════╪═══════════════════════════
         📱 El usuario cierra la app o bloquea la pantalla del móvil            │ (Transcurren 5 minutos)
    ════════════════════════════════════════════════════════════════════════════╪═══════════════════════════
                                                                                ▼
                                                                      [ 📡 PollExpiredReceiver.kt (BroadcastReceiver) /
                                                                           Centro de Notificaciones de iOS ]
                                                                        (El SO despierta el receptor en el min 5)
                                                                                │
                                                                                ▼
                                                                      [ 📲 "showPollClosedNotification": ¡Votación cerrada! ]
                                                                        (Payload EXTRA_NAVIGATE_TO="result" + capriceId)
                                                                                │
                                                                                ▼ (3. El usuario toca la notificación)
                                                                      [ 🎯 MainActivity.kt / CapriceNotificationRouter.swift ]
                                                                        (GetNotificationCapriceUseCase -> ResultScreen / ActivePoll)
```

### 2.B Flujo Unificado de Avisos de Amigos (Nuevos Caprichos + Decisiones Finales) y Deep-Link por ID

```text
[ 🚀 Sesión iniciada (MainActivity / LoggedInView) ]
         │  En Android: startup gate espera la primera respuesta del feed inicial antes de abrir escuchas
         ├────────────────────────────────────────────────────────────────────┐
         │ A) RECUPERACIÓN AL ARRANCAR                                        │ B) ESCUCHA EN VIVO (1 listener/amigo)
         ▼                                                                    ▼
[ 🧠 NotifyFriendCapriceUseCase ]                                   [ 🧠 ObserveFriendCapricesUseCase.observeAllUpdates ]
  ├── checkAndNotifyUnnotifiedFriendCaprices (novedades)              └── FirestoreCapriceObservationRepository.observeFriendUpdates
  ├── checkAndNotifyFriendFinalDecisions (finalDecision)                  ├── DocumentChange.ADDED (timestamp > inicio)
  ├── Filtra caprice.isVisibleTo(recipientUserId)                         └── DocumentChange.MODIFIED (finalDecisionAt > inicio)
  └── Consulta CapriceNotificationHistoryRepository                               │
      (notif_caprice_id_* y notif_decision_id_* separados)                        │ (filtra isVisibleTo)
         │                                                                        │
         └───────────────────────────────────┬────────────────────────────────────┘
                                             ▼ (Si no estaba registrado en el historial local de la cuenta)
               [ 🔔 PollNotificationHelper (Android) / UNUserNotificationCenter (iOS) ]
                 ├── Nuevo capricho:  "@amigo ha subido un capricho" (EXTRA_NAVIGATE_TO="friend_poll")
                 └── Decisión final:  "@amigo ya tomó una decisión"  (EXTRA_NAVIGATE_TO="result")
                 (En Android recarga también el feed para reflejar el nuevo estado al instante)
                                             │
                                             ▼ (El usuario toca la notificación en el sistema)
               [ 🧭 MainActivity (onCreate / onNewIntent) / CapriceNotificationRouter ]
                 (Lee capriceId, caprichometro://caprice/{id}, navigateTo y recipientUserId)
                                             │
                                             ▼
               [ 🧠 GetNotificationCapriceUseCase ──> ☁️ FirestoreCapriceDetailsRepository ]
                 (GET Source.SERVER en caprices/{id}; invalida caché de autor; valida amistad/bloqueo/visibleToUserIds)
                                             │
                                             ▼
               [ 📱 ActivePollScreen / ResultScreen (o NotificationCapriceView en iOS) ]
                 (Si navigateTo=="result" o PollTiming.isPollExpired -> ResultScreen; si no -> ActivePoll)
```

---

## 3. Guía Rápida de Clases de Notificaciones (¿Qué hace cada archivo?)

### A. Clases en Android (Dominio, Aplicación e Infraestructura)

| Clase (`.kt`) | Capa | ¿Qué hace en una frase? |
| --- | --- | --- |
| `PollTiming.kt` | Domain | Reglas puras de duración (`300_000L`), `calculateTriggerTime`, `isPollExpired` y `remainingMillis` sin imports Android. |
| `CapriceObservationRepository.kt` | Domain | Puerto con `observeFriendCaprices`, `observeFriendFinalDecisions` y el flujo unificado `observeFriendUpdates`. |
| `CapriceNotificationHistoryRepository.kt` | Domain | Puerto para leer/guardar checkpoints independientes de caprichos y de decisiones finales notificados por amigo. |
| `CapriceDetailsRepository.kt` | Domain | Puerto para descargar un capricho concreto por su `capriceId` al pulsar una notificación. |
| `ObserveFriendCapricesUseCase.kt` | Application | Escucha en vivo mediante `observeAllUpdates` tanto altas como decisiones finales filtrando por `caprice.isVisibleTo(...)`. |
| `NotifyFriendCapriceUseCase.kt` | Application | Recupera al arrancar últimos caprichos y decisiones finales pendientes evitando duplicados por cuenta y amigo. |
| `GetNotificationCapriceUseCase.kt` | Application | Descarga `caprices/{capriceId}`, invalida caché del autor y valida amistad/bloqueos/audiencia selectiva. |
| `FirestoreCapriceObservationRepository.kt` | Infrastructure | Adaptador Firestore (`whereEqualTo("userId", friendUserId)`) que emite `ADDED` y `MODIFIED` (`finalDecision`) en un solo listener. |
| `SharedPreferencesCapriceNotificationHistoryRepository.kt` | Infrastructure | Guarda en `SharedPreferences` claves separadas de último `capriceId` de duda (`notif_caprice_id_*`) y de decisión (`notif_decision_id_*`). |
| `FirestoreCapriceDetailsRepository.kt` | Infrastructure | Consulta `caprices/{capriceId}` en servidor Firestore (`Source.SERVER`) con fallback por defecto ante error de red. |
| `PollNotificationHelper.kt` | Infrastructure | Construye y lanza avisos locales (inicio, cierre, nuevo capricho, decisión final) con `caprichometro://caprice/{id}` y extras tipados. |
| `PollNotificationScheduler.kt` | Infrastructure | Programa y cancela alarmas a +5 min usando `getPollRequestCode` unificado y comprobando `canScheduleExactAlarms()` en Android 12+. |
| `PollExpiredReceiver.kt` | Infrastructure | `BroadcastReceiver` que despierta en segundo plano al expirar los 5 minutos y muestra la notificación de cierre con ID y usuario. |
| `ActivePollScreen.kt` | UI / Presentation | Inicia la cuenta atrás (`PollTiming`), programa la alarma de 5 min si el capricho aún está activo y cancela al expirar. |
| `MainActivity.kt` | UI / Presentation | Coordina permiso `POST_NOTIFICATIONS`, gate de arranque del feed, listener unificado `observeAllUpdates` y enrutado por `capriceId` / `navigateTo`. |

### B. Clases en iOS (e implementación equivalente para paridad)

| Clase (`.swift` / equivalente) | Capa | ¿Qué hace en una frase? |
| --- | --- | --- |
| `CapriceNotificationRepository` | Domain | Puerto para programar los dos avisos locales (inicio y cierre a +5 min) de un capricho propio. |
| `FriendCapriceNotificationRepository` | Domain | Puerto para emitir notificaciones locales `"@usuario ha subido un capricho"` y decisiones finales. |
| `CapriceNotificationHistoryRepository` | Domain | Puerto para leer y guardar en preferencias locales cuál fue el último capricho o decisión notificados de cada amigo. |
| `CapriceObservationRepository` | Domain | Puerto `observeFriendUpdates` que emite nuevas publicaciones y decisiones finales desde una sola escucha por amigo. |
| `CapriceDetailsRepository` | Domain | Puerto para descargar un único capricho exacto por su `capriceId` al tocar una notificación. |
| `ScheduleCapriceNotificationsUseCase` | Application | Solicita permiso de notificaciones y registra el aviso inmediato y el temporizador de 5 minutos. |
| `ObserveFriendCapricesUseCase` | Application | `observeAllUpdates` unifica altas y decisiones finales de cada amigo aceptado mientras la app está abierta; se filtra por `visibleToUserIDs`. |
| `NotifyFriendCapriceUseCase` | Application | Comprueba en el historial local si la duda o decisión del amigo ya fue anunciada y evita duplicados. |
| `GetNotificationCapriceUseCase` | Application | Descarga el capricho por `capriceId`, comprueba acceso (propio o amigo aceptado/visible) y adjunta su `@username`. |
| `UserNotificationsCapriceRepository` | Infrastructure | Adaptador iOS que usa `UNUserNotificationCenter` y `UNTimeIntervalNotificationTrigger` para mostrar los banners. |
| `UserDefaultsCapriceNotificationHistoryRepository` | Infrastructure | Guarda en disco (`UserDefaults`) el historial de `capriceId` y `timestamp` notificado por cuenta y amigo. |
| `FirestoreCapriceObservationRepository` | Infrastructure | Un listener Firestore por `userID`, ordenado por `timestamp` descendente y limitado a diez documentos; filtra el snapshot inicial por timestamps y emite altas/decisiones finales nuevas. Los cambios de documentos más antiguos pueden quedar fuera. |
| `FirestoreCapriceDetailsRepository` | Infrastructure | Lee directamente el documento `caprices/{id}` desde el servidor de Firestore. |
| `FriendCapriceNotificationsViewModel` | UI / Presentation | Arranca la recuperación inicial y mantiene viva la escucha de amigos mientras la sesión está en primer plano. |
| `CapriceNotificationRouter` + `NotificationCapriceView` | UI / Presentation | Guarda el `capriceId` pulsado en el banner del sistema y abre la pantalla de ese capricho exacto. |

La escucha unificada reduce dos listeners por amigo a uno. En iOS, la consulta usa `userId == friendID`, orden descendente por `timestamp` y `limit(10)`, alineada con Android y acotada para la escucha en vivo. La cobertura en vivo se restringe así a los diez caprichos más recientes del amigo: si se modifica la decisión final de uno más antiguo, ese cambio puede no emitirse. La recuperación inicial usa una consulta puntual de hasta 20 documentos por amigo, igual que Android; el filtro de audiencia y la deduplicación se aplican por separado.

## Avisos de comentarios en iOS

- `FirestoreCapriceCommentRepository` escucha la colección-group `comments` con `capriceOwnerUserId == uid` y `createdAt` posterior al inicio de la sesión de escucha. El índice compuesto está en `firebase/firestore.indexes.json`.
- Las nuevas escrituras incluyen `capriceOwnerUserId`, leído del capricho padre. La regla mantiene opcional el campo para aceptar clientes/documentos antiguos, valida su valor si viene y autoriza al dueño a leer los comentarios de sus publicaciones.
- `OwnCapriceCommentNotificationsViewModel` ignora comentarios propios, procesa solo cambios añadidos y cancela la escucha al pasar a segundo plano o cambiar de cuenta. La notificación local incluye el capricho de origen; al pulsarla, el router existente lo abre.
- Funciona como aviso local mientras la app está activa. No sustituye a Cloud Functions/FCM y no promete entrega con la app cerrada. Comentarios existentes o de versiones antiguas sin el campo no se vuelven a notificar.
- Antes de probar en Firebase, desplegar las reglas y el índice versionados; no basta con actualizar solo el cliente.
