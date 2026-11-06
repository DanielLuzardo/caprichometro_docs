# 🗺️ Hoja de Ruta Compartida — Caprichómetro (Android e iOS)

Estado real verificado directamente contra el código de ambos repositorios (`Caprichometro-Android` en `develop`/`feature/caprices` y `caprichometro_ios` en `feature/caprices` `8cf06bd`) a fecha **4 de noviembre de 2026**.

---

## 📊 1. Matriz Real de Paridad (Verificada en Código)

| Funcionalidad / Módulo | Android (Adrián) | iOS (Daniel) | Estado Real |
| :--- | :---: | :---: | :---: |
| **Autenticación, Registro y `@username` único** | ✅ Completado | ✅ Completado | 🟢 Paridad total |
| **Amistades en Tiempo Real, Solicitudes y Bloqueos** | ✅ Completado | ✅ Completado | 🟢 Paridad total |
| **Creación de Caprichos (Pregunta + 2 opciones)** | ✅ Completado | ✅ Completado | 🟢 Paridad total |
| **Compresión local WebP (800 px / 75%)** | ✅ `ImageCompressor` | ✅ `CapriceImageProcessor` | 🟢 Paridad total |
| **Almacenamiento Base64 a 0€ (`imageUrl` en Firestore)** | ✅ `Base64ImageStorageRepository` | ✅ `Base64ImageStorageRepository` | 🟢 Paridad total |
| **Renderizado sin parpadeo (Anti-flicker)** | ✅ `ImageModelHelper` (`LruCache`) | ✅ `CapriceImageView` estable | 🟢 Paridad total |
| **Feed Social de Inicio (20 dudas recientes de amigos)** | ✅ `HomeScreen` | ✅ `CapriceFeedView` | 🟢 Paridad total |
| **Avisos locales de duda propia (Inicio + Cierre a 5 min con app cerrada)** | ✅ `AlarmManager` + `BroadcastReceiver` | ✅ `UNTimeIntervalNotificationTrigger` | 🟢 Paridad total |
| **Cámara Nativa (Disparo directo al crear duda)** | ✅ `TakePicture` + `FileProvider` + Galería | ✅ `CapriceCameraPicker` + Galería | 🟢 Paridad total |
| **Aviso cuando un amigo sube un capricho (En vivo con app abierta)** | ✅ `ObserveFriendCapricesUseCase` + `FirestoreCapriceObservationRepository` | ✅ `ObserveFriendCapricesUseCase` | 🟢 Paridad total |
| **Recuperación al abrir la app del último capricho pendiente por amigo + Historial local** | ✅ `NotifyFriendCapriceUseCase` + `SharedPreferences` | ✅ `NotifyFriendCapriceUseCase` + `UserDefaults` | 🟢 Paridad total |
| **Abrir el capricho exacto por `capriceId` al pulsar cualquier notificación** | ✅ `GetNotificationCapriceUseCase` + `FirestoreCapriceDetailsRepository` | ✅ `CapriceNotificationRouter` + `GetNotificationCapriceUseCase` | 🟢 Paridad total |
| **Etiquetas de minutos restantes / hora de cierre en Feed y Detalle** | ✅ `Quedan X min` / `Cerró hace X min` + hora cierre | ✅ `Quedan X min` / `Cerró hace X min` + hora cierre | 🟢 Paridad total |
| **Pestaña y Pantalla de Perfil + Cuadrícula de Recuerdos (3 columnas)** | ✅ `ProfileScreen` + `ProfileViewModel` | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Pestaña de Estadísticas (`DecisionDonutChart` + 4 Categorías)** | ✅ Dibujado en Canvas | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Ver Perfil de un Amigo desde la lista (Modo visitante)** | ✅ Soportado en `ProfileScreen` | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Pantalla de Veredicto / Resultados (`ResultScreen`)** | ✅ Interactiva | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Ajustes de Cuenta: Desbloqueo de usuarios y Borrado permanente de cuenta** | ✅ `UnblockUserUseCase` + `DeleteAccountUseCase` | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Compartir Invitación nativa (`Share Sheet`) con `@username`** | ✅ En `AddFriendScreen` | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Patrones de Dominio (`Chain of Responsibility` + `Builder`)** | ✅ `CapriceValidators` + `Caprice.Builder` | ⚠️ Validación en ViewModel | 🔵 **Falta en iOS** |
| **Votaciones Reales Persistidas en Firestore** | ⏳ Pendiente (datos demo) | ⏳ Pendiente | ⚪ **Próxima fase conjunta** |

---

## 🗺️ 2. Estado de las Fases del Proyecto

