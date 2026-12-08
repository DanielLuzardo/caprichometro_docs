# Gestión de Usuarios, Amistades y Perfil — Caprichómetro

Este documento describe la autenticación (email/Google Sign-In + App Check), la reserva atómica del `@username`, el modelo relacional de amistades/bloqueos/invitaciones, y el módulo de perfil con sus pestañas (*Recuerdos* y *Estadísticas*), foto WebP, ajustes y borrado seguro en cascada.

---

## 1. Esquemas de Flujo (con explicación de cada clase)

### 1.1 Flujo de Autenticación y Reserva Única de `@username` (`auth/`)

```text
[ 🔐 AuthScreen.kt / AuthView.swift — Login, registro, Google Sign-In (Credential Manager) y recuperar clave ]
       │
       ▼ (1. Usuario introduce email, contraseña y @username; selector BirthdayPickerDialog)
[ ⚙️ AuthViewModel.kt / .swift — Expone AuthState (isSubmitting/isLoading, error, user) y coordina el alta ]
       │
       ├──> [ 🛡️ UsernameRules.kt / .swift — Normaliza y valida formato: ^[a-z0-9_]{3,20}$ ]
       │
       ▼ (2. Crea o valida credenciales primero en Firebase Authentication para cumplir isSignedIn())
[ 🧠 RegisterUseCase / SignInUseCase / SignInWithGoogleUseCase + 🔑 FirebaseAuthRepository ]
       │  (Android protege además los SDK con AppCheckInstaller: Debug / Play Integrity)
       │
       ▼ (3. Reserva y guarda perfil garantizando unicidad mediante transacción)
[ ☁️ FirestoreUserProfileRepository — Ejecuta db.runTransaction:
      1º Comprueba que usernames/{username} esté libre (si falla o está ocupado: rollback de Auth)
      2º Reserva usernames/{username} ──> escribe users/{uid} con SetOptions.merge() ]
```

> **Nota sobre Google Sign-In y seguridad en Android:** `FirebaseAuthRepository` utiliza Android Credential Manager (`androidx.credentials:credentials` + `credentials-play-services-auth` + `googleid`), manejando explícitamente cancelaciones (`GetCredentialCancellationException`) y ausencia de cuentas (`NoCredentialException`), y generando y reservando un `@username` único desde el email (o nombre si no hay email) en la primera entrada. La fecha de nacimiento del registro todavía no se persiste en Firestore ni en `UserProfile`.

**Paridad de autenticación iOS (28 de noviembre de 2026):** `AuthViewModel` también impide el registro antes de cumplir 13 años; la fecha se valida en el cliente y no se persiste. `CompleteSocialSignInUseCase` completa Google Sign-In consultando `users/{uid}` y, si falta, genera una base de username desde el email o el nombre del proveedor y guarda el perfil con la reserva transaccional existente. La app no presenta la sesión como lista hasta completar ese proceso y cierra sesión si falla la comprobación o el guardado. Antes de borrar cuenta, iOS usa `ensureRecentLoginForDeletion`: exige un `lastSignInDate` menor de cuatro minutos antes de iniciar la limpieza, como Android; ya no solicita contraseña en el diálogo. No cambia el contrato de Firestore.

### 1.2 Flujo de Amistades, Bloqueos e Invitaciones ("Tu gente" — `friends/`)

```text
[ 🤝 AddFriendScreen.kt / FriendsListView.swift — Buscador, solicitudes, amigos aceptados y tarjeta VIP ]
       │
       ▼ (Acciones del usuario sobre amigos, solicitudes o enlaces compartidos)
[ ⚙️ FriendshipViewModel.kt / .swift — Mantiene FriendshipState (amigos, pendientes, búsqueda, bloqueados) ]
       │
       ├── 🔍 Buscar usuario ────> [ 🧠 SearchUserByUsernameUseCase — Consulta exacta + extrae InviteDeepLink al pegar texto ]
       ├── 🎟️ Invitar amigo ─────> [ 🔗 InviteDeepLink — Share Sheet con https://adrianrobaina102.github.io/Caprichometro-Android/invite/?u=... ]
       ├── ➕ Enviar solicitud ──> [ 🧠 SendFriendRequestUseCase — Crea/reabre friendships/{minUid_maxUid} en "pending" ]
       ├── 📥 Ver pendientes ────> [ 🧠 GetIncomingFriendRequestsUseCase — Solicitudes entrantes + perfil remitente ]
       ├── ✅ Aceptar / Rechazar -> [ 🧠 RespondToFriendRequestUseCase — Pasa a "accepted" o "declined" ]
       ├── 💔 Eliminar amigo ────> [ 🧠 RemoveFriendUseCase — Borra friendships/{minUid_maxUid} ]
       └── 🚫 Bloquear / Desbloq.> [ 🧠 BlockUserUseCase / UnblockUserUseCase — Transacción userBlocks + borrado amistad ]
                                          │
                                          ▼
                   [ ☁️ FirestoreFriendshipRepository — Adaptador Firestore (cache-first + errores reales propagados) ]
```

**Interfaz iOS de Amigos (24 de noviembre de 2026):** `SearchUserView` usa un `ScrollView` con `LazyVStack` en orden de encabezado/buscador, solicitudes, amigos e invitación. Las filas usan tarjetas oscuras, iniciales con la paleta de `ProfileStyle` y contadores de sección. Conserva `SearchUserViewModel`, `FriendRequestsViewModel` y `FriendInvitationViewModel`, así como las operaciones de búsqueda, solicitud, aceptar/rechazar, abrir perfil, eliminar, bloquear y compartir. El rediseño solo cambia presentación: no introduce lecturas, escrituras, campos ni reglas de Firestore.

**Autocompletado de usuarios en iOS:** `SearchUserView` solicita hasta diez resultados desde tres caracteres, con demora de 300 ms. `SuggestUsernamesByPrefixUseCase` normaliza, cancela y limita; `FirestoreUserProfileRepository.findUsernames` consulta por rango de IDs en `usernames`. La selección reutiliza la búsqueda exacta; el ViewModel valida consulta/versión y SwiftUI itera por valor. Funciona porque `match /{collection}/{document=**}` concede read/write a usuarios autenticados en casi todas las colecciones, incluyendo `list` de `usernames`; el `allow list: if false` específico no anula ese permiso. Revisar el comodín global antes de tratar las reglas como seguras.

**Estados de solicitudes y caché de bloqueos en iOS (`feature/friendships`, 28 de noviembre de 2026):** `observeFriendships(for:)` ya entrega todas las relaciones del UID, así que `FriendRequestsViewModel` deriva los destinatarios de solicitudes `pending` enviadas por la sesión sin abrir una segunda consulta. `SearchUserView` refleja amigo, solicitud entrante/saliente, relación existente o bloqueo y oculta «Añadir» cuando corresponde. `FirestoreFriendshipRepository` usa `FriendshipBlockCache`, compartida en el proceso, con TTL monotónico de 15 segundos, single-flight por usuario/pareja y lecturas paralelas para comprobar ambos sentidos. Bloquear/desbloquear invalida las entradas afectadas; cerrar sesión limpia la caché. No cambia el contrato ni las reglas Firebase.

