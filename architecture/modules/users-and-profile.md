# Gestión de Usuarios, Amistades y Perfil — Caprichómetro

Este documento describe la autenticación, la reserva atómica del `@username`, el modelo relacional de amistades y la pantalla de perfil con sus dos pestañas (*Recuerdos* y *Estadísticas*), incluyendo qué hace cada clase del módulo.

---

## 1. Esquemas de Flujo (con explicación de cada clase)

### 1.1 Flujo de Autenticación y Reserva Única de `@username` (`auth/`)

```text
[ 🔐 AuthScreen.kt / AuthView.swift — Pantalla de login, registro, Google Sign-In y recuperar clave ]
       │
       ▼ (1. Usuario introduce email, contraseña, fecha de nacimiento y @username)
[ ⚙️ AuthViewModel.kt / .swift — Expone AuthState (isLoading, error, user) y coordina el formulario ]
       │
       ├──> [ 🛡️ UsernameRules.kt / .swift — Valida formato del @username (3-20 car., a-z, 0-9, _ o .) ]
       │
       ▼ (2. Si el formato es válido, invoca el caso de uso correspondiente)
[ 🧠 RegisterUseCase / SignInUseCase / SignInWithGoogleUseCase — Casos de uso de acceso y alta ]
       │
       ├──> [ 🔑 FirebaseAuthRepository — Crea o valida las credenciales en Firebase Authentication ]
       │
       ▼ (3. Guarda el perfil asegurando que nadie más tenga ese @username)
[ ☁️ FirestoreUserProfileRepository — Ejecuta db.runTransaction:
      1º Comprueba que usernames/{username} esté libre
      2º Reserva usernames/{username} ──> escribe users/{uid} ]
```

### 1.2 Flujo de Amistades y Bloqueos ("Tu gente" — `friends/`)

```text
[ 🤝 AddFriendScreen.kt / FriendsListView.swift — Pantalla "Tu gente": buscador, solicitudes y amigos ]
       │
       ▼ (Acciones del usuario sobre amigos o solicitudes)
[ ⚙️ FriendshipViewModel.kt / .swift — Mantiene FriendshipState (amigos, pendientes, búsqueda, bloqueados) ]
       │
       ├── 🔍 Buscar usuario ────> [ 🧠 SearchUserByUsernameUseCase — Busca en users por @username exacto ]
       ├── ➕ Enviar solicitud ──> [ 🧠 SendFriendRequestUseCase — Crea friendships/{minUid_maxUid} en PENDING ]
       ├── 📥 Ver pendientes ────> [ 🧠 GetIncomingFriendRequestsUseCase — Filtra solicitudes donde eres receptor ]
       ├── ✅ Aceptar / Rechazar -> [ 🧠 RespondToFriendRequestUseCase — Pasa a ACCEPTED o borra solicitud ]
       ├── 💔 Eliminar amigo ────> [ 🧠 RemoveFriendUseCase — Borra friendships/{minUid_maxUid} ]
       └── 🚫 Bloquear / Desbloq.> [ 🧠 BlockUserUseCase / UnblockUserUseCase — Gestiona userBlocks y borra amistad ]
                                          │
                                          ▼
                   [ ☁️ FirestoreFriendshipRepository — Adapta las lecturas/escrituras en Firestore ]
```

### 1.3 Flujo de Perfil, Recuerdos, Estadísticas y Ajustes (`profile/`)

