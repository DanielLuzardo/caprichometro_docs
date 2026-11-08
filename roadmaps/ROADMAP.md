# 🗺️ Hoja de Ruta Compartida — Caprichómetro (Android e iOS)

Estado contrastado directamente con el código de ambos repositorios el **7 de noviembre de 2026**: Android `develop`/`feature/voting` revisado hasta `851d2dc`; iOS `feature/profile` revisado hasta `7ab995b`, que añade Estadísticas con consulta de votos de dudas cerradas sobre la base de bio persistida de `a8aace0`. La ampliación local de iOS del mismo día añade al borrado de cuenta los caprichos propios, sus votos y los bloqueos salientes, con propagación de errores. La compilación y las comprobaciones de lógica están verificadas; las pruebas con Firebase real siguen pendientes.

Actualización de perfiles del **8 de noviembre de 2026**: Android `develop`/`feature/voting` contrastado hasta `057fad1` ya conecta los tres puntos del visitante a una hoja con eliminar/bloquear y confirmaciones. iOS añade ese mismo acceso reutilizando las acciones compartidas. Compilación y 41 comprobaciones locales verificadas; navegación y operaciones reales pendientes de prueba en iPhone. Se conserva el estado de las demás tareas de la revisión anterior.

---

Actualización de votaciones del **8 de noviembre de 2026**: iOS incorpora `ResultView`, `CalculateVerdictUseCase` y `StandardVerdictStrategy` sobre `5af86f8`, contrastados con Android `057fad1`. Abre resultados al vencer y directamente para caprichos cerrados, con ganador/empate/cero votos y acceso al perfil del autor amigo. Compilación y 17 comprobaciones de cálculo más 46 de integración verificadas; navegación/diseño y Firebase real pendientes de prueba en iPhone. En esa etapa, los distintivos de recuerdos seguían pendientes; se añaden en la ampliación siguiente.

