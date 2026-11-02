# Gestión de Usuarios, Amistades y Perfil — Caprichómetro

Este documento describe la autenticación, la reserva atómica del `@username`, el modelo relacional de amistades y la pantalla de perfil con sus dos pestañas (*Recuerdos* y *Estadísticas*).

---

## 1. Esquema del Flujo

```text
[ AuthScreen / Google Sign-In ]
       │
       ▼ (Validación email/pass/edad)
[ RegisterUseCase / SignInUseCase ]
       │
       ▼ (db.runTransaction)
[ Reserva atómica: usernames/{username} ──> users/{uid} ]
       │
       ▼ (Login exitoso)
[ MainActivity / CapriceApp ]
       │
       ├──> [ ProfileScreen ] (Perfil propio o perfil de amigo)
       │         ├── Métricas reales (dudas, resueltas, hice caso %)
       │         ├── Cuadrícula de Recuerdos (Memory grid 3 columnas)
       │         ├── Pestaña Estadísticas (DecisionDonutChart en Canvas + Categorías)
       │         └── ModalBottomSheet Ajustes (Privacidad, Desbloqueo, Cerrar sesión)
       │
       └──> [ AddFriendScreen (Tu gente) ]
                 ├── Buscador en tiempo real por @username
                 ├── Solicitudes entrantes (ID canónico: minUid_maxUid)
                 ├── Menú amigo (Ver perfil, Eliminar amistad, Bloquear)
                 └── Invitar amigo (Share Sheet con @username)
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