**Puertos de amistad en iOS (`develop`, 30 de noviembre de 2026):** el dominio define `FriendshipReadRepository`, `FriendshipMutationRepository` y `UserBlockRepository`. `FriendshipRepository` los compone para que el adaptador Firestore siga siendo uno solo; los casos de uso reciben únicamente las operaciones que utilizan. La división no cambia consultas, transacciones, esquema ni reglas.

### 1.3 Flujo de Perfil, Fotos WebP, Recuerdos, Estadísticas y Ajustes (`profile/`)

```text
[ 👤 ProfileScreen.kt (Android) / ProfileView.swift (iOS) — Cabecera propia/visitante con BackHandler y < ]
       │
       ▼ (Al abrir la pestaña Perfil, tocar un avatar/tarjeta VIP o pulsar @amigo)
[ ⚙️ ProfileViewModel.kt — Carga perfil, amigos y recuerdos paginados de 18 en 18; calcula veredictos/estadísticas reales ]
       │
       ├──> [ 🧠 GetUserProfileUseCase / UserProfileRepository — Lee username, bio, photoUrl, locationCell ]
       ├──> [ 🧠 GetAcceptedFriendsUseCase — Cuenta amigos aceptados (oculto en modo visitante) ]
       ├──> [ 🧠 GetCapricesUseCase + VoteRepository — Dudas, votos reales y finalDecision ]
       │
       ├──> [ 🖼️ ProfileMemoriesTab.kt — Cuadrícula 3 columnas con miniaturas WebP y distintivos:
       │         reloj (Activa), ✅/❌ (ganador vs finalDecision), sello Verified en empate y "Pendiente" ]
       ├──> [ 📊 ProfileStatsTab.kt — DecisionDonutChart ("Hice caso en X de Y dudas") + 7 categorías ]
       └──> [ ⚙️ ProfileSettingsSheet.kt — ModalBottomSheet oscuro de Ajustes (solo perfil propio):
               ├── 📸 Cambiar/quitar foto ──> [ ImageCompressor (300px WebP 75%) -> UpdateProfilePhotoUseCase ]
               ├── ✏️ Editar biografía ─────> [ UpdateBioUseCase -> update("bio", trimmedBio) ]
               ├── 👥 Amigos / 🔔 Notif. ───> [ AddFriendScreen / Settings.ACTION_APP_NOTIFICATION_SETTINGS ]
               ├── 🔓 Privacidad/Bloqueos ──> [ GetBlockedUsersUseCase + UnblockUserUseCase ]
               ├── 🌐 Idioma ───────────────> [ AppLocaleManager (LocaleManager API 33+ / SharedPreferences + attachBaseContext) ]
               ├── 🚪 Cerrar sesión ────────> [ SignOutUseCase + invalidateSessionCaches() (4 MiB RAM + TTL) ]
               └── 🗑️ Eliminar cuenta ──────> [ DeleteAccountUseCase: 0. ensureRecentLoginForDeletion() ->
                                                  1. caprices+votes -> 2. userBlocks -> 3. friendships ->
                                                  4. profile+username -> 5. Firebase Auth (se detiene ante fallo) ] ]
```

> **Interactividad global de perfiles en Android:** mediante `resolveAuthorTapAction` en UI, tocar cualquier avatar o `@username` abre el destino adecuado sin elementos muertos: perfil propio (desde tus tarjetas o la tarjeta VIP), perfil visitante de amigo (con foto ampliable vía `FullScreenImageViewer`), o la hoja modal `GeneralAuthorProfileSheet` cuando el autor proviene del feed público **General** o de resultados de búsqueda no amigos (permitiendo abrir la búsqueda/solicitud en «Tu gente»).


### 1.4 Perfil propio iOS — entrega inicial del 7 de noviembre de 2026

Esta entrega añade la tercera pestaña y el perfil propio básico; el flujo Android anterior se conserva como referencia de los pasos posteriores.

```text
[ LoggedInView — Mantiene el ViewModel de la sesión y añade la pestaña Perfil ]
       │
       ▼
[ ProfileView — Muestra inicial, @username, carga, reintento y hoja de datos de cuenta ]
       │
       ▼
[ ProfileViewModel — Publica estado observable y descarta respuestas canceladas o antiguas ]
       │
       ▼
[ GetUserProfileUseCase — Solicita el perfil del UID actual y distingue un documento ausente ]
       │
       ▼
[ UserProfileRepository.findByID — Puerto existente para leer el perfil ]
       │
       ▼
[ FirestoreUserProfileRepository — Lee users/{uid} sin cambiar campos ni crear documentos ]
```

`UserProfileComposition.makeProfileViewModel()` inyecta las dependencias y el proveedor del UID. La hoja del engranaje solo muestra `username` y `createdAt`; no permite editar o borrar. El repositorio ficticio de la preview no accede a Firebase.

### 1.5 Recuerdos propios iOS — 7 de noviembre de 2026

```text
[ ProfileViewModel.load — Coordina perfil y recuerdos en paralelo, con errores separados ]
       ├──> [ GetUserProfileUseCase — Obtiene el perfil existente por UID ]
       └──> [ GetCapricesUseCase — Pide los últimos 50 caprichos del usuario ]
                    │
                    ▼
       [ FirestoreCapriceRepository — Filtra userId, ordena timestamp DESC y limita a 50 ]
                    │
                    ▼
[ ProfileView — Dibuja una LazyVGrid de tres columnas con identidad por caprice.id ]
                    │
                    ▼
[ ProfileMemoryCard — Muestra foto o fondo temático, pregunta y estado Activa/Cerrada ]
       ├──> [ CapriceImageView — Reutiliza Base64/HTTPS con recorte .fill para miniaturas ]
       └──> [ NavigationLink — Abre ActivePollView con el capricho y el cierre originales ]
```

`ProfileStyle` es un estilo local de presentación que reproduce los colores, márgenes, medidas y hash de color Android. La cabecera y el selector visual pertenecen solo al perfil iOS. «Dudas» y «resueltas» se calculan sobre los caprichos ya cargados (hasta 50); no son totales globales. «Hice caso» no tiene valor y el icono de estadísticas no navega. El `+` del avatar y el engranaje abren la hoja de ajustes propia descrita en 1.7; no editan el perfil.

El estado de las tarjetas se recalcula cada minuto, sin consultas. La carga de recuerdos tiene progreso, error/reintento y estado vacío; un error no oculta el perfil ni elimina la lista visible. Las respuestas antiguas, canceladas o de otra cuenta se descartan. Un capricho cerrado se abre en el detalle existente en `00:00`; no hay todavía una pantalla de resultados iOS.