Actualización de Recuerdos del **8 de noviembre de 2026**: iOS incorpora los distintivos de ganador sobre `f712ad1`, contrastados con Android `057fad1`. Reutiliza la lectura de Estadísticas y el cálculo del poll; reloj para activos, check verde para primera opción, cruz roja para segunda y sin marca de ganador para empate/cero votos. Compilación y 69 comprobaciones locales verificadas; diseño y lectura real en iPhone pendientes.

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
| **Feed Social de Inicio (20 dudas recientes de amigos)** | ✅ `HomeScreen` (Asíncrono en IO y tolerante a fallos) | ✅ `CapriceFeedView` | 🟢 Paridad total |
| **Avisos locales de duda propia (Inicio + Cierre a 5 min con app cerrada)** | ✅ `AlarmManager` + `BroadcastReceiver` | ✅ `UNTimeIntervalNotificationTrigger` | 🟢 Paridad total |
| **Cámara Nativa (Disparo directo al crear duda)** | ✅ `TakePicture` + `FileProvider` + Galería | ✅ `CapriceCameraPicker` + Galería | 🟢 Paridad total |
| **Aviso cuando un amigo sube un capricho (En vivo con app abierta)** | ✅ `ObserveFriendCapricesUseCase` + `FirestoreCapriceObservationRepository` | ✅ `ObserveFriendCapricesUseCase` | 🟢 Paridad total |
| **Recuperación al abrir la app del último capricho pendiente por amigo + Historial local** | ✅ `NotifyFriendCapriceUseCase` + `SharedPreferences` | ✅ `NotifyFriendCapriceUseCase` + `UserDefaults` | 🟢 Paridad total |
| **Abrir el capricho exacto por `capriceId` al pulsar cualquier notificación** | ✅ `GetNotificationCapriceUseCase` + `FirestoreCapriceDetailsRepository` | ✅ `CapriceNotificationRouter` + `GetNotificationCapriceUseCase` | 🟢 Paridad total |
| **Etiquetas de minutos restantes / hora de cierre en Feed y Detalle** | ✅ `Quedan X min` / `Cerró hace X min` + hora cierre | ✅ `Quedan X min` / `Cerró hace X min` + hora cierre | 🟢 Paridad total |
| **Optimización de consultas Firestore sin bloqueo de índice compuesto** | ✅ Query simple `whereEqualTo` + sort en memoria | ⚠️ Query con `.order(by: "timestamp")` sin índice + bucle secuencial | 🔵 **Falta optimizar en iOS** |
| **Pestaña y Pantalla de Perfil + Cuadrícula de Recuerdos (3 columnas)** | ✅ `ProfileScreen` + `ProfileViewModel` | ✅ Perfil propio y cuadrícula con reloj/veredicto y apertura de resultados | 🟢 **Interfaz y lectura disponibles; revisión manual iOS pendiente** |
| **Distintivos de veredicto en Recuerdos** | ✅ Check/cruz por mayoría y reloj activo | ✅ Mismos estados y colores, usando la carga compartida de Estadísticas | 🟢 **Implementado en ambos; prueba real iOS pendiente** |
| **Pestaña de Estadísticas (dona + 4 categorías)** | ✅ Canvas y votos de dudas cerradas | ✅ `ProfileStatisticsView` + `GetProfileStatisticsUseCase`, con lectura puntual de votos | 🟢 **Implementado en ambos; revisión manual iOS pendiente** |
| **Ver Perfil de un Amigo desde la lista (Modo visitante)** | ✅ `ProfileScreen` | ✅ `FriendProfileView` + `ProfileView` | 🟢 **Implementado en ambos** |
| **Eliminar o bloquear desde el perfil visitante** | ✅ `ModalBottomSheet` con confirmaciones y aislamiento (`44cf30a` / `1cf4bc1`) | ✅ Tres puntos, hoja, confirmaciones y acciones compartidas; prueba en iPhone pendiente | 🟢 **Implementado en ambos** |
| **Abrir perfil del autor desde feed, detalle y resultados** | ✅ Nickname/avatar en `HomeScreen`, `ActivePollScreen` y `ResultScreen` | ✅ Nickname en feed/detalle y título/avatar en resultados, también desde avisos | 🟢 **Implementado en ambos; navegación iOS pendiente de prueba manual** |
| **Pantalla de Veredicto / Resultados (`ResultScreen`)** | ✅ Interactiva y con veredicto real | ✅ `ResultView`, ganador/empate/cero votos, apertura automática y directa si cerrado | 🟢 **Implementado en ambos; revisión manual iOS pendiente** |
| **Biografía persistida y visible al visitar perfiles** | ✅ `UserProfile.bio` + `UpdateBioUseCase`, escritura parcial | ✅ `users/{uid}.bio`, edición propia y lectura de amigos | 🟢 **Campo compartido implementado; pruebas entre cuentas pendientes** |
| **Hoja de Ajustes: Amigos, Notificaciones y Cerrar sesión** | ✅ `ProfileScreen` | ✅ `ProfileSettingsView`, con diseño Android | 🟢 **Implementado en ambos** |
| **Listar y desbloquear usuarios desde Privacidad** | ✅ `GetBlockedUsersUseCase` + `UnblockUserUseCase` | ✅ Mismos casos de uso y ruta de datos | 🟢 **Implementado en ambos** |
| **Borrado de cuenta y limpieza asociada** | ⚠️ Añade caprichos propios, sus votos y bloqueos salientes; no comprueba todos los errores de limpieza | ✅ Mismo alcance, reautenticación, lotes de 450, errores y reintento; prueba real pendiente | 🟡 **Alcance alineado; robustez del borrado Android pendiente** |
| **Compartir Invitación nativa (`Share Sheet`) con `@username`** | ✅ En `AddFriendScreen` | 🔴 No existe en el repo | 🔵 **Falta en iOS** |
| **Patrones de Dominio (`Chain of Responsibility` + `Builder` + `State` + `Strategy`)** | ✅ `CapriceValidators` + `Builder` + `PollState` + `VerdictStrategy` | ⚠️ `VerdictStrategy` implementado; validación en ViewModel y `PollState` pendiente | 🟡 **Faltan Chain, Builder y State en iOS** |
| **Votaciones Reales Persistidas en Firestore** | ✅ Completado (`feature/voting`) | ✅ Guardado, voto propio, escucha, recuentos y barras en vivo; prueba real pendiente | 🟢 **Guardado, escucha y resultados implementados en ambos; pruebas reales pendientes** |

---

## 🗺️ 2. Estado de las Fases del Proyecto

