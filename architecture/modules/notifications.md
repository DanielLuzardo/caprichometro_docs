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

## 4. Implementación actual en iOS (`UserNotifications`)

Estado revisado el 4 de noviembre de 2026. Los apartados anteriores conservan la referencia de Android. iOS abre el capricho concreto; los votos reales y los resultados siguen pendientes.

### Tipos de aviso

| Aviso | Cómo se genera en iOS |
| --- | --- |
| Publicación y cierre propios | Avisos locales registrados después de guardar; iOS puede entregar los ya programados con la app cerrada. |
| Publicación nueva de un amigo | Su iPhone detecta el documento mediante una escucha de Firestore mientras la app está abierta y genera un aviso local. |
| Publicaciones de amigos mientras estaba fuera | Al volver consulta solo la última de cada amigo y avisa si no estaba notificada, aunque ya haya cerrado. |

No hay Firebase Cloud Messaging, tokens ni envío desde un servidor. No llegan avisos nuevos de amigos mientras la app permanece cerrada: se recuperan al entrar. El feed sigue cargándose de forma puntual.

### Capas y componentes

- **Domain:** `CapriceNotificationRepository` mantiene los avisos propios; `FriendCapriceNotificationRepository`, los de amigos; `CapriceNotificationHistoryRepository`, el último aviso por cuenta/amigo. `CapriceObservationRepository` y `CapriceDetailsRepository` separan las lecturas en vivo y por ID del SDK.
- **Application:** `ScheduleCapriceNotificationsUseCase`, `NotifyFriendCapriceUseCase`, `ObserveFriendCapricesUseCase`, `GetCapricesUseCase` y `GetNotificationCapriceUseCase` coordinan esos puertos sin importar Firebase ni `UserNotifications`.
- **Infrastructure:** `UserNotificationsCapriceRepository` registra los avisos nativos; `UserDefaultsCapriceNotificationHistoryRepository` conserva el historial local. `FirestoreCapriceObservationRepository` escucha novedades y `FirestoreCapriceDetailsRepository` lee el documento por ID.
- **Presentación y arranque:** `FriendCapriceNotificationsViewModel` coordina la escucha; `NotificationCapriceViewModel` y `NotificationCapriceView`, la apertura. `AppDelegate` recibe la pulsación y `CapriceNotificationRouter`, compartido desde `CaprichometroApp`, conserva la petición. `CapriceComposition` construye las dependencias.

### Avisos después de publicar un capricho propio

1. Firestore confirma el guardado y `SaveCapriceUseCase` devuelve el capricho completo con ID y fecha originales.
2. `createdCaprice` abre la cuenta atrás y el formulario se limpia.
3. `ScheduleCapriceNotificationsUseCase` solicita permiso para `.alert` y `.sound`. Si se deniega, conserva el éxito del guardado.
4. Con permiso, registra primero el cierre. Esperar al registro no significa esperar cinco minutos. Luego registra el aviso inmediato de publicación solo si todavía queda tiempo.
5. El cierre se calcula como `timestamp + 300_000`. El adaptador usa `UNTimeIntervalNotificationTrigger(repeats: false)` si es futuro y `trigger: nil` si el plazo terminó.
6. Un fallo del aviso se registra con `[CapriceNotifications]`, separado del guardado. El cierre informa del fin del plazo sin anunciar votos ni un veredicto inexistente.

Los identificadores son `caprice-created-[id]` y `caprice-expired-[id]`. Se conservan los títulos «¡Duda en marcha! ⏳» y «¡Votación cerrada!».

### Amigos: escucha y recuperación del último pendiente