Siguen pendientes estadísticas; la edición local se incorpora en 1.9 y la persistencia en 1.10; el borrado de cuenta se incorpora en 1.8; la hoja de ajustes y el desbloqueo se incorporan en 1.7. No se abre otra escucha de amistades ni se añade una colección de recuerdos. `UserProfile` conserva `id`, `username` y `createdAt`; `caprices` conserva el formato compartido actual.


### Estado actual de recuerdos iOS — 29 de noviembre de 2026

`ProfileViewModel` muestra 18 recuerdos por página, igual que Android. La primera consulta solicita 19 documentos para distinguir si queda contenido; «Cargar más recuerdos» aumenta el límite acumulado otros 18 y vuelve a pedir un documento de lookahead. Los recuerdos ya visibles se conservan si falla la siguiente carga y el ViewModel descarta respuestas de otra sesión o perfil. El perfil visitante aplica el filtro de audiencia antes de mostrar recuerdos. En el perfil propio, «Dudas» consulta el total por autor con `count` de Firestore, en paralelo con la primera página. Cargar más recuerdos no vuelve a pedir ni aumenta ese total. El recuento global del autor no se usa en el perfil visitante. La descripción inicial de 50 elementos en la sección 1.5 es histórica y queda sustituida por este flujo.

**Métrica actual «Hice caso» (29 de noviembre de 2026):** coincide con Android y compara la decisión final del autor (`finalDecision`) con la opción ganadora del veredicto. El numerador cuenta coincidencias; el denominador cuenta recuerdos cerrados con decisión final y resultado cargado. Un empate o una votación sin votos no gana, pero queda en el denominador si el autor confirmó una decisión. El porcentaje no afirma que el autor haya realizado la compra o el plan.

**Coste de Estadísticas y veredictos antiguos (29 de noviembre de 2026):** cada lectura de `votes` se hace una vez por capricho cerrado que necesite sus datos; no hay listeners ni consultas adicionales desde las tarjetas. `voteCountCache` conserva el recuento por ID y `verdictCache` conserva el veredicto por ID junto con el `finalDecision` que se usó para calcularlo. `ProfileViewModel` pide solo los resultados que faltan o cuyo `finalDecision` cambió y ejecuta como máximo cuatro lecturas a la vez, por tandas. Los resultados cargados se reutilizan al volver a Estadísticas o al cargar otra página; solo las lecturas exitosas entran en caché. Un cambio de perfil o sesión limpia ambas cachés. El límite de concurrencia regula el pico de solicitudes; la primera carga de un recuerdo aún requiere su lectura puntual de votos.

### 1.6 Perfiles de amigos iOS — modo visitante

```text
[ SearchUserView / CapriceFeedView / ActivePollView — Fila, menú o @nickname; conserva el UID seleccionado ]
       │
       ▼
[ FriendProfileView — Verifica la lista compartida y posee su propio ViewModel ]
       │
       ▼
[ UserProfileComposition — Inyecta targetUserID y el proveedor del UID de sesión ]
       │
       ▼
[ ProfileViewModel — Mantiene separados usuario visitado y sesión; protege respuestas tardías ]
       ├──> [ GetUserProfileUseCase — Lee users/{usuarioVisitado} por el repositorio existente ]
       └──> [ GetCapricesUseCase — Lee los últimos 50 caprichos de ese mismo UID ]
       │
       ▼
[ ProfileView — Reutiliza el diseño Android; isOwnProfile oculta los controles privados ]
       │
       ▼
[ ActivePollView — Abre el recuerdo seleccionado con authorUsername y la fecha original ]
```

El modo visitante muestra flecha de vuelta, `@username` en la cabecera, avatar y recuerdos. Oculta engranaje, `+` y hoja de datos de cuenta. La navegación vuelve a la lista de amigos o al feed de origen, y la pestaña propia conserva otra instancia de ViewModel. En el feed los botones del nickname y del contenido son hermanos; `PollRoute` conserva el capricho y el autor para abrir el detalle de forma independiente. En el detalle, el botón del nickname usa `caprice.userID` y vuelve al mismo capricho sin alterar su cierre. La hoja de notificaciones hereda la instancia de amistades mediante `ContentView`; el acceso requiere al autor en esa lista, sin una escucha adicional.

La disponibilidad se obtiene de la lista compartida de amigos aceptados/no bloqueados. Si el UID desaparece se retira la ruta; una carga cancelada no publica datos después. No hay otra escucha, modificación del contrato ni reglas nuevas. La comprobación es de navegación del cliente y no acredita protección adicional en el servidor.

---

### 1.7 Ajustes y desbloqueo iOS — 7 de noviembre de 2026

```text
[ ProfileView — Engranaje o + del perfil propio ]
       │
       ▼
[ ProfileSettingsView — Hoja oscura con tirador, fondo #161616 y esquinas de 28 puntos ]
       ├──> Amigos: cierra la hoja y abre SearchUserView con la instancia compartida
       ├──> Notificaciones: abre los ajustes nativos de notificaciones de esta app
       ├──> Cerrar sesión: cierra la hoja y reutiliza el flujo de ContentView / AuthViewModel
       └──> Privacidad y bloqueos
                    │
                    ▼
[ ProfileSettingsViewModel — Lista, progreso, errores y protección de sesión/cancelación ]
       ├──> GetBlockedUsersUseCase
       │       ├──> FriendshipRepository.blockedUserIDs(for: UID de sesión)
       │       └──> UserProfileRepository.findByID: resuelve los perfiles y los ordena
       └──> UnblockUserUseCase
               └──> FriendshipRepository.unblockUser(_:by:)
                            │
                            ▼
[ FirestoreFriendshipRepository — DELETE userBlocks/{UID de sesión}/blockedUsers/{UID elegido} ]
```

La consulta omite perfiles ausentes o mal formados y propaga errores reales de red/permisos; cargar la lista no borra nada. El desbloqueo solo quita su fila al confirmarse. No recrea `friendships` ni borra el bloqueo de la otra persona. El resultado de búsqueda compartido limpia su estado local tras un desbloqueo confirmado; enviar una nueva solicitud sigue comprobando bloqueos en ambos sentidos.

`UserProfileComposition.makeProfileSettingsViewModel()` inyecta los dos casos de uso y el UID de Firebase Auth. Cerrar la hoja cancela sus tareas y limpia el estado. Los resultados antiguos o de otra cuenta se descartan. Amigos no abre una nueva escucha; Cerrar sesión conserva la alerta y el reinicio de observación si falla. Idioma no forma parte de esta entrega; la edición local de bio se incorpora en 1.9. El borrado de cuenta se incorpora en 1.8.

### 1.8 Eliminar cuenta iOS — etapa inicial del 7 de noviembre de 2026

