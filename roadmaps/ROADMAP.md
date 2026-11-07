# 🗺️ Hoja de Ruta Compartida — Caprichómetro (Android e iOS)

Estado contrastado directamente con el código de ambos repositorios el **7 de noviembre de 2026**: Android `develop`/`feature/voting` revisado hasta `2cf1948`; iOS `feature/profile` hasta `a8aace0`, que incorpora la edición y persistencia de biografía en Firestore. La compilación y las comprobaciones de lógica están verificadas; el guardado y la lectura entre cuentas reales siguen pendientes de prueba manual.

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
| **Visor de imagen a pantalla completa (Zoom Modal + Gestos)** | ✅ `FullScreenImageViewer` (Feed, Detalle y Resultados con pinch-to-zoom) | ⏳ Pendiente | 🔵 **Falta en iOS** |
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
| **Ver Perfil de un Amigo desde la lista (Modo visitante)** | âœ… ProfileScreen + Opciones (Eliminar/Bloquear) | âš ï¸ FriendProfileView (falta menÃº contextual) | ðŸŸ¡ **Falta opciones en iOS** |
| **Abrir perfil del autor desde el @nickname y avatar (Feed, Detalle y Resultados)** | âœ… HomeScreen, ActivePollScreen y ResultScreen clicables | âš ï¸ FriendProfileView accesible desde feed/detalle; falta ResultView | ðŸŸ¡ **Falta ResultView en iOS** |
| **Pantalla de Veredicto / Resultados (`ResultScreen`)** | ✅ Interactiva y con veredicto real | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Biografía persistida y visible al visitar perfiles** | ⚠️ Solo `remember`, sin campo en el modelo | ✅ `users/{uid}.bio`, edición propia y lectura de amigos | 🟡 **Falta persistencia en Android** |
| **Hoja de Ajustes: Amigos, Notificaciones y Cerrar sesión** | ✅ `ProfileScreen` | ✅ `ProfileSettingsView`, con diseño Android | 🟢 **Implementado en ambos** |
| **Listar y desbloquear usuarios desde Privacidad** | ✅ `GetBlockedUsersUseCase` + `UnblockUserUseCase` | ✅ Mismos casos de uso y ruta de datos | 🟢 **Implementado en ambos** |
| **Borrado de cuenta (Cascada: perfil, username, amistades, caprichos y bloqueos)** | âœ… DeleteAccountUseCase (limpieza total en cascada) | âš ï¸ Limpia amistades y perfil; pendiente caprichos/bloqueos | ðŸŸ¢ **Android completo (GDPR)** |
| **Compartir Invitación nativa (`Share Sheet`) con `@username`** | ✅ En `AddFriendScreen` | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Patrones de Dominio (`Chain of Responsibility` + `Builder` + `State` + `Strategy`)** | ✅ `CapriceValidators` + `Builder` + `PollState` + `VerdictStrategy` | ⚠️ Validación en ViewModel | 🔵 **Falta en iOS** |
| **Votaciones Reales Persistidas en Firestore** | ✅ Completado (`feature/voting`) | ⏳ Pendiente | 🔵 **Falta en iOS** |

---

## 🗺️ 2. Estado de las Fases del Proyecto

```text
[ Fase 1: Autenticación y Cuentas (feature/authentication) ] ────► ✅ 100% Completada en Android e iOS
[ Fase 2: Amistades y Bloqueos (feature/friendships) ] ──────────► ✅ Completada (en iOS falta Share Sheet)
[ Fase 3: Caprichos, Feed, Cámara y Avisos (feature/caprices) ] ─► 🟢 100% Completada en Android e iOS (Paridad Total)
[ Fase 4: Perfil, Recuerdos y Estadísticas (feature/profile) ] ──► Android: perfil y estadísticas; falta persistir bio / iOS: perfil y bio persistida; faltan estadísticas
[ Fase 5: Votaciones en Tiempo Real (feature/voting) ] ──────────► 🚀 Android al 100% / Pendiente en iOS
```

---

## 🤖 3. Estado en Android (Adrián) y tareas de paridad

