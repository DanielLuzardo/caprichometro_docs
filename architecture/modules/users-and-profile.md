# Gestión de Usuarios, Amistades y Perfil — Caprichómetro

Este documento describe la autenticación, la reserva atómica del `@username`, el modelo relacional de amistades y la pantalla de perfil con sus dos pestañas (*Recuerdos* y *Estadísticas*).

---

## 1. Esquema del Flujo (con función de cada clase)

```text
[ 🔐 AuthScreen.kt — Pantalla de inicio de sesión, registro y Google Sign-In ]
       │
       ▼ (Envía credenciales y valida formato/edad)
[ ⚙️ AuthViewModel.kt — Gestiona el estado de autenticación (AuthState) ]
       │
       ▼
[ 🧠 RegisterUseCase.kt / SignInUseCase.kt — Casos de uso de acceso y alta ]
       │
       ▼ (db.runTransaction en FirestoreUserProfileRepository.kt)
[ ☁️ Firestore — Reserva atómica: usernames/{username} ──> users/{uid} ]
       │
       ▼ (Sesión iniciada)
[ 🧭 MainActivity.kt (CapriceApp) — Barra inferior: Inicio | Crear | Perfil ]
       │
       ├──> [ 🏠 HomeScreen.kt — Feed con las 20 dudas más recientes de tus amigos ]
       │
       ├──> [ 👤 ProfileScreen.kt + ProfileViewModel.kt — Perfil propio o de amigo ]
       │         ├── Métricas reales (dudas, resueltas, hice caso %)
       │         ├── Cuadrícula de Recuerdos (3 columnas con foto WebP y veredicto)
       │         ├── Pestaña Estadísticas (DecisionDonutChart + Categorías)
       │         └── ModalBottomSheet Ajustes (Privacidad, Desbloqueo, Cerrar sesión)
       │
       └──> [ 🤝 AddFriendScreen.kt + FriendshipViewModel.kt — Pantalla "Tu gente" ]
                 ├── SearchUserByUsernameUseCase.kt (Buscador por @username)
                 ├── GetIncomingFriendRequestsUseCase.kt (Solicitudes entrantes: minUid_maxUid)
                 ├── RemoveFriendUseCase.kt / BlockUserUseCase.kt (Menú de amigo)
                 └── Invitar amigo (Share Sheet nativo con @username)
```

---

## 2. Reglas de Negocio y Datos

1. **Reserva de `@username` único:** Antes de escribir en `users/{uid}`, se ejecuta una transacción atómica de Firestore (`db.runTransaction`) verificando que `usernames/{username}` no esté ocupado por otro UID.
2. **Relación de Amistades:** Identificador canónico ordenado lexicográficamente (`minUid_maxUid`), evitando duplicidad de relaciones entre los mismos usuarios.
3. **Bloqueo Bidireccional:** Bloquear a un usuario crea el documento `userBlocks/{blockerId}/blockedUsers/{blockedUserId}` y elimina la amistad. Ambas aplicaciones verifican bloqueos en ambos sentidos.
4. **Pantalla de Perfil:**
   - **Recuerdos:** Cuadrícula de 3 columnas de las dudas publicadas con distintivos de veredicto (tick verde / aspa roja) y pie *"Ver mis recuerdos"*.
   - **Estadísticas:** Gráfico de dona porcentual (*"Hice caso de mis amigos en X de Y dudas"*) y desglose circular en 4 categorías: *Compras*, *Planes*, *Ropa* y *Otros*.
   - **Ajustes:** Menú inferior desplegable con edición de perfil, lista de amigos, notificaciones (navegación a los ajustes del sistema de la app), privacidad (desbloqueo de usuarios), idioma y cierre de sesión.