Esta etapa inicial se amplía con la limpieza de caprichos, votos y bloqueos salientes de 1.12; se conserva como historial.

```text
[ Perfil propio > Ajustes > Privacidad > Eliminar cuenta permanentemente ]
       │
       ▼
[ Confirmación de borrado en Privacidad ]
       │
       ▼
[ ProfileSettingsViewModel — Progreso, exclusión de acciones simultáneas y errores por etapa ]
       │
       ▼
[ DeleteAccountUseCase — Comprueba el UID de sesión entre etapas ]
       ├── 0. AuthRepository.ensureRecentLoginForDeletion: exige inicio de sesión en los últimos 4 minutos
       ├── 2. FriendshipRepository.deleteFriendships: limpia relaciones donde memberIDs contiene el UID
       ├── 3. UserProfileRepository.deleteProfile: elimina users/{uid} y reservas aún propiedad de ese UID
       └── 4. AuthRepository.deleteAccount: User.delete(), seguido de limpieza de la sesión Google
                    │
                    ▼
[ Observador existente de Auth — Regresa al acceso y detiene las escuchas de la sesión ]
```

El adaptador de amistades consulta en servidor y usa lotes de hasta 450 escrituras; la eliminación de perfil busca reservas por `uid` y revalida su propietario en una transacción. El caso de uso comprueba la sesión reciente antes de iniciar la limpieza y no continúa con Auth si falla una etapa. Si Auth falla después, se muestra que la cuenta sigue activa y se permite reintentar aunque el perfil ya no exista. Firestore y Auth no comparten una transacción; no se promete un borrado global atómico. La comprobación de cuatro minutos evita empezar una limpieza que Firebase Auth rechazaría por sesión antigua, pero no convierte el borrado en una operación atómica.

El alcance es el mismo que en Android `2cf1948`: amistades, perfil, reserva de username y cuenta de Auth. No se borran caprichos, votos ni documentos de bloqueo. No cambian campos ni reglas. *(Nota histórica de la implementación inicial.)* La comprobación actual de sesión reciente se documenta en la actualización de paridad de autenticación del 28 de noviembre de 2026.

### 1.9 Biografía local iOS — etapa inicial del 7 de noviembre de 2026

Esta etapa se sustituye por el flujo persistido de 1.10; se conserva como historial.

```text
[ Perfil propio: + del avatar / Ajustes > Editar perfil ]
       │
       ▼
[ ProfileView — Captura el UID; conserva biography en @State ]
       │
       ▼
[ ProfileBiographyEditor — Diálogo oscuro, campo multilínea y draft independiente ]
       ├──> Cancelar / tocar fuera: descarta el borrador y cierra
       └──> Guardar: si no está en blanco, onSave actualiza biography y cierra
```

El texto inicial y el comportamiento reproducen Android `2cf1948`, donde `userBio` y `tempBio` usan `remember`. En iOS la edición se ofrece solo en el perfil propio, debajo de `@username`. Editar perfil cierra primero ajustes; el `+` abre directamente. Se verifica el UID antes de aplicar el borrador; un cambio de perfil cierra el editor y restablece el estado local.

Es presentación en memoria, sin operación de dominio o Firebase. No cambia `UserProfile`, no usa UserDefaults y no persiste al recrearse la vista. No muestra el borrador propio en perfiles de amigos. En esta etapa inicial, la persistencia y consulta de biografías ajenas estaban pendientes; iOS las incorpora en 1.10; estadísticas y veredictos conservan su estado anterior.

### 1.10 Biografía persistida iOS — 7 de noviembre de 2026

```text
[ Editar perfil / + del avatar — ProfileBiographyEditor mantiene un borrador ]
       │ Guardar: progreso, cierre solo tras éxito y reintento si falla
       ▼
[ ProfileViewModel.saveBiography — UID de sesión y perfil propio; descarta resultados antiguos ]
       ▼
[ UpdateUserBiographyUseCase — Valida UID, texto no vacío y máximo de 160; llama al puerto ]
       ▼
[ UserProfileRepository.updateBiography(_:for:) ]
       ▼
[ FirestoreUserProfileRepository — updateData(["bio": texto]) en users/{UID de sesión} ]
       │ Confirmación
       ▼
[ UserProfile.bio — Modelo observable del perfil actualizado ]

[ Abrir/actualizar perfil propio o amigo ]
       └──> GetUserProfileUseCase -> findByID -> UserProfile.bio -> ProfileView
```

`bio` es opcional y se interpreta como vacío si falta o no tiene tipo String. No cambia la validez del resto del perfil. El inicializador anterior de `UserProfile` conserva sus llamadas por el valor por defecto. El guardado solo modifica ese campo, sin recrear perfiles ni cambiar username/createdAt. La UI mantiene el borrador ante un error y bloquea acciones simultáneas; una lectura previa no puede sobrescribir una bio recién guardada.

No se rellena la biografía de ejemplo de la fase local. La lectura no es en tiempo real: ocurre al abrir o actualizar. Android `851d2dc` ya adopta `users/{uid}.bio` y la edición parcial. Este apartado conserva la implementación y comprobaciones de la edición de biografía de noviembre; su comportamiento de campo vacío es histórico y ya no describe el código actual de iOS. El formato está en el contrato de Firebase.

Actualización del **8 de noviembre de 2026**, directamente en `develop`: `ProfileBiographyEditor` siempre solicita el guardado, también con un borrador vacío; `UpdateUserBiographyUseCase` deja de rechazarlo y se elimina el error `emptyBiography`. Se reutilizan la escritura parcial, la confirmación y los controles de sesión existentes; no cambia el esquema. Compilación con SDK 27.2 y 30 comprobaciones locales de biografía verificadas con repositorios ficticios. La interacción y el guardado real siguen pendientes de prueba en iPhone.

**Comportamiento actual de iOS (24 de noviembre de 2026):** el editor cierra sin escribir si el texto está vacío o solo contiene espacios; `UpdateUserBiographyUseCase` rechaza esos valores y limita la bio a 160 caracteres. Por tanto, no se borra una biografía existente con un guardado vacío.

### 1.11 Estadísticas iOS — 7 de noviembre de 2026

Esta etapa se conserva como historial; los resultados por recuerdo y el reloj compartido se incorporan en 1.14.

```text
[ ProfileView — Alterna Recuerdos / Estadísticas con indicador lima ]
       │
       ▼
[ ProfileStatisticsView — Dona, categorías, carga y reintento; perfil propio o visitante ]
       ├──> ProfileCategoryStatistics: cuenta las categorías de los recuerdos paginados que ya están cargados
       └──> ProfileViewModel.loadStatistics: controla ID cerrados, versión, sesión y propietario
                    │
                    ▼
[ GetProfileStatisticsUseCase — Filtra timestamp + 300_000 <= ahora y consulta en paralelo ]
                    │
                    ▼
[ VoteRepository.getVotes — Puerto de solo lectura ]
                    │
                    ▼
[ FirestoreVoteRepository — GET servidor: caprices/{capriceID}/votes ]
                    │
                    ▼
[ ProfileDecisionStatistics — firstOptionWins / closedCount; entero sin redondear ]
```

