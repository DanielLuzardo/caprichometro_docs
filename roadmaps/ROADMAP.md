# 🗺️ Hoja de Ruta Compartida — Caprichómetro (Android e iOS)

Estado real verificado directamente contra el código de ambos repositorios (`Caprichometro-Android` en `develop`/`feature/voting` y `caprichometro_ios` en `feature/caprices` `8cf06bd`) a fecha **6 de noviembre de 2026**.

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
| **Optimización de consultas Firestore sin bloqueo de índice compuesto** | ✅ Query simple `whereEqualTo` + sort en memoria | ⚠️ Query con `.order(by: "timestamp")` sin índice + bucle secuencial | 🔵 **Falta optimizar en iOS** |
| **Pestaña y Pantalla de Perfil + Cuadrícula de Recuerdos (3 columnas)** | ✅ `ProfileScreen` + `ProfileViewModel` | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Pestaña de Estadísticas (`DecisionDonutChart` + 4 Categorías)** | ✅ Dibujado en Canvas | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Ver Perfil de un Amigo desde la lista (Modo visitante)** | ✅ Soportado en `ProfileScreen` | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Pantalla de Veredicto / Resultados (`ResultScreen`)** | ✅ Interactiva y con veredicto real | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Ajustes de Cuenta: Desbloqueo de usuarios y Borrado permanente de cuenta** | ✅ `UnblockUserUseCase` + `DeleteAccountUseCase` | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Compartir Invitación nativa (`Share Sheet`) con `@username`** | ✅ En `AddFriendScreen` | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Patrones de Dominio (`Chain of Responsibility` + `Builder` + `State` + `Strategy`)** | ✅ `CapriceValidators` + `Builder` + `PollState` + `VerdictStrategy` | ⚠️ Validación en ViewModel | 🔵 **Falta en iOS** |
| **Votaciones Reales Persistidas en Firestore** | ✅ Completado (`feature/voting`) | ⏳ Pendiente | 🔵 **Falta en iOS** |

---

## 🗺️ 2. Estado de las Fases del Proyecto

```text
[ Fase 1: Autenticación y Cuentas (feature/authentication) ] ────► ✅ 100% Completada en Android e iOS
[ Fase 2: Amistades y Bloqueos (feature/friendships) ] ──────────► ✅ Completada (en iOS falta Share Sheet y desbloqueo)
[ Fase 3: Caprichos, Feed, Cámara y Avisos (feature/caprices) ] ─► 🟢 100% Completada en Android e iOS (Paridad Total)
[ Fase 4: Perfil, Recuerdos y Estadísticas (feature/profile) ] ──► 🚀 Android al 100% / Pendiente en iOS
[ Fase 5: Votaciones en Tiempo Real (feature/voting) ] ──────────► 🚀 Android al 100% / Pendiente en iOS
```

---

## 🤖 3. Estado en Android (Adrián) — ¡Todas las Fases al 100%!

Actualmente **Android tiene completadas las 5 Fases del proyecto**:
- **Fase 1 (`feature/authentication`):** Autenticación con Google y Firebase Auth, validación de `@username` único.
- **Fase 2 (`feature/friendships`):** Sistema de amigos en tiempo real, búsqueda, solicitudes y bloqueos.
- **Fase 3 (`feature/caprices`):** Creación de dudas con cámara nativa (`FileProvider`), compresión WebP, almacenamiento Base64 a 0€, avisos locales con `AlarmManager`, notificaciones remotas de caprichos de amigos y deep-linking por `capriceId`.
- **Fase 4 (`feature/profile`):** Perfil de usuario, cuadrícula de recuerdos, estadísticas de veredicto con donut en Canvas, modo visitante y borrado permanente de cuenta.
- **Fase 5 (`feature/voting`):**
  - Subcolección Firestore `caprices/{capriceId}/votes/{voterId}` con protección contra voto duplicado.
  - Patrón Estado (`PollState`: `Active`, `Voted`, `Author`, `Expired`) en el ciclo de vida del capricho.
  - Patrón Estrategia (`VerdictStrategy`: `Majority`, `Tie`, `NoQuorum`) para el cálculo del veredicto final.
  - Interacción táctil en `ActivePollScreen.kt` con barras animadas de porcentaje en tiempo real y recuento de votos reales.
  - Pantalla de veredicto final `ResultScreen.kt` vinculada al resultado real de la votación.
  - **73 tests unitarios superados con éxito** (`gradlew testDebugUnitTest`).

---

## 🍎 4. Tareas Pendientes en iOS (Daniel) — Para igualar los módulos de Android

Revisando el árbol de código de `caprichometro_ios` (`Caprichometro/Domain`, `Application`, `Infrastructure`), estos son los módulos y mejoras pendientes en iOS:

