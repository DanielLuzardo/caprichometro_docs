# 🗺️ Hoja de Ruta Compartida — Caprichómetro (Android e iOS)

Estado real verificado directamente contra el código de ambos repositorios (`Caprichometro-Android` en `develop`/`feature/voting` y `caprichometro_ios` en `feature/caprices` `8cf06bd`) a fecha **6 de noviembre de 2026**. Actualización local del **7 de noviembre de 2026**: Android contrastado hasta `2cf1948`; iOS parte de `b001eec` (perfil, recuerdos, visitante, ajustes y desbloqueo) y añade en `feature/profile` la eliminación de cuenta, pendiente de commit y comprobación manual.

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
| **Pestaña y Pantalla de Perfil + Cuadrícula de Recuerdos (3 columnas)** | ✅ `ProfileScreen` + `ProfileViewModel` | ✅ Perfil propio y cuadrícula con estado Activa/Cerrada | 🟢 **Interfaz y lectura disponibles** |
| **Pestaña de Estadísticas (`DecisionDonutChart` + 4 Categorías)** | ✅ Dibujado en Canvas | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Ver Perfil de un Amigo desde la lista (Modo visitante)** | ✅ Soportado en `ProfileScreen` | ✅ `FriendProfileView` + `ProfileView` | 🟢 **Implementado en ambos** |
| **Abrir perfil del autor desde el `@nickname` del feed y detalle** | 🔴 El nickname todavía es texto en `HomeScreen` / `ActivePollScreen` | ✅ Ruta a `FriendProfileView`, también desde un aviso | 🟡 **Falta en Android** |
| **Pantalla de Veredicto / Resultados (`ResultScreen`)** | ✅ Interactiva y con veredicto real | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Hoja de Ajustes: Amigos, Notificaciones y Cerrar sesión** | ✅ `ProfileScreen` | ✅ `ProfileSettingsView`, con diseño Android | 🟢 **Implementado en ambos** |
| **Listar y desbloquear usuarios desde Privacidad** | ✅ `GetBlockedUsersUseCase` + `UnblockUserUseCase` | ✅ Mismos casos de uso y ruta de datos | 🟢 **Implementado en ambos** |
| **Borrado de cuenta, perfil/reserva de username y amistades** | ✅ `DeleteAccountUseCase` | ✅ `DeleteAccountUseCase`, con reautenticación previa | 🟢 **Implementado en ambos; no elimina caprichos/votos/bloqueos** |
| **Compartir Invitación nativa (`Share Sheet`) con `@username`** | ✅ En `AddFriendScreen` | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Patrones de Dominio (`Chain of Responsibility` + `Builder` + `State` + `Strategy`)** | ✅ `CapriceValidators` + `Builder` + `PollState` + `VerdictStrategy` | ⚠️ Validación en ViewModel | 🔵 **Falta en iOS** |
| **Votaciones Reales Persistidas en Firestore** | ✅ Completado (`feature/voting`) | ⏳ Pendiente | 🔵 **Falta en iOS** |

---

## 🗺️ 2. Estado de las Fases del Proyecto

