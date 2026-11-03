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

Estado revisado el 2 de noviembre de 2026. Los apartados anteriores se conservan como referencia de producto y de Android. Este apartado distingue el funcionamiento actual de iOS de la navegación a resultados todavía pendiente.

### Capas

- **Domain:** `Notification/CapriceNotificationRepository.swift` declara `requestAuthorization()`, `showCapriceCreated(for:)` y `schedulePollExpiration(for:)`.
- **Application:** `Notification/ScheduleCapriceNotificationsUseCase.swift` coordina esas operaciones mediante el protocolo, sin importar `UserNotifications`.
- **Infrastructure:** `Notification/UserNotificationsCapriceRepository.swift` crea y registra las solicitudes nativas. `CapriceComposition` construye las dependencias y las entrega a `CreateCapriceViewModel`.
- **Arranque:** `AppDelegate` se registra como `UNUserNotificationCenterDelegate` antes de terminar el lanzamiento.

### Flujo después de publicar

1. Firestore confirma el guardado y `SaveCapriceUseCase` devuelve el capricho completo con ID y fecha originales.
2. `createdCaprice` abre la pantalla de cuenta atrás; el formulario se limpia.
3. El caso de uso solicita permiso para `.alert` y `.sound`. Si se deniega, termina normalmente y conserva el éxito del guardado.
4. Con autorización, registra primero el aviso de cierre. Esperar al registro no significa esperar cinco minutos.
5. Comprueba si todavía queda tiempo: si sigue activo, registra el aviso inmediato de publicación; si el permiso tardó hasta después del cierre, omite ese mensaje inicial.
6. Los errores del aviso se registran con `[CapriceNotifications]` y no se presentan como un fallo de guardado del capricho.

### Fecha y avisos

- `Caprice.expirationTimestamp` calcula `timestamp + 300_000`. El adaptador convierte milisegundos a segundos y calcula cuánto falta desde la fecha actual.
- Para una fecha futura usa `UNTimeIntervalNotificationTrigger(repeats: false)`. Si el plazo ya terminó, registra el aviso con `trigger: nil` para entrega inmediata.
- La publicación usa «¡Duda en marcha! ⏳» y «Ya queda menos para saber si es un capricho o no. ¡Tus amigos tienen 5 min!».
- El cierre usa «¡Votación cerrada!» y «Ha terminado el plazo de 5 minutos para: "[pregunta]".». Informa del fin del plazo sin anunciar votos o un veredicto todavía inexistentes.
- Los identificadores son `caprice-created-[id]` y `caprice-expired-[id]`. El contenido incluye `userInfo["capriceID"]`.
- Son notificaciones locales en el iPhone del autor. No hay envío remoto de avisos a los amigos ni cambios en las colecciones de Firestore.

### Primer plano y cierre de la app

- `AppDelegate` asigna `UNUserNotificationCenter.current().delegate = self` e implementa `userNotificationCenter(_:willPresent:)` de forma asíncrona y `nonisolated`, devolviendo `.banner`, `.list` y `.sound`.
- Una solicitud ya programada queda a cargo de iOS cuando la app pasa a segundo plano o deja de ejecutarse, con los permisos y ajustes del dispositivo. La fecha objetivo es el cierre del plazo; la presentación la gestiona el sistema.
- `ActivePollView` recalcula el tiempo restante mediante `TimelineView` cada segundo. El plazo no depende de que la interfaz siga ejecutándose.
- Al iniciar la app desde cero todavía no se recupera automáticamente la pantalla del capricho activo.

### Pendientes y verificación

La navegación desde el aviso a un capricho o resultado concreto sigue pendiente; incluir `capriceID` en el contenido no implementa esa navegación. Tampoco están implementados los votos persistidos ni la pantalla de resultados de iOS.

La app compiló para iOS Simulator arm64 con el SDK 27.2 el 2 de noviembre de 2026. La recepción real de los avisos en primer plano, segundo plano y con la app cerrada sigue pendiente de comprobar en dispositivo; no se han ejecutado pruebas nuevas de notificaciones.