### Tarea 1: ⚡ Optimización de consultas Firestore, concurrencia y caché de perfiles
- **Mejoras clave a aplicar en iOS (ya optimizadas en Android):**
  1. **Eliminar orden compuesto en Firestore (`FirebaseCapriceRepository.swift`):** La consulta usa `.whereField("userId", isEqualTo: userID).order(by: "timestamp", descending: true)`. Sin índice compuesto en Firebase Console para `(userId, timestamp)`, la consulta falla con `failedPrecondition` o añade latencia. Se debe consultar solo por `userId` y ordenar en memoria con Swift (como ya hace `GetFriendsCapricesUseCase`).
  2. **Descarga concurrente con `withThrowingTaskGroup` (`GetFriendsCapricesUseCase.swift` y `NotifyFriendCapriceUseCase`):** La carga de caprichos itera con un bucle `for friend in friends` de forma **secuencial**. Con múltiples amigos genera N peticiones síncronas en serie. Debe paralelizarse con `withThrowingTaskGroup` para ejecutar todas las consultas simultáneamente en background.
  3. **Caché en memoria de perfiles (`UserProfile`):** Implementar una caché en memoria (diccionario concurrente o `NSCache`) para `getUserById(userID)` en `FirestoreUserProfileRepository`. Evita realizar peticiones a `users/{uid}` repetidas en cada refresco de feed o lista de amigos (tiempo de respuesta de 0 ms tras la primera carga).
  4. **Evitar recargas innecesarias al alternar pestañas (`LoggedInView.swift`):** No disparar la recarga de red del feed si ya hay datos en memoria (`items.isEmpty`), dejando el refresco manual para el botón o pull-to-refresh.

### Tarea 2: 👤 Pantalla de Perfil e Historial de Recuerdos (`ProfileView` + `ProfileViewModel`)
- Añadir la tercera pestaña **Perfil** en la barra de navegación inferior (`LoggedInView`).
- Conectar con Firestore para cargar los datos del usuario (`UserProfile`), sus caprichos publicados (`GetCapricesUseCase`, hasta 50) y su lista de amigos aceptados.
- Implementar la **Cuadrícula de Recuerdos (3 columnas)** mostrando la foto WebP (o fondo temático), pregunta, distintivo de estado y apertura del detalle al pulsar.
- Permitir abrir el **Perfil de un amigo** en modo visitante al seleccionarlo desde la lista de amigos (con botón de vuelta y ocultando ajustes privados).
- Mostrar un estado de carga (`ProgressView`) inicial limpio para evitar mostrar datos o placeholders antes de la respuesta de Firestore.

### Tarea 3: 📊 Pestaña de Estadísticas (`DecisionDonutChart` y Categorías)
- Dentro de `ProfileView`, añadir la pestaña **Estadísticas**:
  - Gráfico circular tipo dona con el porcentaje central (*"Hice caso de mis amigos en X de Y dudas"*).
  - Tarjeta *"Mis categorías"* con el desglose en 4 tipos (*Compras*, *Planes*, *Ropa* y *Otros*).

### Tarea 4: 🏁 Pantalla de Veredicto / Resultados (`ResultView`)
- Implementar la vista de veredicto final que muestra la pregunta, la foto del capricho, las barras porcentuales de cada opción calculadas mediante la estrategia de veredicto y el botón para volver al inicio.

### Tarea 5: ⚙️ Hoja de Ajustes, Desbloqueo de Usuarios y Borrado de Cuenta
- Implementar la hoja modal de **Ajustes (`⚙`)** en el perfil propio con:
  - **Editar perfil** (bio) y acceso directo a los **Ajustes de notificaciones del sistema** (`UIApplication.openSettingsURLString`).
  - **Privacidad — Usuarios bloqueados (`GetBlockedUsersUseCase` + `UnblockUserUseCase`):** Listar los usuarios bloqueados por la sesión actual y permitir desbloquearlos eliminando `userBlocks/{blockerId}/blockedUsers/{blockedUserId}`.
  - **Privacidad — Eliminar cuenta (`DeleteAccountUseCase`):** Borrado permanente limpiando `friendships`, liberando `usernames/{username}`, borrando `users/{uid}` y eliminando el usuario de Firebase Auth.

### Tarea 6: 🤝 Compartir Invitación con `@username` (`Share Sheet`)
- En la pantalla de amigos, añadir el botón **«Invitar a un amigo»** que abra la hoja nativa de compartir de iOS (`ShareLink` / `UIActivityViewController`) con el `@username` del usuario actual.

### Tarea 7: 🏛️ Patrones de Diseño en Dominio (`Chain of Responsibility` + `Builder` + `State` + `Strategy`)
- Desacoplar las validaciones de creación de capricho en una cadena `Validator` en la capa `Domain` y añadir el patrón `Caprice.Builder`.
- Adoptar la arquitectura del Patrón Estado (`PollState`) y Patrón Estrategia (`VerdictStrategy`) documentada en `shared-docs/architecture/modules/voting.md`.

### Tarea 8: 🗳️ Votaciones en Tiempo Real en Firestore (`feature/voting`)
- Crear `FirestoreVoteRepository.swift` implementando `VoteRepository`:
  - Escribir votos en la subcolección `caprices/{capriceId}/votes/{voterId}` con `option: 1 | 2`, `voterId` y `timestamp`.
  - Escuchar cambios en tiempo real con `addSnapshotListener` sobre la subcolección `votes`.
- Conectar la pantalla activa (`ActivePollView.swift`) para permitir votar pulsando en la opción A o B, mostrar las barras de porcentaje animadas en tiempo real una vez votado y bloquear votos cuando expire la cuenta atrás de 5 minutos.