La tarjeta conserva «Hice caso» como Android, pero explica que el porcentaje representa dudas cerradas en las que ganó la primera opción; no confirma una acción posterior del usuario. Incluye empates/sin votos en el denominador; sin dudas cerradas muestra `—`. El texto X de Y representa las mismas cantidades que el porcentaje. En iOS, las estadísticas clasifican Compra, Plan, Ropa, Tecnología, Comida, Viajes y Otro; las categorías nuevas se filtran también en «Ver todas». Android conserva por ahora Compras, Planes, Ropa y Otros y su formulario solo crea Compra/Plan.

Actualización del 8 de noviembre de 2026: tras cargar el perfil y sus recuerdos, `ProfileViewModel.load()` llama a `loadStatistics(at: Date())`, comprobando primero la versión, sesión y propietario. La cabecera calcula «Hice caso» antes de abrir Estadísticas, también en visitantes. Abrir esa pestaña reutiliza el resultado o la consulta que ya esté en marcha para los mismos ID cerrados. Refrescar el perfil invalida la caché y vuelve a consultar; Reintentar fuerza una lectura mediante una tarea separada del reloj. En Estadísticas, el reloj solo cambia la clave al cerrar otra duda y no repite consultas cada minuto si los ID no cambian. El ViewModel conserva el último resultado para esos ID y descarta peticiones de otra carga/cuenta/perfil. Los fallos reales se muestran con reintento, conservando un resultado anterior cuando existe. No se añaden escrituras, listeners de votos, campos, índices o reglas. La emisión de votos, el poll/resultados y los distintivos de veredicto de los recuerdos continúan pendientes.

Con dudas cerradas sin votos, el resumen es `0 %`; sin dudas cerradas, la interfaz mantiene `—`. Puede haber votos de Android y un porcentaje real distinto de cero aunque iOS no permita emitirlos todavía. Los errores no se transforman en votos vacíos. La ampliación compila con SDK 27.2 y supera 42 comprobaciones temporales con repositorios ficticios, sin Firebase ni suites XCTest; lectura real y cabecera nativa pendientes de prueba en iPhone. No cambia el contrato de datos ni las dependencias.

### 1.12 Borrado ampliado de cuenta iOS — 7 de noviembre de 2026

```text
[ Perfil > Ajustes > Privacidad > Eliminar cuenta ]
       │
       ▼
[ DeleteAccountUseCase — mismo UID en todas las etapas; propaga errores ]
       ├── 0. AuthRepository.ensureRecentLoginForDeletion (ventana de 4 minutos)
       ├── 1. CapriceRepository.deleteCaprices(for: uid)
       │       └── FirestoreCapriceRepository
       │             ├── GET servidor: caprices where userId == uid, hasta 450
       │             ├── Por cada capricho: borrar votes en lotes repetidos de hasta 450
       │             ├── Tras limpiar los votos de cada capricho: borrar ese padre individualmente
       │             └── Repetir hasta no encontrar caprichos propios
       ├── 2. FriendshipRepository.deleteBlocks(for: uid)
       │       └── GET servidor + lotes: userBlocks/{uid}/blockedUsers
       ├── 3. FriendshipRepository.deleteFriendships(for: uid)
       ├── 4. UserProfileRepository.deleteProfile(for: uid)
       └── 5. AuthRepository.deleteAccount(userID: uid)
```

Los dos puertos nuevos son obligatorios y `UserProfileComposition` conecta sus implementaciones reales. La consulta de borrado no usa el límite de 50 de los recuerdos. Cada capricho se conserva mientras se borran sus votos: si falla una consulta o un commit, el reintento todavía puede encontrar ese padre. Después se borra individualmente para no agrupar muchos documentos con fotos Base64 grandes en una escritura. Las lecturas de borrado usan servidor, no una caché vacía como prueba de limpieza. Se comprueba la sesión antes y después de las consultas y antes de seguir con las etapas restantes.

El alcance coincide con Android `851d2dc`: todos los votos dentro de los caprichos propios y los bloqueos creados por la cuenta, además de la limpieza previa. No incluye votos propios en caprichos ajenos ni bloqueos creados por otros. Las fotos Base64 desaparecen con el documento del capricho; no hay una operación adicional de Storage. La confirmación enumera el alcance. Si falla una limpieza, no se llama a Auth y se avisa de que parte de los datos puede haberse borrado; si falla Auth al final, se indica que la cuenta sigue activa. Ambos casos permiten reintentar. La operación completa no es una transacción global entre Firestore y Auth ni un bloqueo frente a escrituras concurrentes.

Compilación verificada con SDK 27.2 para iOS Simulator arm64, sin arrancar simulador ni Canvas. Un ejecutable temporal superó 76 comprobaciones de lógica con repositorios ficticios: orden, UID, fallos de las etapas nuevas, interrupción antes de Auth, reintento, cancelación, progreso y duplicados, además de la regresión de ajustes. No ejecuta Firebase ni suites XCTest. El borrado real y los permisos se comprueban después con una cuenta de prueba; no se han borrado cuentas reales. No cambian campos, reglas ni dependencias.

### 1.13 Eliminar y bloquear desde el perfil visitante iOS — 8 de noviembre de 2026

```text
[ Perfil de un amigo — tres puntos de ProfileView ]
       │
       ▼
[ FriendProfileView > FriendProfileOptionsView — hoja con @username y dos acciones ]
       │ seleccionar acción, cerrar hoja y confirmar
       ▼
[ Tarea SwiftUI + FriendRequestsViewModel compartido — progreso y exclusión de duplicados ]
       ├── Eliminar: RemoveFriendUseCase > removeFriendship (transacción existente)
       └── Bloquear: BlockUserUseCase > blockUser (bloqueo y retirada de amistad existentes)
                    │
                    ├── Éxito: actualiza la lista compartida y vuelve atrás
                    └── Error: conserva el perfil y muestra un mensaje; se puede reintentar
```

La hoja reproduce la composición de Android `057fad1` (colores, username, filas, separador y esquinas de 28). No modifica el perfil propio ni las pantallas de recuerdos/estadísticas. `ProfileView` recibe un callback opcional para abrir las opciones; sus llamadas anteriores conservan valores por defecto. El archivo Swift nuevo entra en el target de aplicación por la carpeta sincronizada de Xcode; no requiere paquetes ni cambios del proyecto.