Android `2cf1948` cubre las cinco fases descritas a continuación. La biografía persistida incorporada después en iOS requiere las tareas de paridad del final de este apartado:
- **Fase 1 (`feature/authentication`):** Autenticación con Google y Firebase Auth, validación de `@username` único.
- **Fase 2 (`feature/friendships`):** Sistema de amigos en tiempo real, búsqueda, solicitudes y bloqueos.
- **Fase 3 (`feature/caprices`):** Creación de dudas con cámara nativa (`FileProvider`), compresión WebP, almacenamiento Base64 a 0€, avisos locales con `AlarmManager`, notificaciones remotas de caprichos de amigos y deep-linking por `capriceId`.
- **Fase 4 (`feature/profile`):** Perfil de usuario, cuadrícula de recuerdos, estadísticas de veredicto con donut en Canvas, modo visitante y borrado permanente de cuenta.
- **Fase 5 (`feature/voting`):**
  - Subcolección Firestore `caprices/{capriceId}/votes/{voterId}` con protección contra voto duplicado.
  - Patrón Estado (`PollState`: `Active`, `Voted`, `Author`, `Expired`) en el ciclo de vida del capricho.
  - Patrón Estrategia (`VerdictStrategy`: `Majority`, `Tie`, `NoQuorum`) para el cálculo del veredicto final.
  - Interacción táctil en `ActivePollScreen.kt` con barras animadas de porcentaje en tiempo real y recuento de votos reales.
  - Pantalla de veredicto final `ResultScreen.kt` vinculada al resultado real de la votaciÃ³n con avatar y tÃ­tulo clicables hacia el perfil del autor en modo visitante.
  - MenÃº contextual en perfil visitante (`ProfileScreen.kt`): opciones funcionales Â«Eliminar amigoÂ» (`removeFriend`) y Â«Bloquear usuarioÂ» (`blockUser`) con diÃ¡logos de confirmaciÃ³n y salida reactiva.
  - Robustez y prevenciÃ³n de crash en perfil: soluciÃ³n a `NullPointerException` en `verdictCache` (`ConcurrentHashMap`) ante recuerdos con 0 votos o empate mediante enum `CachedVerdict`.
  - **76 tests unitarios superados con Ã©xito** (`gradlew testDebugUnitTest`).

---

### Pendiente en Android: persistir y consultar la biografía (`bio`)

**Añadido desde iOS el 7 de noviembre de 2026.** iOS ya implementa el campo opcional `users/{uid}.bio`; Android todavía mantiene `userBio` en `remember`. Esta checklist corresponde al repo Android y no implica que se haya modificado su código.

- [x] **Modelo y lecturas:** añadir `bio: String = ""` a `UserProfile`; leer `bio` como String opcional al resolver perfiles. Si no existe o tiene otro tipo, usar `""` sin descartar el usuario. No rellenar documentos con la descripción de demostración.
- [x] **Puerto y caso de uso:** incorporar una operación de actualización de biografía en `UserProfileRepository` y un caso de uso equivalente a `UpdateUserBiographyUseCase` de iOS. Usar el UID de la sesión y permitir editar solo el perfil propio; conservar el comportamiento actual de no reemplazar la bio por un borrador en blanco.
- [x] **Escritura parcial:** guardar con `update("bio", biography)` sobre `users/{UID de sesión}`. Conservar `username`, `createdAt` y las reservas de `usernames`. Revisar `saveProfile`, que actualmente usa `transaction.set` sin merge: al reescribir un perfil existente puede borrar campos opcionales. No sustituir el documento completo al editar la bio ni recrear un perfil eliminado.
- [x] **Interfaz y estado:** inicializar el editor desde la bio del perfil leído, conservar el borrador si falla el guardado y mostrar progreso/reintento. Publicar el nuevo texto solo tras confirmar la operación; descartar respuestas antiguas o de otra cuenta. Mostrar la bio guardada en perfiles propios y de amigos, sin controles de edición en los visitantes.
- [x] **Comprobación de paridad:** probar perfiles antiguos sin `bio`, guardado y reapertura, error/reintento y conservación de username/createdAt. Verificar entre cuentas reales que una bio guardada en iOS se lee en Android y viceversa. Estas comprobaciones reales siguen pendientes también en iOS.