```text
[ Fase 1: Autenticación y Cuentas (feature/authentication) ] ────► ✅ 100% Completada en Android e iOS
[ Fase 2: Amistades y Bloqueos (feature/friendships) ] ──────────► ✅ Completada (en iOS falta Share Sheet)
[ Fase 3: Caprichos, Feed, Cámara y Avisos (feature/caprices) ] ─► 🟢 100% Completada en Android e iOS (Paridad Total)
[ Fase 4: Perfil, Recuerdos y Estadísticas (feature/profile) ] ──► 🚀 Android al 100% / iOS: perfil, recuerdos, visitante, ajustes y desbloqueo; estadísticas y edición de bio pendientes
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
- [x] Añadir la tercera pestaña **Perfil** en `LoggedInView` y cargar el `UserProfile` propio por UID mediante `GetUserProfileUseCase`, con avatar de inicial y `@username` (`75d8a0a`).
- [x] Cargar los últimos 50 caprichos propios mediante `GetCapricesUseCase`, con progreso y error independientes del perfil (`7a9d1f4`).
- [x] Implementar la **Cuadrícula de Recuerdos (3 columnas)** con foto opcional recortada o fondo temático, pregunta, estado Activa/Cerrada y apertura del detalle existente. Los distintivos de veredicto dependen de los votos pendientes.
- [x] Ajustar exclusivamente el perfil iOS al aspecto Android: colores, avatar, márgenes, nombre, selector y degradados de recuerdos. Los indicadores de decisiones y la navegación de estadísticas siguen pendientes; no se muestran porcentajes ficticios.
- [x] Reutilizar la lista compartida de amigos aceptados/no bloqueados para abrir el modo visitante, sin otra escucha. La ruta se retira si desaparece la amistad.
- [x] Abrir el **Perfil de un amigo** desde su fila, «Ver perfil» en el menú o `@nickname` del feed/detalle (también abierto desde un aviso), con diseño Android, flecha de vuelta y controles privados ocultos. Su ViewModel y sus recuerdos son independientes del perfil propio; los detalles identifican al autor. Guardado en `2839f81`; comprobación manual a cargo del usuario.
- [x] Mostrar carga inicial, error diferenciado por perfil ausente, reintento y actualización manual; descartar respuestas canceladas, antiguas o de otra cuenta.

### Tarea 3: 📊 Pestaña de Estadísticas (`DecisionDonutChart` y Categorías)
- Dentro de `ProfileView`, añadir la pestaña **Estadísticas**:
  - Gráfico circular tipo dona con el porcentaje central (*"Hice caso de mis amigos en X de Y dudas"*).
  - Tarjeta *"Mis categorías"* con el desglose en 4 tipos (*Compras*, *Planes*, *Ropa* y *Otros*).

### Tarea 4: 🏁 Pantalla de Veredicto / Resultados (`ResultView`)
- Implementar la vista de veredicto final que muestra la pregunta, la foto del capricho, las barras porcentuales de cada opción calculadas mediante la estrategia de veredicto y el botón para volver al inicio.

### Tarea 5: ⚙️ Hoja de Ajustes, Desbloqueo de Usuarios y Borrado de Cuenta
- [x] Hoja inferior oscura con diseño Android: **Amigos** (con contador), **Notificaciones**, **Privacidad** y **Cerrar sesión** en rojo.
- [x] Amigos reutiliza la pantalla y la instancia compartida de amistades; Cerrar sesión conserva el flujo y el manejo de errores existentes.
- [x] Notificaciones abre los ajustes del sistema mediante `UIApplication.openNotificationSettingsURLString`.
- [x] **Privacidad — Usuarios bloqueados:** `GetBlockedUsersUseCase` lista los perfiles bloqueados por la sesión actual y `UnblockUserUseCase` borra únicamente su documento dirigido. Conserva el bloqueo inverso y no recrea la amistad. La lista tiene carga, vacío, error/reintento y progreso de desbloqueo.
- [ ] **Editar perfil** (bio).
- [x] **Privacidad — Eliminar cuenta (`DeleteAccountUseCase`):** Confirmación y reautenticación por contraseña/Google antes de limpiar `friendships`, reservas de `usernames`, `users/{uid}` y finalmente Firebase Auth. Indica los fallos parciales y permite reintentar. No elimina caprichos, votos ni bloqueos, igual que el flujo Android revisado.

La hoja y el desbloqueo están en `b001eec`. La eliminación de cuenta compila con SDK 27.2; 60 comprobaciones temporales cubren ajustes/desbloqueo y borrado sin Firebase real. La confirmación, la reautenticación y el borrado completo con una cuenta de prueba siguen pendientes en iPhone. El borrado es local sin commit; no cambia el esquema compartido ni las reglas.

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