La vista usa la misma instancia por entorno de `FriendRequestsViewModel`; no abre una segunda observación. Tras volver de una operación asíncrona, eliminar/bloquear comprueban cancelación y UID antes de modificar listas o publicar errores. Las rutas ya existentes retiran el perfil si el UID desaparece de amigos. Cuando se abre desde el buscador, sus callbacks restablecen el estado de solicitud tras eliminar y marcan el resultado como bloqueado tras bloquear. El borrado de amistad y el bloqueo conservan sus operaciones de dominio/Firebase anteriores, sin campos, reglas o colecciones nuevas.

Compilación verificada con SDK 27.2 para iOS Simulator arm64 y 41 comprobaciones temporales con repositorios ficticios, sin Firebase ni suites XCTest. La hoja nativa, confirmaciones, cancelación, vuelta atrás desde cada acceso y operaciones reales se prueban después en iPhone; no se han abierto simuladores ni Canvas.

### 1.14 Veredictos en Recuerdos iOS — 8 de noviembre de 2026

Implementado sobre iOS `f712ad1`, contrastado con `ProfileScreen` y `ProfileViewModel` de Android `057fad1`. Se conserva su diseño: círculo inferior izquierdo de 26 puntos, reloj activo, check verde `#9EE03A` para mayoría de `answer1` y cruz roja `#E5484D` para mayoría de `answer2`. Empate positivo y cero votos no llevan marca; el estado sin cargar tampoco inventa una. La etiqueta de accesibilidad informa del resultado.

```text
ProfileViewModel.load / ProfileView: reloj común y reintento
    └── loadStatistics: caché por ID cerrados + versión/sesión/perfil
        └── GetProfileStatisticsUseCase (hasta 50 caprichos del perfil)
            └── VoteRepository.getVotes por capricho cerrado, en paralelo
                └── CalculateVerdictUseCase > StandardVerdictStrategy
                    └── ProfileDecisionStatistics.verdicts: [ID: VerdictResult]
                        ├── firstOptionWins / closedCount > Hice caso
                        └── ProfileMemoryCard > reloj / check / cruz / sin marca
```

El caso de uso ya consultaba esos votos para Estadísticas; ahora devuelve también el resultado por ID y reutiliza el cálculo del poll. Las tarjetas reciben `outcome`, sin acceder a repositorios ni Firebase. El resumen conserva el inicializador anterior con un diccionario vacío por defecto; las lecturas reales rellenan el mapa. No añade campos o colecciones.

`ProfileView` coordina un solo reloj y las tareas de carga/reintento fuera del selector de pestañas. La clave contiene perfil, conjunto de ID cerrados y carga de recuerdos; no incluye el minuto ni la sección seleccionada. El ViewModel evita repetir consultas ya cargadas o en marcha. Cuando se detecta otra duda cerrada, vuelve a cargar el conjunto; si no cambia, no consulta cada minuto. `ProfileStatisticsView` dibuja sus tarjetas y comunica el reintento mediante un callback. Recuerdos muestra también carga/error/reintento, conservando el diseño de la cuadrícula.

Los resultados puntuales mantienen las protecciones existentes de cancelación, versión, propietario y sesión. Un fallo no se convierte en cero votos; se conserva el resumen previo para el mismo conjunto o se muestra sin datos. No se añaden listeners por recuerdo: refrescar el perfil o reintentar recoge votos confirmados después de esa lectura. Al pulsar un recuerdo cerrado, la ruta existente abre `ResultView` con su escucha en vivo.

Verificado: compilación con SDK 27.2 para iOS Simulator arm64 y **69 comprobaciones temporales** con repositorios ficticios (42 anteriores y 27 nuevas de resultados por capricho, caché compartida, mayorías/empate/sin votos, visitante, cierre, límite 50, errores/reintento, cancelación y sesión). Sin suites XCTest, simulador/Canvas ni Firebase real. Pendiente comprobar en iPhone el diseño con/sin foto, el cambio de pestañas, la actualización al cerrar y la navegación al resultado.

## 2. Guía Rápida de Clases (¿Qué hace cada archivo?)

### A. Submódulo de Autenticación (`auth/`)

| Clase (Android `.kt` / iOS `.swift`) | Capa | ¿Qué hace en una frase? |
| --- | --- | --- |
| `User.kt` / `SessionUser.swift` | Domain | Representa la sesión básica autenticada (`uid` y `email`). |
| `UserProfile.kt` / `.swift` | Domain | Perfil público (`uid`, `username`, `createdAt`, `bio`, `photoUrl`); Android añade `locationCell` opcional (iOS aún no lo persiste). |
| `UsernameRules.kt` / `.swift` | Domain | Normaliza quitando `@` y pasando a minúsculas; valida `^[a-z0-9_]{3,20}$`. |
| `AuthRepository.kt` / `.swift` | Domain | Puerto (interfaz) de login, registro, recuperación de contraseña, comprobación de sesión reciente (`ensureRecentLoginForDeletion`) y cierre/borrado. |
| `UserProfileRepository.kt` / `.swift` | Domain | Puerto para leer/guardar perfil, reclamar `@username`, actualizar `bio`/`photoUrl`/`locationCell` y caché (`getCachedUserById`). |
| `SignInUseCase` / `RegisterUseCase` | Application | Coordinan inicio de sesión y alta (primero Auth antes de consultar `usernames/{username}` para cumplir `isSignedIn()`, con rollback si falla). |
| `SignInWithGoogleUseCase` | Application | Autentica con credencial de Google y detecta si falta elegir `@username` por primera vez. |
| `ResetPasswordUseCase` | Application | Envía el correo de restablecimiento de contraseña a través de Firebase Auth. |
| `EnsureUserProfileUseCase` | Application | Comprueba al arrancar si el usuario autenticado ya tiene documento `users/{uid}` completo. |
| `FirebaseAuthRepository` | Infrastructure | Implementación conectada a `FirebaseAuth` y Credential Manager (`googleid`), propagando `CancellationException`. |
| `AppCheckInstaller` (`debug/` y `release/`) | Infrastructure | Registra Firebase App Check (`DebugAppCheckProviderFactory` en desarrollo, `PlayIntegrityAppCheckProviderFactory` en release). |
| `FirestoreUserProfileRepository` | Infrastructure | Transacción atómica con `SetOptions.merge()`, escrituras parciales (`bio`, `photoUrl`, `locationCell`), caché TTL de 60 s, lectura `Source.CACHE` y `Mutex` anti-estampida. |
| `AuthViewModel` | UI / Presentation | Gestiona el estado reactivo (`AuthState`) y limpia el estado de sesión en el cierre sin duplicar llamadas a `signOut()`. |
| `AuthScreen.kt` / `AuthView.swift` | UI / Presentation | Interfaz oscura de login, registro (`BirthdayPickerDialog`), Google Sign-In y bienvenida para elegir `@username`. |

### B. Submódulo de Amistades, Bloqueos e Invitaciones (`friends/`)