```text
[ Fase 1: Autenticación y Cuentas (feature/authentication) ] ────► ✅ 100% Completada en Android e iOS
[ Fase 2: Amistades y Bloqueos (feature/friendships) ] ──────────► ✅ Completada (en iOS falta Share Sheet y desbloqueo)
[ Fase 3: Caprichos, Feed, Cámara y Avisos (feature/caprices) ] ─► 🟢 100% Completada en Android e iOS (Paridad Total)
[ Fase 4: Perfil, Recuerdos y Estadísticas (feature/profile) ] ──► 🚀 Android al 100% / Pendiente completa en iOS
[ Fase 5: Votaciones en Tiempo Real (feature/voting) ] ──────────► ⏳ Siguiente fase conjunta (ambos equipos)
```

---

## 🤖 3. Tareas Pendientes en Android (Adrián) — Para igualar el bloque de Caprichos y Avisos de iOS

Tu compañero ya avanzó en `feature/caprices` (`8cf06bd`) todo el sistema de cámara y notificaciones de caprichos de amigos sin necesidad de servidor push de pago (FCM). Para que Android quede al 100% en este bloque te faltan estas **5 tareas concretas**:

### Tarea 1: 📷 Captura directa con Cámara Nativa (`TakePicture`) ✅ (Completada)
- Declarado `FileProvider` en `app/src/main/AndroidManifest.xml` con `app/src/main/res/xml/file_paths.xml` para almacenar imágenes temporales de cámara en la caché de la app.
- En `CapriceScreen.kt`: implementado `ModalBottomSheet` que permite elegir entre:
  1. **«Hacer foto con la cámara»** (`ActivityResultContracts.TakePicture()` con solicitud dinámica de permiso `CAMERA`).
  2. **«Elegir de la galería»** (`ActivityResultContracts.PickVisualMedia()`).
  3. **«Quitar foto»** (si ya había una foto elegida).
- Al cancelar se conserva la foto previa. Ambas fuentes comprimen en memoria a WebP (máx. 800 px, 75%) y se guardan como Base64.

### Tarea 2: 🔔 Aviso local en directo: *"¡Tu amigo @usuario ha subido un capricho!"* ✅ (Completada)
- Creado el puerto `CapriceObservationRepository` (`observeFriendCaprices(friendUserId, sinceTimestamp): Flow<Caprice>`) y su adaptador `FirestoreCapriceObservationRepository` en Firestore (`callbackFlow` filtrando `userId == friendUserId` y `timestamp > sinceTimestamp`).
- Creado el caso de uso `ObserveFriendCapricesUseCase` que reutiliza la lista de amigos aceptados y no bloqueados vía `GetAcceptedFriendsUseCase`.
- En `MainActivity`, mientras la app está abierta en primer plano, detecta en vivo los nuevos caprichos de amigos y dispara `PollNotificationHelper.showFriendCapriceNotification`:
  - **Título:** `@username ha subido un capricho`
  - **Texto:** `"${caprice.question}"`

### Tarea 3: 📥 Recuperación al abrir la app del último capricho pendiente por amigo + Historial local ✅ (Completada)
- Al abrir la app o iniciar sesión:
  - Consulta en el servidor (`Source.SERVER`, `limit = 1`) **únicamente el último capricho** de cada amigo aceptado (aunque ya haya cerrado o haya subido varios mientras estabas fuera).
- Creado `CapriceNotificationHistoryRepository` y `SharedPreferencesCapriceNotificationHistoryRepository` que guarda por `recipientUserId + friendUserId` el último `(lastNotifiedCapriceId, lastNotifiedTimestamp)` entregado con éxito.
- Creado `NotifyFriendCapriceUseCase`: si el último capricho del amigo no figuraba en el historial local, emite **1 aviso por amigo** y actualiza el checkpoint local para no repetirlo al reiniciar la app.

### Tarea 4: 🎯 Abrir el capricho exacto por `capriceId` al pulsar cualquier notificación ✅ (Completada)
- Creado el puerto `CapriceDetailsRepository` y su adaptador `FirestoreCapriceDetailsRepository` para leer el documento exacto `caprices/{capriceId}` desde Firestore con prioridad `Source.SERVER`.
- Creado el caso de uso `GetNotificationCapriceUseCase`: verifica que el capricho sea propio o pertenezca a un amigo aceptado (no bloqueado), resolviendo su perfil (`UserProfile`).
- En `PollNotificationHelper`: todos los `PendingIntent` (creación propia, cierre propio y capricho de amigo) incluyen `EXTRA_CAPRICE_ID`, `EXTRA_RECIPIENT_USER_ID`, `requestCode` único y `data = Uri.parse("caprichometro://caprice/$capriceId")`.
- En `MainActivity`: tanto en arranque en frío (`onCreate`) como con la app abierta (`onNewIntent`), intercepta `EXTRA_CAPRICE_ID` y abre directamente la duda en `ActivePollScreen` (o `ResultScreen` si es propia y ya venció).

