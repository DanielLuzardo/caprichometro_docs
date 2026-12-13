# Usuarios, amistades y perfil

## 1. Acceso y registro

```text
[ 🔐 AuthScreen.kt / AuthView.swift — Login, registro, Google Sign-In y recuperar clave ]
       │
       ▼ (1. Usuario introduce email, contraseña y @username; fecha de nacimiento)
[ ⚙️ AuthViewModel.kt / .swift — Gestiona la sesión, el alta y los errores ]
       │
       ├──> [ 🛡️ UsernameRules.kt / .swift — Normaliza y valida formato: ^[a-z0-9_]{3,20}$ ]
       │
       ▼ (2. Crea o valida credenciales primero en Firebase Authentication para cumplir isSignedIn())
[ 🧠 Casos de uso de autenticación + 🔑 FirebaseAuthRepository ]
       │  (Android protege además los SDK con AppCheckInstaller: Debug / Play Integrity)
       │
       ▼ (3. Si falta el perfil, reserva el nombre y guarda los datos garantizando unicidad mediante transacción)
[ ☁️ FirestoreUserProfileRepository — Ejecuta db.runTransaction:
      1º Comprueba que usernames/{username} esté libre
      2º Reserva usernames/{username} ──> escribe users/{uid} ]
```

La sesión de Firebase Authentication identifica al usuario. El perfil se guarda por separado en `users/{uid}`. Si falta, la app pide completar el registro. La edad mínima es de 13 años. `UsernameRules` elimina el prefijo @, normaliza a minúsculas y acepta de 3 a 20 caracteres entre letras inglesas, dígitos y guion bajo. La reserva en `usernames` evita que dos personas reclamen el mismo nombre.

Android obtiene la credencial de Google con Credential Manager e iOS con Google Sign-In. Los adaptadores de autenticación gestionan el acceso y la recuperación de contraseña. El [contrato de Firebase](../firebase-data-contract.md) recoge los campos compartidos.

## 2. Búsqueda, solicitudes e invitaciones

```text
[ 🤝 AddFriendScreen.kt / SearchUserView.swift — Buscador, solicitudes, amigos aceptados y enlace de invitación ]
       │
       ▼ (Acciones del usuario sobre amigos, solicitudes o enlaces compartidos)
[ ⚙️ FriendshipViewModel.kt / FriendRequestsViewModel.swift — Amistades y solicitudes ]
       │
       ├── 🔍 Buscar usuario ────> [ 🧠 SearchUserByUsernameUseCase — Consulta por nombre ]
       ├── 🎟️ Invitar amigo ─────> [ 🔗 InviteDeepLink / FriendInvitationLink — Comparte el enlace HTTPS ]
       ├── ➕ Enviar solicitud ──> [ 🧠 SendFriendRequestUseCase — Crea/reabre friendships/{minUid_maxUid} en "pending" ]
       ├── 📥 Ver pendientes ────> [ 🧠 GetIncomingFriendRequestsUseCase / LoadIncomingFriendRequestsUseCase ]
       ├── ✅ Aceptar / Rechazar -> [ 🧠 RespondToFriendRequestUseCase — Pasa a "accepted" o "declined" ]
       ├── 💔 Eliminar amigo ────> [ 🧠 RemoveFriendUseCase — Borra friendships/{minUid_maxUid} ]
       └── 🚫 Bloquear / Desbloq.> [ 🧠 BlockUserUseCase / UnblockUserUseCase — Bloquear elimina la amistad ]
                                          │
                                          ▼
                   [ ☁️ FirestoreFriendshipRepository — Adaptador Firestore (cache-first + errores reales propagados) ]
```

El enlace se puede reutilizar. La página de invitación intenta abrir la app y lleva al usuario a la búsqueda tras iniciar sesión. El destinatario decide si envía la solicitud. Los dos UID ordenados identifican una única relación por pareja.

| Responsabilidad | Dónde se resuelve |
|---|---|
| Buscar por prefijo | En iOS, `SearchUserView` espera 300 ms a partir del tercer carácter y ofrece hasta diez sugerencias. Las [reglas de usernames](../../firebase/firestore.rules) permiten la lectura a usuarios autenticados. |
| Leer amistades y solicitudes | `FriendshipReadRepository` proporciona las relaciones. Android usa `GetIncomingFriendRequestsUseCase` e iOS usa `LoadIncomingFriendRequestsUseCase` para reunir solicitudes y perfiles. |
| Responder o eliminar | `FriendshipMutationRepository` permite enviar, aceptar, rechazar y eliminar relaciones. El remitente distingue una solicitud enviada de otra recibida. |
| Bloquear | `UserBlockRepository` gestiona los bloqueos. Bloquear elimina la amistad y oculta perfiles y publicaciones en ambos sentidos. Desbloquear desde Ajustes no restablece la amistad. |