| Clase (Android `.kt` / iOS `.swift`) | Capa | ¿Qué hace en una frase? |
| --- | --- | --- |
| `Friendship.kt` / `.swift` | Domain | Entidad de relación (`pending`, `accepted`, `declined`, compatibilidad `rejected`) con ID canónico `minUid_maxUid`. |
| `InviteDeepLink.kt` / `FriendInvitationLink.swift` | Domain | Construye enlaces `https://adrianrobaina102.github.io/Caprichometro-Android/invite/?u=...` / `caprichometro://invite/...` y extrae `@username` al pegar texto o abrir un link. |
| `FriendshipRepository.kt` / `.swift` | Domain | Puerto agregado que implementa el adaptador Firestore; en iOS compone los tres puertos específicos de lectura, mutación y bloqueo. |
| `FriendshipReadRepository` | Domain | Lee y observa solicitudes y amistades aceptadas; se declara en `FriendshipRepository.swift`. |
| `FriendshipMutationRepository` | Domain | Envía, responde, elimina y limpia relaciones de amistad; se declara en `FriendshipRepository.swift`. |
| `UserBlockRepository` | Domain | Consulta, crea, elimina y borra bloqueos entre usuarios; se declara en `FriendshipRepository.swift`. |
| `SearchUserByUsernameUseCase` | Application | Busca un perfil por `@username` ocultando usuarios con bloqueo activo en cualquiera de los dos sentidos. |
| `SendFriendRequestUseCase` | Application | Valida ausencia de bloqueo/amistad aceptada y crea o reactiva la solicitud en `"pending"`. |
| `GetIncomingFriendRequestsUseCase` | Application | Obtiene solicitudes pendientes recibidas junto con el `UserProfile` de cada remitente. |
| `GetAcceptedFriendsUseCase` | Application | Devuelve los perfiles de amigos aceptados excluyendo usuarios bloqueados y propagando errores reales. |
| `RespondToFriendRequestUseCase` | Application | Acepta (`"accepted"`) o rechaza (`"declined"`) una solicitud de amistad entrante. |
| `RemoveFriendUseCase` | Application | Elimina `friendships/{minUid_maxUid}` para dejar de ser amigos. |
| `BlockUserUseCase` / `UnblockUserUseCase` | Application | Bloquear crea `userBlocks` y elimina amistad en transacción; desbloquear borra solo el bloqueo propio. |
| `GetBlockedUsersUseCase.kt` / `.swift` | Application | Lista los perfiles que tienes bloqueados para gestionarlos en Ajustes > Privacidad. |
| `FirestoreFriendshipRepository` | Infrastructure | Implementa consultas, transacciones de bloqueo, caché local y `deleteBlocksForUser` / `deleteFriendshipsForUser`. |
| `FriendshipViewModel` | UI / Presentation | Expone el estado de amigos, solicitudes, búsquedas (con soporte de enlaces/texto VIP) y bloqueos. |
| `AddFriendScreen.kt` / `FriendsListView.swift` | UI / Presentation | Pantalla *"Tu gente"* con buscador, solicitudes pendientes, amigos aceptados interactivos (`onViewProfile`) y tarjeta VIP (`onOpenOwnProfile`). |

### C. Submódulo de Perfil, Recuerdos y Estadísticas (`profile/`)

| Clase (Android `.kt` / iOS `.swift`) | Capa | ¿Qué hace en una frase? |
| --- | --- | --- |
| `UpdateBioUseCase.kt` / `UpdateUserBiographyUseCase.swift` | Application | Actualiza parcialmente `users/{uid}.bio` (admite cadena vacía para borrarla). |
| `UpdateProfilePhotoUseCase.kt` / `UpdateUserPhotoUseCase.swift` | Application | Actualiza o borra parcialmente `users/{uid}.photoUrl` tras comprimir a WebP 300 px (75%). |
| `DeleteAccountUseCase.kt` / `.swift` | Application | Verifica sesión reciente y borra en orden estricto caprichos+votos, bloqueos, amistades, perfil/username y Auth; se detiene ante cualquier error. |
| `ProfileViewModel.kt` / `.swift` | UI / Presentation | Coordina perfil, caprichos (hasta 50), estadísticas, veredictos (con `finalDecision` / empates), edición de bio/foto y acciones de visitante. |
| `ProfileScreen.kt` / `ProfileView.swift` | UI / Presentation | Cabecera adaptativa (propio vs visitante con `<` y `BackHandler`), `UserAvatar` ampliable (`FullScreenImageViewer`) y métricas reales. |
| `ProfileMemoriesTab.kt` / `ProfileMemoryCard.swift` | UI / Presentation | Cuadrícula de 3 columnas con miniaturas WebP, etiqueta `Pendiente`, reloj activo, ✅/❌ y sello `Verified` en empates decididos. |
| `ProfileStatsTab.kt` / `ProfileStatisticsView.swift` | UI / Presentation | Gráfico circular `DecisionDonutChart` (*"Hice caso en X de Y dudas"*) y categorías. Android conserva cuatro grupos; iOS clasifica siete. Android usa `ProfileCategoriesSheet`; iOS «Ver todas» abre `ProfileCategoryCapricesSheet`, filtra los últimos 50 caprichos cargados y cada fila navega al poll/resultado. |
| `ProfileSettingsSheet.kt` / `ProfileSettingsView.swift` | UI / Presentation | Hoja inferior oscura de Ajustes: *Editar perfil*, *Amigos*, *Notificaciones* nativas, *Privacidad* (desbloqueo/borrado), *Idioma* (`AppLocaleManager` bilingüe `es`/`en`) y *Cerrar sesión*. |
| `UserAvatar.kt` / `UserAvatarView.swift` | UI / Presentation | Renderiza `photoUrl` desde Data URI WebP/JPEG/JPG/PNG o HTTPS de Firebase Storage/Google Cloud Storage (Android `ImageModelHelper` con caché de 4 MiB / iOS `UserAvatarStore`); muestra la inicial pastel como respaldo. |
| `FullScreenImageViewer.kt` / `.swift` | UI / Presentation | Visor ampliable con pellizco/doble toque para fotos de caprichos y avatares grandes de amigos. |

---

## 3. Reglas de Negocio Clave