```text
[ 👤 ProfileScreen.kt — Pantalla de perfil (propio o visitante) con pestañas Recuerdos y Estadísticas ]
       │
       ▼ (Al abrir la pestaña Perfil o tocar un amigo)
[ ⚙️ ProfileViewModel.kt — Carga perfil, contador de amigos y lista de caprichos; calcula estadísticas ]
       │
       ├──> [ 🧠 GetUserProfileUseCase.kt — Lee nombre, @username, bio y avatar en users/{uid} ]
       ├──> [ 🧠 GetAcceptedFriendsUseCase.kt — Cuenta cuántos amigos aceptados tiene el usuario ]
       ├──> [ 🧠 GetCapricesUseCase.kt — Descarga las dudas publicadas para la cuadrícula de Recuerdos ]
       │
       └──> ⚙️ ModalBottomSheet de Ajustes (en ProfileScreen.kt):
              ├── ✏️ Editar perfil ──────> [ 🧠 UpdateUserProfileUseCase.kt — Actualiza nombre, bio y @username ]
              ├── 🔓 Usuarios bloqueados -> [ 🧠 GetBlockedUsersUseCase.kt + UnblockUserUseCase.kt ]
              ├── 🚪 Cerrar sesión ──────> [ 🧠 SignOutUseCase.kt — Cierra sesión en Firebase Auth ]
              └── 🗑️ Eliminar cuenta ────> [ 🧠 DeleteAccountUseCase.kt — Borra datos y cuenta permanentemente ]
```

---

## 2. Guía Rápida de Clases (¿Qué hace cada archivo?)

### A. Submódulo de Autenticación (`auth/`)

| Clase (Android `.kt` / iOS `.swift`) | Capa | ¿Qué hace en una frase? |
| --- | --- | --- |
| `User.kt` / `SessionUser.swift` | Domain | Representa la sesión básica autenticada (`uid` y `email`). |
| `UserProfile.kt` / `.swift` | Domain | Entidad del perfil público del usuario (`uid`, `username`, `displayName`, `bio`, `photoUrl`). |
| `UsernameRules.kt` / `.swift` | Domain | Normaliza a minúsculas y valida que el `@username` tenga entre 3 y 20 caracteres válidos. |
| `AuthRepository.kt` / `.swift` | Domain | Puerto (interfaz) para iniciar sesión, registrarse, recuperar contraseña y cerrar sesión. |
| `UserProfileRepository.kt` / `.swift` | Domain | Puerto (interfaz) para leer, crear o actualizar el perfil y reclamar el `@username`. |
| `SignInUseCase` / `RegisterUseCase` | Application | Coordinan el inicio de sesión y el alta de cuenta nueva junto con la creación de su perfil. |
| `SignInWithGoogleUseCase` | Application | Autentica con credencial de Google y detecta si falta elegir `@username` por primera vez. |
| `ResetPasswordUseCase` | Application | Envía el correo de restablecimiento de contraseña a través de Firebase Auth. |
| `EnsureUserProfileUseCase` | Application | Comprueba al arrancar si el usuario autenticado ya tiene documento `users/{uid}` completo. |
| `FirebaseAuthRepository` | Infrastructure | Implementación real conectada a `FirebaseAuth` y Google Sign-In. |
| `FirestoreUserProfileRepository` | Infrastructure | Implementación que ejecuta la transacción atómica entre `usernames/{username}` y `users/{uid}`. |
| `AuthViewModel` | UI / Presentation | Gestiona el estado de la pantalla de acceso (`AuthState`) y los diálogos de Google/contraseña. |
| `AuthScreen.kt` / `AuthView.swift` | UI / Presentation | Interfaz visual de inicio de sesión, registro y diálogo de bienvenida para elegir `@username`. |

### B. Submódulo de Amistades y Bloqueos (`friends/`)