## 3. Perfil y recuerdos

```text
[ 👤 ProfileScreen.kt (Android) / ProfileView.swift (iOS) — Cabecera propia/visitante con BackHandler y < ]
       │
       ▼ (Al abrir la pestaña Perfil, tocar un avatar o pulsar @amigo)
[ ⚙️ ProfileViewModel.kt / .swift — Carga perfil, amigos y recuerdos paginados de 18 en 18; calcula veredictos/estadísticas reales ]
       │
       ├──> [ 🧠 GetUserProfileUseCase / UserProfileRepository — Lee username, bio, photoUrl, locationCell ]
       ├──> [ 🧠 GetAcceptedFriendsUseCase — Cuenta amigos aceptados (oculto en modo visitante) ]
       ├──> [ 🧠 GetCapricesUseCase + VoteRepository — Dudas, votos reales y finalDecision ]
       │
       ├──> [ 🖼️ ProfileMemoriesTab.kt / ProfileMemoryCard.swift — Cuadrícula 3 columnas con miniaturas WebP y distintivos:
       │         reloj (Activa), ✅/❌ (ganador vs finalDecision), sello Verified en empate y "Pendiente" ]
       ├──> [ 📊 ProfileStatsTab.kt / ProfileStatisticsView.swift — DecisionDonutChart ("Hice caso en X de Y dudas") + 7 categorías ]
       └──> [ ⚙️ ProfileSettingsSheet.kt / ProfileSettingsView.swift — Ajustes (solo perfil propio):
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

El perfil propio permite editar la foto y la biografía, consultar recuerdos y estadísticas y abrir Ajustes. La biografía se guarda en `users/{uid}.bio` y se puede vaciar. La foto se guarda en `photoUrl` y los clientes admiten imágenes codificadas y enlaces HTTPS. El visitante solo ve el contenido permitido para su cuenta y no dispone de controles de edición.

Ambas plataformas muestran 18 recuerdos por página. En iOS, `ProfileViewModel` pide un documento adicional para saber si debe mostrar «Cargar más recuerdos». Si la consulta falla, conserva las tarjetas visibles. Al cambiar de perfil descarta las respuestas anteriores.

En el perfil propio, «Dudas» muestra el total del autor desde la primera carga. La consulta `count` de Firestore se realiza en paralelo con la primera página y no se repite al ampliar la lista. El perfil visitante filtra los recuerdos por audiencia y no utiliza ese total global.

## 4. Estadísticas

«Hice caso» compara la decisión del autor con la opción ganadora. El denominador incluye los recuerdos cerrados con decisión y resultado cargado. Si hay empate o nadie votó, la pregunta cuenta en el total pero no suma una coincidencia. El indicador refleja la decisión declarada, sin comprobar si se realizó la compra o el plan.

En iOS, `ProfileViewModel` reutiliza los recuentos y veredictos de `voteCountCache` y `verdictCache`. Consulta solo los resultados que faltan o cuya decisión cambió, con un máximo de cuatro lecturas simultáneas. Las tarjetas no abren escuchas adicionales. Cambiar de perfil o de sesión invalida estas cachés.

## 5. Sesión y eliminación de cuenta

En iOS, `SessionDataCleanup` cancela las escuchas y limpia datos de perfiles, caprichos, ubicación e imágenes al cambiar de usuario. `FriendshipBlockCache` reutiliza las consultas de bloqueos durante 15 segundos, invalida las entradas al bloquear o desbloquear y se vacía al cerrar sesión. El historial de avisos se conserva por cuenta.

`DeleteAccountUseCase` exige autenticación reciente antes de iniciar la limpieza. En iOS elimina los caprichos propios, los bloqueos, las amistades y el perfil antes de borrar la cuenta de Firebase Authentication. Comprueba el UID entre pasos. Firestore y Authentication no comparten una transacción, por lo que un fallo puede requerir reintentar la operación.