```text
[ Fase 1: Autenticación y Cuentas (feature/authentication) ] ────► ✅ 100% Completada en Android e iOS
[ Fase 2: Amistades y Bloqueos (feature/friendships) ] ──────────► ✅ Completada (en iOS falta Share Sheet)
[ Fase 3: Caprichos, Feed, Cámara y Avisos (feature/caprices) ] ─► Base disponible en ambos; visor de fotos con zoom pendiente en iOS
[ Fase 4: Perfil, Recuerdos y Estadísticas (feature/profile) ] ──► Perfil, bio y estadísticas en ambos; menú visitante y distintivos de veredicto en ambos; comprobaciones reales pendientes
[ Fase 5: Votaciones en Tiempo Real (feature/voting) ] ──────────► Guardado, escucha, resultados y distintivos de recuerdos en ambos; pruebas reales pendientes
```

---

## 🤖 3. Estado en Android (Adrián) y tareas de paridad

Android `851d2dc` incluye las funciones descritas a continuación. El estado se ha contrastado con el código; las tareas y comprobaciones aún pendientes se distinguen al final del apartado:
- **Fase 1 (`feature/authentication`):** Autenticación con Google y Firebase Auth, validación de `@username` único.
- **Fase 2 (`feature/friendships`):** Sistema de amigos en tiempo real, búsqueda, solicitudes y bloqueos.
- **Fase 3 (`feature/caprices`):** Creación con cámara nativa (`FileProvider`), WebP/Base64, avisos locales propios y de amigos con la app abierta, deep-linking por `capriceId` y visor de fotos a pantalla completa en feed, poll y resultados, con zoom, arrastre y doble toque.
- **Fase 4 (`feature/profile`):** Perfil propio/visitante, bio en Firestore, recuerdos y estadísticas. El borrado añade caprichos propios y sus votos y bloqueos salientes antes de perfil/Auth. `DeleteAccountUseCase` todavía ignora los `Result.failure` de varias limpiezas; no se da por garantizado un borrado completo.
- **Fase 5 (`feature/voting`):**
  - Subcolección Firestore `caprices/{capriceId}/votes/{voterId}` con protección contra voto duplicado.
  - Patrón Estado (`PollState`: `Active`, `Voted`, `Author`, `Expired`) en el ciclo de vida del capricho.
  - Patrón Estrategia (`VerdictStrategy` con una `StandardVerdictStrategy` para mayoría, empate y cero votos), según el código real `057fad1`. Los tres nombres separados del diseño inicial no son clases implementadas.
  - Interacción táctil en `ActivePollScreen.kt` con barras animadas de porcentaje en tiempo real y recuento de votos reales.
  - Pantalla de veredicto final `ResultScreen.kt` vinculada al resultado real de la votación con avatar y título clicables hacia el perfil del autor en modo visitante.
  - Opciones del perfil visitante: Android conecta `removeFriend` y `blockUser` desde los tres puntos a una hoja inferior con confirmaciones en `44cf30a` / `1cf4bc1`. Al completar la acción vuelve atrás. Contrastado en `057fad1`; los métodos y su composición ya existían.
  - Robustez y prevención de crash en perfil: solución a `NullPointerException` en `verdictCache` (`ConcurrentHashMap`) ante recuerdos con 0 votos o empate mediante enum `CachedVerdict`.
  - Resultado de pruebas informado por Android en sus docs: **76 tests unitarios** (`gradlew testDebugUnitTest`). No se han reejecutado durante esta resolución del merge.

---

### Biografía Android: persistencia implementada y comprobaciones pendientes

La persistencia se incorporó en `81a4e0a` y está incluida en `851d2dc`. Ambos clientes utilizan el campo opcional `users/{uid}.bio`; se conserva la checklist de paridad diferenciando la implementación observada de las pruebas pendientes.

- [x] **Modelo y lectura:** `UserProfile.bio` con valor vacío por defecto y lectura de perfiles sin el campo.
- [x] **Caso de uso y escritura parcial:** `UpdateBioUseCase` y `updateBio` actualizan solo `bio`; el texto se recorta en Android y se actualiza la caché del perfil.
- [x] **Interfaz:** editor iniciado desde el perfil leído y visualización de la bio propia y de amigos. Android permite guardar una cadena vacía; iOS conserva la bio anterior si el borrador está en blanco. Android muestra texto de presentación si falta bio; iOS oculta esa línea.
- [ ] **Lectura defensiva:** comprobar un `bio` que no sea String sin invalidar el perfil entero; Android usa actualmente `getString`, mientras iOS usa conversión opcional con valor vacío.
- [ ] **Otras escrituras del perfil:** revisar `saveProfile`, que todavía usa `transaction.set` sin merge. La edición de bio ya es parcial, pero una reescritura del perfil completo puede eliminar campos opcionales.
- [ ] **Errores y sesión del editor Android:** conservar el borrador cuando falle el guardado, mostrar progreso y comprobar respuestas de otra cuenta. Actualmente el diálogo se cierra al iniciar la operación.
- [ ] **Comprobación real entre plataformas:** guardar/reabrir, refrescar la caché y verificar una bio de iOS en Android y viceversa. Estas pruebas reales no se han verificado durante este merge y siguen pendientes en iOS.