1. `LoggedInView` reutiliza los amigos aceptados y no bloqueados de la instancia compartida de amistades; no abre otra escucha de relaciones.
2. Por cada amigo prepara una escucha de publicaciones posteriores al inicio: `userId == amigo`, `timestamp > inicio`, orden descendente. Solo procesa documentos añadidos válidos. La tarea de SwiftUI espera a las tareas de cada amigo y las cancela al cambiar la lista, pasar a segundo plano o cerrar sesión.
3. Al entrar consulta en el servidor el capricho más reciente de cada amigo con `GetCapricesUseCase` y `limit: 1`. Si alguien publicó 400 mientras estaba fuera, recupera solo el último de esa persona. Sin historial previo, avisa una vez por el último de cada amigo.
4. El historial de `UserDefaults` guarda ID y fecha del último aviso aceptado por iOS para cada cuenta/amigo. Se conserva al reiniciar, separa las cuentas y no retrocede a una publicación anterior. El ID también desempata fechas iguales. La entrega pendiente evita duplicar solicitudes simultáneas del mismo capricho.
5. El permiso denegado, una cancelación o un fallo antes de registrar el aviso no se marcan como notificados. El historial no acredita que la persona haya leído el banner. Un error de recuperación o de una escucha muestra reintento y no detiene las demás escuchas.
6. En directo solo se avisa si sigue abierto, comprobándolo también después del permiso. La recuperación permite el último cerrado. El aviso dice «@usuario ha subido un capricho» y muestra la pregunta con la hora límite o la fecha/hora de cierre. El texto del banner no actualiza una cuenta atrás.

Los avisos de amigos usan `friend-caprice-[id]`. El formato de consultas y datos está en el [contrato de Firebase](../firebase-data-contract.md); no se ha añadido una colección de notificaciones.

### Pulsación y apertura del capricho

1. Todos los avisos nuevos incluyen `userInfo["capriceID"]` y `userInfo["recipientUserID"]`. Son metadatos locales, no campos de Firestore. Los avisos antiguos con solo el ID del capricho siguen admitiéndose.
2. `AppDelegate` configura `UNUserNotificationCenter.current().delegate = self` antes de terminar el lanzamiento. `willPresent` permite `.banner`, `.list` y `.sound`. `didReceive` recoge solo la pulsación normal; descartar el aviso no abre nada.
3. `CapriceNotificationRouter` conserva el ID y la cuenta receptora aunque la sesión o la vista aún no estén preparadas. `ContentView` presenta el detalle cuando hay sesión y la interfaz de la sesión está lista. El flujo también contempla un aviso que arranca la app desde cerrada.
4. `NotificationCapriceView` carga el documento exacto del servidor mediante `GetNotificationCapriceUseCase` y `CapriceDetailsRepository`. No depende del feed ni de que el capricho siga abierto. Un aviso de otra cuenta se detecta antes de consultar.
5. Si el capricho es propio, `ActivePollView` muestra «Tu capricho»; si es de un amigo aceptado y no bloqueado, resuelve su `@username`. Conserva foto, opciones y fecha original. El detalle se puede cerrar para volver a la pantalla anterior.
6. Los documentos borrados o mal formados, los caprichos ya no disponibles para esa cuenta y los errores reales muestran un mensaje con reintento. Cerrar o cambiar de aviso cancela la carga; una carga antigua o de una sesión anterior no sustituye el detalle actual. Estas comprobaciones del cliente no sustituyen las reglas de Firestore, que no se han cambiado.

### Tiempo visible y límites

- `ActivePollView` recalcula cada segundo desde `timestamp + 300_000`. Al terminar muestra `00:00`, «Votación cerrada» y la fecha/hora de cierre.
- En el feed, el tiempo de publicación y «Quedan 3 min», «Queda 1 min», «Cerró ahora» o «Cerró hace 2 min» se recalculan cada 60 segundos sin consultar Firestore.
- No se registran votos ni resultados. Abrir la app sin pulsar un aviso tampoco restaura automáticamente el capricho activo anterior. Este apartado solo describe el comportamiento del cliente iOS.

### Verificación

La app compiló con SDK 27.2 para iOS Simulator arm64 el 4 de noviembre de 2026. Se hicieron comprobaciones temporales por etapas: 13 para recuperación/historial, incluida una lectura de preferencias desde otro proceso; y 14 para rutas, lectura por ID, autor, foto, estados cerrados/borrados, cuenta, acceso, red y cancelación. Los repositorios eran ficticios, sin Firebase real ni nuevas suites del repo. El README iOS conserva el registro de las 10 comprobaciones iniciales de escucha.

Siguen pendientes en dispositivo la consulta entre cuentas, el banner nativo, su pulsación y el arranque desde una notificación con la app cerrada. La conservación de una petición antes de preparar la sesión se verificó en lógica, no mediante una pulsación real. Las suites XCTest históricas no se han vuelto a ejecutar.