1. **Registro y reserva de `@username` único:** Si las reglas de `usernames/{username}` requieren sesión (`isSignedIn()`), primero se crea la cuenta Firebase Auth; después se comprueba disponibilidad y se reserva `usernames/{username}` + `users/{uid}` en una transacción atómica (con `SetOptions.merge()` en Android y limpieza automática de la cuenta Auth si falla la reserva).
2. **Relación de Amistades e Invitaciones:** Identificador canónico ordenado lexicográficamente (`minUid_maxUid`), evitando duplicidad. Las invitaciones usan enlace reutilizable HTTPS por `@username` (`https://adrianrobaina102.github.io/Caprichometro-Android/invite/?u={username}`) y solicitud manual posterior.
3. **Bloqueo Bidireccional:** Bloquear crea `userBlocks/{blockerId}/blockedUsers/{blockedUserId}` y elimina la amistad en la misma transacción. Ambos clientes verifican bloqueos en ambos sentidos al buscar, listar amigos, votar o visitar perfiles.
4. **Perfil, Fotos WebP y Estadísticas:**
   - **Avatares (`photoUrl`):** compresión local a WebP de `300 px` y calidad `75` (`data:image/webp;base64,...`) sin coste de Storage; lectura retrocompatible de WebP/JPEG/JPG/PNG Base64 y URLs HTTPS de Firebase Storage/Google Cloud Storage; actualización parcial en `users/{uid}.photoUrl`.
   - **Recuerdos:** Cuadrícula de 3 columnas (hasta 50 dudas recientes) con miniatura WebP, reloj activo, ✅/❌ (si siguió o no al ganador), sello `Verified` cuando el autor decide un empate con votos, y etiqueta amarilla `Pendiente`.
   - **Estadísticas:** Gráfico de dona porcentual (*"Hice caso de mis amigos en X de Y dudas"*) y desglose por categoría: Android muestra *Compras*, *Planes*, *Ropa* y *Otros*; iOS añade *Tecnología*, *Comida* y *Viajes*, con la categoría *Otro*.
   - **Ajustes y borrado seguro:** Edición de bio/foto, acceso a notificaciones nativas del sistema, privacidad (bloqueados + borrado en cascada deteniéndose ante cualquier error previo a Auth), y limpieza completa de cachés al cerrar sesión (`invalidateSessionCaches()`).
5. **Modo Visitante, Feed General y Aislamiento de Estado:** Al visitar el perfil de un amigo (`isOwnProfile = false`), la app limpia el estado previo de otro UID y nunca consulta amistades ni bloqueos ajenos; en el feed público **General** o resultados de búsqueda no amigos, pulsar un autor abre la hoja segura `GeneralAuthorProfileSheet` (o diálogo de búsqueda) sin exponer perfiles ni recuerdos privados.

## Invitaciones por username y solicitud manual — 11 de noviembre de 2026

Flujo alineado con Android `3b9e723` y `InviteDeepLink`:

```text
Amigos → Leer username propio → Compartir enlace HTTPS
Receptor → Web → Abrir Caprichómetro → sesión/registro
                            ↓
                   Buscar al username
                            ↓
            Enviar solicitud manual (pending)
                            ↓
           La otra persona acepta o rechaza
```

`FriendInvitationViewModel` usa `GetUserProfileUseCase`, sin crear documentos. `FriendInvitationLink` construye HTTPS por username y recibe scheme/path/alias, además de las URLs web de Android. `FriendInvitationShare.text` entrega un único texto a la hoja nativa para mensajería.

**Actualización iOS del 6 de diciembre de 2026:** `SearchUserView` presenta `InviteFriendSheet` antes de abrir la hoja nativa. `FriendInvitationShare` conserva el UID, username y foto del perfil resuelto; la tarjeta muestra el avatar y el enlace, permite copiar el HTTPS o compartir el mensaje y abre el perfil propio al tocar el avatar.

El router conserva el nombre durante el login. `LoggedInView.onOpenURL` selecciona Inicio, abre `SearchUserView` y ejecuta `search()`. Las versiones del buscador descartan respuestas antiguas. `SendFriendRequestUseCase` y `RespondToFriendRequestUseCase` conservan envío/aceptación, bloqueos y estados existentes. No se añade un listener.

Se retiran la amistad automática, el uso único y sus modelos/casos/adaptador/pantalla. Los enlaces se reutilizan y no aceptan amistades al abrirse. La colección anterior queda cerrada sin borrar documentos. Las dos apps usan el mismo HTTPS de GitHub Pages publicado por Android: `https://adrianrobaina102.github.io/Caprichometro-Android/invite/?u={username}`. La página intenta abrir el scheme y tiene un botón de respaldo; requiere app instalada y no usa Universal Links o instalación diferida. Se elimina Hosting del proyecto iOS, manteniendo recepción de los enlaces Firebase anteriores. La página compartida se mantiene desde la publicación Pages del repo Android. Ver [contrato Firebase](../firebase-data-contract.md).

Verificación: 95 XCTest superados en macOS con los mismos fuentes puros; target real compilado con SDK 27.2; tres comprobaciones de reglas en emulador y validación de la página GitHub Pages publicada y su scheme. La tarjeta VIP y la extracción al pegar texto de Android no forman parte de esta tarea.

## Icono de la aplicación iOS (11 de noviembre de 2026)

El logo existente del login (`AuthView.swift`: `CaprichometroMark` y `AuthStyle`) se exporta con `ImageRenderer` a un PNG RGB de 1024 × 1024 sin canal alfa, fondo oscuro y el mismo medidor/corazón. Se conserva el dibujo y los colores originales; no se añade una imagen generada por IA ni se modifica la autenticación.

`Assets.xcassets/AppIcon.appiconset/Contents.json` asigna `AppIcon.png` a la imagen universal iOS. El ajuste `ASSETCATALOG_COMPILER_APPICON_NAME = AppIcon` ya existía, por lo que no se modifica el proyecto Xcode. El PNG es un asset estático: un cambio futuro del logo exige volver a exportarlo.

Verificado: dimensiones y ausencia de alfa, inspección de la imagen, `build` con SDK 27.2 y presencia de `CFBundleIconName = AppIcon` y los PNG de icono en el bundle compilado. Sin arrancar simulador ni instalar en dispositivo. En Android `develop` `3b9e723` el logo está en `ic_caprichometro_logo.xml`, pero el Manifest sigue apuntando al launcher predeterminado; no se modifica Android.

## Limpieza central de sesión iOS en `develop` — 30 de noviembre de 2026

`AuthViewModel.currentSessionUserID` hace observable el UID activo. Cuando `ContentView` detecta que la sesión ya terminó de resolverse y el UID cambia (incluido cerrar sesión), llama a `SessionDataCleanup.execute` antes de iniciar la observación del usuario siguiente.

El barrido borra la caché TTL de perfiles y la caché de lecturas de caprichos, cancela solicitudes de ubicación y limpia su valor en memoria, borra la caché de URL de imágenes, retira las escuchas/streams de avatares, detiene la escucha de amistades y descarta rutas pendientes de avisos e invitaciones. La pantalla `LoggedInView` usa el UID como identidad SwiftUI, así se recrean ViewModels y se cancelan las tareas del feed, General y notificaciones del usuario anterior. El historial local de avisos se conserva por cuenta, ya que sus claves incluyen el UID receptor.

En el `develop` actual, `FirestoreFriendshipRepository` no contiene `FriendshipBlockCache`; por tanto este cambio no crea ni limpia una caché de bloqueos. La caché añadida en `feature/friendships` sigue siendo una diferencia hasta integrar esa rama. No se cambian reglas ni datos de Firestore.