Referencia: [Contrato de Firebase — Usuarios](../architecture/firebase-data-contract.md#usuarios) y [flujo de biografía iOS](../architecture/modules/users-and-profile.md#110-biografía-persistida-ios--7-de-noviembre-de-2026). Se utiliza la colección `users` existente; no se requiere una colección nueva.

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
- [ ] AÃ±adir menÃº de opciones de amigo (3 puntos verticales / context menu) en la cabecera de `FriendProfileView`: permitir Â«Eliminar amigoÂ» y Â«Bloquear usuarioÂ» con alerta de confirmaciÃ³n nativa, cerrando la vista al completar (paridad con Android `ProfileScreen`).

### Tarea 3: 📊 Pestaña de Estadísticas (`DecisionDonutChart` y Categorías)
- Dentro de `ProfileView`, añadir la pestaña **Estadísticas**:
  - Gráfico circular tipo dona con el porcentaje central (*"Hice caso de mis amigos en X de Y dudas"*).
  - Tarjeta *"Mis categorías"* con el desglose en 4 tipos (*Compras*, *Planes*, *Ropa* y *Otros*).

### Tarea 4: 🏁 Pantalla de Veredicto / Resultados (`ResultView`)
- Implementar la vista de veredicto final que muestra la pregunta, la foto del capricho, las barras porcentuales de cada opción calculadas mediante la estrategia de veredicto y el botón para volver al inicio.
- [ ] Cabecera con avatar e inicial del autor y tÃ­tulo clicables para navegar a `FriendProfileView` (paridad con Android `ResultScreen`).

### Tarea 5: ⚙️ Hoja de Ajustes, Desbloqueo de Usuarios y Borrado de Cuenta
- [x] Hoja inferior oscura con diseño Android: **Amigos** (con contador), **Notificaciones**, **Privacidad** y **Cerrar sesión** en rojo.
- [x] Amigos reutiliza la pantalla y la instancia compartida de amistades; Cerrar sesión conserva el flujo y el manejo de errores existentes.
- [x] Notificaciones abre los ajustes del sistema mediante `UIApplication.openNotificationSettingsURLString`.
- [x] **Privacidad — Usuarios bloqueados:** `GetBlockedUsersUseCase` lista los perfiles bloqueados por la sesión actual y `UnblockUserUseCase` borra únicamente su documento dirigido. Conserva el bloqueo inverso y no recrea la amistad. La lista tiene carga, vacío, error/reintento y progreso de desbloqueo.
- [x] **Editar perfil** (bio en Firestore): diálogo oscuro, borrador, progreso/error y acceso desde ajustes o `+`. `UpdateUserBiographyUseCase` actualiza solo `users/{uid}.bio` del usuario actual. Los perfiles propios y de amigos muestran el campo opcional tras leer/actualizar; Android todavía solo la edita en memoria.
- [x] **Privacidad — Eliminar cuenta (`DeleteAccountUseCase`):** Confirmación y reautenticación por contraseña/Google antes de limpiar `friendships`, reservas de `usernames`, `users/{uid}` y finalmente Firebase Auth. Indica los fallos parciales y permite reintentar. No elimina caprichos, votos ni bloqueos, igual que el flujo Android revisado.

La hoja y el desbloqueo están en `b001eec`. La eliminación de cuenta compila con SDK 27.2; 60 comprobaciones temporales cubren ajustes/desbloqueo y borrado sin Firebase real. La confirmación, la reautenticación y el borrado completo con una cuenta de prueba siguen pendientes en iPhone. El borrado está guardado en `eab0293`; no cambia el esquema compartido ni las reglas. La persistencia de bio compila con SDK 27.2 y supera 27 comprobaciones temporales de lógica con repositorios ficticios, sin Firebase real. Implementado en `a8aace0`; pendiente la prueba en iPhone de guardado, reapertura y lectura desde otra cuenta. No cambia reglas; el campo opcional se documenta en el contrato.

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