Referencia: [Contrato de Firebase — Usuarios](../architecture/firebase-data-contract.md#usuarios) y [flujo de biografía iOS](../architecture/modules/users-and-profile.md#110-biografía-persistida-ios--7-de-noviembre-de-2026). Se utiliza la colección `users` existente.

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
- [x] Implementar la **Cuadrícula de Recuerdos (3 columnas)** con foto opcional recortada o fondo temático, pregunta, estado Activa/Cerrada y apertura del detalle existente. Los distintivos de veredicto ya reutilizan los votos de Estadísticas, sin consultas adicionales por tarjeta.
- [x] Ajustar exclusivamente el perfil iOS al aspecto Android: colores, avatar, márgenes, nombre, selector y degradados de recuerdos. Los distintivos de veredicto de recuerdos ya están incorporados; estadísticas se incorpora en Tarea 3; no se muestran porcentajes ficticios.
- [x] Reutilizar la lista compartida de amigos aceptados/no bloqueados para abrir el modo visitante, sin otra escucha. La ruta se retira si desaparece la amistad.
- [x] Abrir el **Perfil de un amigo** desde su fila, «Ver perfil» en el menú o `@nickname` del feed/detalle (también abierto desde un aviso), con diseño Android, flecha de vuelta y controles privados ocultos. Su ViewModel y sus recuerdos son independientes del perfil propio; los detalles identifican al autor. Guardado en `2839f81`; comprobación manual a cargo del usuario.
- [x] Mostrar carga inicial, error diferenciado por perfil ausente, reintento y actualización manual; descartar respuestas canceladas, antiguas o de otra cuenta.
- [x] Añadir el menú de «Eliminar amigo» y «Bloquear usuario» en la cabecera de `FriendProfileView`, con hoja oscura y confirmaciones como Android `057fad1`. Reutiliza el ViewModel compartido y los casos existentes; añade progreso, errores/reintento, control de duplicados/cancelación/sesión y vuelta atrás tras éxito. El buscador actualiza su estado tras cada acción.
- [ ] Comprobar en iPhone las confirmaciones y cancelaciones, el regreso desde Amigos/feed/detalle y las operaciones reales. La compilación y 41 comprobaciones locales con repositorios ficticios están verificadas; no sustituyen esta prueba.

### Tarea 3: 📊 Pestaña de Estadísticas (`DecisionDonutChart` y Categorías)
- [x] Selector funcional Recuerdos/Estadísticas, dona de 92 puntos y tarjeta de cuatro categorías con el diseño Android, también en perfiles de amigos.
- [x] Categorías calculadas sobre los caprichos cargados del perfil (hasta 50), sin consultas nuevas para contarlos.
- [x] `GetProfileStatisticsUseCase` lee los votos de dudas cerradas en paralelo a través de `VoteRepository.getVotes` y `FirestoreVoteRepository`, sin escrituras ni listeners. Reutiliza el resultado para los mismos ID y admite refresco/reintento.
- [x] «Hice caso» se define como victorias de answer1 / todas las dudas cerradas, igual que el cálculo Android; no registra si el usuario siguió una decisión. La tarjeta lo explica y muestra X de Y coherente con el porcentaje. Sin dudas cerradas, `—`; errores reales con reintento.
- [x] Caché del resumen, control de sesión/propietario, cancelación y versiones para descartar resultados antiguos.
- [x] Cargar «Hice caso» al entrar al perfil propio o de un amigo, tras leer el perfil y sus recuerdos. Abrir Estadísticas reutiliza la consulta en marcha o su resultado, sin otra lectura por cambiar de pestaña. Con dudas cerradas sin votos da `0 %`; sin dudas cerradas muestra `—`. Los votos Android existentes cuentan y los errores no se convierten en cero. Compilación con SDK 27.2 y 42 comprobaciones locales verificadas el 8 de noviembre de 2026; revisión real en iPhone pendiente.
- [ ] Comprobar diseño, navegación y lectura real de votos Android en iPhone. Compila con SDK 27.2 y supera 32 comprobaciones temporales con repositorios ficticios; no se ejecutaron suites XCTest, simulador o Canvas. Implementado en `7ab995b`; pendiente de comprobación manual en iPhone.

Los distintivos de veredicto en recuerdos, la emisión de votos y la pantalla de resultados están implementados en `feature/voting`, con comprobaciones locales y prueba real en iPhone pendiente. «Ver todas» continúa como texto visual, igual que Android.

### Tarea 4: 🏁 Pantalla de Veredicto / Resultados (`ResultView`)
- [x] `ResultView` con pregunta, foto opcional, barras/cantidades, trofeo al ganador y mensajes propios de empate o ausencia de votos. `CalculateVerdictUseCase`/`StandardVerdictStrategy` reutilizan los votos confirmados del poll; no persisten campos ni abren otro listener.
- [x] Cabecera con inicial del autor y título/avatar clicables hacia `FriendProfileView` si sigue siendo un amigo accesible.
- [x] Abrir resultados unos 1,2 segundos después del cierre, como Android, y directamente si el capricho ya está cerrado. Segundo plano cancela la espera; al volver comprueba el plazo original.
- [x] Flecha y botón de vuelta: desde Crear limpia la ruta y selecciona Inicio; desde feed/recuerdos/avisos vuelve al origen. La cabecera del resultado no se duplica con la barra nativa.
- [ ] Comprobar en iPhone diseño, cierre y reapertura desde cada origen, regreso, foto y perfil. Compila con SDK 27.2 y supera 17 comprobaciones de cálculo y 46 de integración con datos ficticios; no acredita navegación real ni Firebase.

### Tarea 5: ⚙️ Hoja de Ajustes, Desbloqueo de Usuarios y Borrado de Cuenta
- [x] Hoja inferior oscura con diseño Android: **Amigos** (con contador), **Notificaciones**, **Privacidad** y **Cerrar sesión** en rojo.
- [x] Amigos reutiliza la pantalla y la instancia compartida de amistades; Cerrar sesión conserva el flujo y el manejo de errores existentes.
- [x] Notificaciones abre los ajustes del sistema mediante `UIApplication.openNotificationSettingsURLString`.
- [x] **Privacidad — Usuarios bloqueados:** `GetBlockedUsersUseCase` lista los perfiles bloqueados por la sesión actual y `UnblockUserUseCase` borra únicamente su documento dirigido. Conserva el bloqueo inverso y no recrea la amistad. La lista tiene carga, vacío, error/reintento y progreso de desbloqueo.
- [x] **Editar perfil** (bio en Firestore): diálogo oscuro, borrador, progreso/error y acceso desde ajustes o `+`. `UpdateUserBiographyUseCase` actualiza solo `users/{uid}.bio` del usuario actual. Los perfiles propios y de amigos muestran el campo opcional tras leer/actualizar; Android ya usa el mismo campo, con las diferencias del editor indicadas en el apartado 3.
- [x] **Privacidad — Eliminar cuenta (`DeleteAccountUseCase`):** Confirmación y reautenticación por contraseña/Google antes de limpiar caprichos propios con sus votos, bloqueos salientes, `friendships`, reservas de `usernames`, `users/{uid}` y finalmente Firebase Auth. Indica los fallos parciales y permite reintentar.
- [x] Ampliar el borrado iOS a caprichos propios y todos sus votos y a los bloqueos salientes. Consulta servidor, repite lotes de 450 y propaga los errores antes de Auth. Cada capricho permanece hasta limpiar sus votos y luego se borra individualmente, permitiendo reintentos sin agrupar padres con fotos grandes. No reutiliza el límite de 50 de los recuerdos.
- [ ] Comprobar la limpieza ampliada en Firebase con una cuenta de prueba, incluidos votos creados por amigos. La implementación local supera 76 comprobaciones con repositorios ficticios; no prueban permisos ni concurrencia reales. Android sigue pendiente de comprobar sus `Result.failure` de limpieza, como se indica en su apartado.

La hoja y el desbloqueo están en `b001eec`. La eliminación de cuenta compila con SDK 27.2; 60 comprobaciones temporales cubren ajustes/desbloqueo y borrado sin Firebase real. La confirmación, la reautenticación y el borrado completo con una cuenta de prueba siguen pendientes en iPhone. El borrado está guardado en `eab0293`; no cambia el esquema compartido ni las reglas. La persistencia de bio compila con SDK 27.2 y supera 27 comprobaciones temporales de lógica con repositorios ficticios, sin Firebase real. Implementado en `a8aace0`; pendiente la prueba en iPhone de guardado, reapertura y lectura desde otra cuenta. No cambia reglas; el campo opcional se documenta en el contrato.

### Tarea 6: 🤝 Compartir Invitación con `@username` (`Share Sheet`)
- En la pantalla de amigos, añadir el botón **«Invitar a un amigo»** que abra la hoja nativa de compartir de iOS (`ShareLink` / `UIActivityViewController`) con el `@username` del usuario actual.

### Tarea 7: 🏛️ Patrones de Diseño en Dominio (`Chain of Responsibility` + `Builder` + `State` + `Strategy`)
- Desacoplar las validaciones de creación de capricho en una cadena `Validator` en la capa `Domain` y añadir el patrón `Caprice.Builder`.
- [ ] Adoptar el patrón completo `PollState`; los estados actuales de UI no se dan por esa implementación.
- [x] `VerdictStrategy` con una implementación estándar y `CalculateVerdictUseCase`, siguiendo el código real Android. Los textos del veredicto permanecen en la vista iOS. Véase [votaciones, apartado 7](../architecture/modules/voting.md).

### Tarea 8: 🗳️ Votaciones en Tiempo Real en Firestore (`feature/voting`)
- [x] Ampliar `VoteRepository`/`FirestoreVoteRepository` para emitir y recuperar el voto propio en `caprices/{capriceId}/votes/{voterId}`, conservando `option: 1 | 2`, `voterId` y `timestamp` numérico en ms.
- [x] Conectar A/B en `ActivePollView` con `ActivePollViewModel` y `CastVoteUseCase`. Recupera el voto al reabrir, marca la opción, impide repetidos/autor/expirados y muestra progreso/error/reintento.
- [x] Guardado iOS mediante transacción, conservando un voto previo y comprobando capricho, amistad aceptada y bloqueos antes de crear. Compatible en datos con Android `057fad1`, cuyo adaptador usa `set`; no se cambian reglas.
- [ ] Probar guardado/restauración, permisos, plazo y concurrencia reales entre cuentas iOS/Android. Compila con SDK 27.2 y supera 40 comprobaciones locales de votación más 42 de regresión de Estadísticas, sin Firebase ni suites XCTest.
- [x] Escuchar votos en tiempo real mediante `ObserveVotesUseCase`/`AsyncThrowingStream` y mostrar recuentos y barras como Android. Porcentajes para autor, votantes y cerrados; total visible antes de votar. Tarjetas con borde interior y margen lateral para evitar recortes del `Form`. La primera lista debe estar confirmada por servidor. Tarea cancelable por sesión/acceso/segundo plano y reintento sin duplicar listeners.
- [ ] Comprobar la actualización en vivo entre iOS/Android, permisos, metadata del SDK y animaciones en iPhone. Compilación con SDK 27.2 y 39 comprobaciones temporales de escucha verificadas; se conservan 40 de guardado y 42 de Estadísticas, sin Firebase real ni suites XCTest.
- [x] Integrar resultados con el flujo de votos y el cálculo de veredicto (Tarea 4), esperando el primer snapshot confirmado y conservando datos previos ante errores.
- [x] Integrar los distintivos de veredicto de Recuerdos propios y de amigos. `ProfileDecisionStatistics.verdicts` conserva el resultado por ID; `GetProfileStatisticsUseCase` reutiliza las consultas existentes y `CalculateVerdictUseCase`. Reloj activo, check verde para primera opción, cruz roja para segunda; empate/cero votos sin marca.
- [x] Compartir reloj y tareas de carga/reintento en `ProfileView`, fuera del selector Recuerdos/Estadísticas. Caché por ID cerrados, carga/error/reintento en Recuerdos y sin listeners por tarjeta. Un cambio de pestaña no repite las consultas.
- [ ] Comprobar en iPhone el diseño con/sin foto, el cierre, el cambio de pestañas y la apertura de resultados. Compilación con SDK 27.2 y 69 comprobaciones locales con repositorios ficticios verificadas; no prueban Firebase ni navegación real.