### Tarea 5: ⏱️ Etiquetas de tiempo restante y hora de cierre en Feed y Detalle ✅ (Completada)
- En `HomeScreen.kt`: implementado `formatPollStatus(timestamp, nowMillis)` para mostrar en la insignia superior de cada tarjeta:
  - Si está activa: `Quedan X min` (o `Queda 1 min` redondeando hacia arriba los minutos restantes).
  - Si ya cerró: `Cerró ahora`, `Cerró hace X min`, `Cerró hace Xh` o `Cerró hace Xd`.
- En `ActivePollScreen.kt`: muestra bajo la cuenta atrás la hora local de cierre calculada con `SimpleDateFormat("HH:mm")` (`Cierra a las HH:mm` / `Cerró a las HH:mm`).
- Creada suite de pruebas unitarias `FeedTimeFormattingTest.kt` verificando todos los rangos temporales.

---

## 🍎 4. Tareas Pendientes en iOS (Daniel) — Para igualar los módulos de Android

Revisando el árbol de código de `caprichometro_ios` (`Caprichometro/Domain`, `Application`, `Infrastructure`), estos son los módulos e interfaces que Android ya tiene implementados y que **faltan por desarrollar en iOS**:

### Tarea 1: 👤 Pantalla de Perfil e Historial de Recuerdos (`ProfileView` + `ProfileViewModel`)
- Añadir la tercera pestaña **Perfil** en la barra de navegación inferior (`LoggedInView`).
- Conectar con Firestore para cargar los datos del usuario (`UserProfile`), sus caprichos publicados (`GetCapricesUseCase`, hasta 50) y su lista de amigos aceptados.
- Implementar la **Cuadrícula de Recuerdos (3 columnas)** mostrando la foto WebP (o fondo temático), pregunta, distintivo de estado y apertura del detalle al pulsar.
- Permitir abrir el **Perfil de un amigo** en modo visitante al seleccionarlo desde la lista de amigos (con botón de vuelta y ocultando ajustes privados).

### Tarea 2: 📊 Pestaña de Estadísticas (`DecisionDonutChart` y Categorías)
- Dentro de `ProfileView`, añadir la pestaña **Estadísticas**:
  - Gráfico circular tipo dona con el porcentaje central (*"Hice caso de mis amigos en X de Y dudas"*).
  - Tarjeta *"Mis categorías"* con el desglose en 4 tipos (*Compras*, *Planes*, *Ropa* y *Otros*).

### Tarea 3: 🏁 Pantalla de Veredicto / Resultados (`ResultView`)
- Implementar la vista de veredicto final que muestra la pregunta, la foto del capricho, las barras porcentuales de cada opción y el botón para volver al inicio.

### Tarea 4: ⚙️ Hoja de Ajustes, Desbloqueo de Usuarios y Borrado de Cuenta
- Implementar la hoja modal de **Ajustes (`⚙`)** en el perfil propio con:
  - **Editar perfil** (bio) y acceso directo a los **Ajustes de notificaciones del sistema** (`UIApplication.openSettingsURLString`).
  - **Privacidad — Usuarios bloqueados (`GetBlockedUsersUseCase` + `UnblockUserUseCase`):** Listar los usuarios bloqueados por la sesión actual y permitir desbloquearlos eliminando `userBlocks/{blockerId}/blockedUsers/{blockedUserId}`.
  - **Privacidad — Eliminar cuenta (`DeleteAccountUseCase`):** Borrado permanente limpiando `friendships`, liberando `usernames/{username}`, borrando `users/{uid}` y eliminando el usuario de Firebase Auth.

### Tarea 5: 🤝 Compartir Invitación con `@username` (`Share Sheet`)
- En la pantalla de amigos, añadir el botón **«Invitar a un amigo»** que abra la hoja nativa de compartir de iOS (`ShareLink` / `UIActivityViewController`) con el `@username` del usuario actual.

### Tarea 6: 🏛️ Patrones de Diseño en Dominio (`Chain of Responsibility` + `Builder`)
- Desacoplar las validaciones de creación de capricho en una cadena `Validator` en la capa `Domain` y añadir el patrón `Caprice.Builder` (si se requiere simetría de patrones de diseño para la evaluación de la asignatura).

---

## 🗳️ 5. Siguiente Fase Conjunta (Ambos Equipos): Votaciones en Tiempo Real (`feature/voting`)

Una vez completadas las tareas de paridad anteriores:
1. Acordar en `firebase-data-contract.md` el esquema de votos en Firestore (`caprices/{capriceId}/votes/{voterId}`).
2. Permitir que los amigos aceptados voten por la opción A o B en `ActivePollScreen` / `ActivePollView` mientras la encuesta esté dentro de los 5 minutos.
3. Escuchar en tiempo real el recuento de votos y mostrar el resultado real en `ResultScreen` / `ResultView`.