| Clase (Android `.kt` / iOS `.swift`) | Capa | ¿Qué hace en una frase? |
| --- | --- | --- |
| `Friendship.kt` / `.swift` | Domain | Entidad que representa la relación entre dos usuarios (`PENDING` o `ACCEPTED`) con ID `minUid_maxUid`. |
| `FriendshipRepository.kt` / `.swift` | Domain | Puerto para enviar/responder solicitudes, listar amigos y gestionar bloqueos en Firestore. |
| `SearchUserByUsernameUseCase` | Application | Busca un perfil por `@username` ocultando usuarios que te hayan bloqueado o hayas bloqueado. |
| `SendFriendRequestUseCase` | Application | Valida que no exista bloqueo ni amistad previa y crea la solicitud pendiente en `friendships`. |
| `GetIncomingFriendRequestsUseCase` | Application | Obtiene las solicitudes pendientes recibidas junto con el `UserProfile` de quien te la envió. |
| `GetAcceptedFriendsUseCase` | Application | Devuelve la lista de perfiles de tus amigos aceptados excluyendo cualquier usuario bloqueado. |
| `RespondToFriendRequestUseCase` | Application | Acepta (`ACCEPTED`) o rechaza (elimina el documento) una solicitud de amistad entrante. |
| `RemoveFriendUseCase` | Application | Elimina el documento `friendships/{minUid_maxUid}` para dejar de ser amigos. |
| `BlockUserUseCase` / `UnblockUserUseCase` | Application | Añade o quita un bloqueo en `userBlocks/{uid}/blockedUsers/{targetUid}` y rompe la amistad. |
| `GetBlockedUsersUseCase.kt` | Application | Devuelve los perfiles de los usuarios que tienes bloqueados para poder desbloquearlos en Ajustes. |
| `FirestoreFriendshipRepository` | Infrastructure | Adaptador que realiza las consultas y transacciones en las colecciones `friendships` y `userBlocks`. |
| `FriendshipViewModel` | UI / Presentation | Expone el estado de amigos, solicitudes entrantes, resultados de búsqueda y acciones de bloqueo. |
| `AddFriendScreen.kt` / `FriendsListView.swift` | UI / Presentation | Pantalla *"Tu gente"* con buscador de `@username`, bandeja de solicitudes, lista de amigos y Share Sheet. |

### C. Submódulo de Perfil y Estadísticas (`profile/`)

| Clase | Capa | ¿Qué hace en una frase? |
| --- | --- | --- |
| `GetUserProfileUseCase.kt` | Application | Obtiene los datos públicos de `users/{uid}` (propios o de un amigo al visitar su perfil). |
| `UpdateUserProfileUseCase.kt` | Application | Permite cambiar nombre visible, biografía o `@username` liberando el antiguo en Firestore. |
| `DeleteAccountUseCase.kt` | Application | Elimina los datos del usuario y borra definitivamente su cuenta de autenticación. |
| `ProfileViewModel.kt` | UI / Presentation | Combina perfil, nº de amigos y caprichos del usuario en `ProfileUiState` y calcula estadísticas. |
| `ProfileScreen.kt` | UI / Presentation | Dibuja cabecera de perfil, cuadrícula 3x3 de *Recuerdos*, gráfico `DecisionDonutChart` (*Estadísticas*) y *Ajustes*. |

---

## 3. Reglas de Negocio Clave

1. **Reserva de `@username` único:** Antes de escribir en `users/{uid}`, se ejecuta una transacción atómica de Firestore (`db.runTransaction`) verificando que `usernames/{username}` no esté ocupado por otro UID.
2. **Relación de Amistades:** Identificador canónico ordenado lexicográficamente (`minUid_maxUid`), evitando duplicidad de relaciones entre los mismos usuarios.
3. **Bloqueo Bidireccional:** Bloquear a un usuario crea el documento `userBlocks/{blockerId}/blockedUsers/{blockedUserId}` y elimina la amistad. Ambas aplicaciones verifican bloqueos en ambos sentidos.
4. **Pantalla de Perfil:**
   - **Recuerdos:** Cuadrícula de 3 columnas de las dudas publicadas con miniatura WebP y distintivo de veredicto.
   - **Estadísticas:** Gráfico de dona porcentual (*"Hice caso de mis amigos en X de Y dudas"*) y desglose circular en 4 categorías: *Compras*, *Planes*, *Ropa* y *Otros*.
   - **Ajustes:** Menú inferior desplegable con edición de perfil, lista de amigos, acceso directo a notificaciones del sistema, privacidad (desbloqueo de usuarios), idioma, cierre de sesión y borrado de cuenta.
