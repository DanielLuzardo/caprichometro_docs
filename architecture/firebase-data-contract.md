# Contrato de datos de Firebase — Caprichómetro

Este documento fija los nombres, tipos y significados compartidos de los datos que Android e iOS guardan en Cloud Firestore. Las reglas versionadas están en [`firebase/firestore.rules`](../firebase/firestore.rules).

## Colecciones y campos

```text
users/{uid}
  username: string
  createdAt: Timestamp
  bio: string (opcional)
  photoUrl: string (opcional; Data URI o URL HTTPS)
  locationCell: string (opcional; celda aproximada v1_<latIdx>_<lonIdx>)

usernames/{username}
  uid: string

friendships/{friendshipID}
  id: string (opcional, Android también guarda el identificador de la ruta)
  memberIDs: string[] (dos UID)
  requestedBy: string (UID que envió la solicitud)
  status: "pending" | "accepted" | "declined"
  createdAt: Timestamp
  updatedAt: Timestamp

userBlocks/{blockerID}/blockedUsers/{blockedUserID}
  createdAt: Timestamp

caprices/{capriceID}
  userId: string (UID del autor)
  type: string (Compra, Plan, Ropa, Tecnología, Comida, Viajes u Otro)
  question: string
  answer1: string
  answer2: string
  price: number (opcional, euros)
  timestamp: integer (milisegundos Unix)
  hasImage: boolean (opcional)
  imageUrl: string (legado; opcional, Data URI o URL HTTPS)
  visibleToUserIds: string[] (opcional; audiencia de Amigos)
  nearbyCell: string (opcional; publicación visible en General)
  locationCell: string (opcional; celda aproximada para distancia en Amigos)
  finalDecision: 1 | 2 (opcional; elección final del autor)
  finalDecisionAt: integer (opcional; milisegundos Unix)

caprices/{capriceID}/votes/{voterId}
  voterId: string (UID; también es el ID del documento)
  option: 1 | 2 (1 = answer1, 2 = answer2)
  timestamp: integer (milisegundos Unix)

caprices/{capriceID}/comments/{commentID}
  userId: string
  capriceOwnerUserId: string (opcional en documentos antiguos)
  username: string
  text: string (1–200 caracteres)
  createdAt: Timestamp

caprices/{capriceID}/media/image
  imageUrl: string (Data URI o URL HTTPS)
  userId: string
  createdAt: integer (milisegundos Unix)

caprices/{capriceID}/reports/{reporterId}
  capriceId: string
  capriceOwnerUserId: string
  reporterUserId: string
  reason: "spam" | "offensive" | "inappropriate" | "other"
  details: string (opcional; hasta 200 caracteres)
  createdAt: Timestamp

users/{uid}/reportedCaprices/{capriceID}
  capriceId: string
  capriceOwnerUserId: string
  reason: string
  createdAt: Timestamp
```

Firestore usa `Timestamp` para fechas de servidor y creación de perfil. `caprices.timestamp`, `votes.timestamp`, `media.createdAt` y `finalDecisionAt` son milisegundos Unix enteros.

## Reglas compartidas

- Firebase Auth UID identifica perfiles, votos y relaciones. Los nombres de usuario se reservan en `usernames/{username}`; Android e iOS los normalizan a minúsculas y aceptan de 3 a 20 caracteres (`a-z`, `0-9` y `_`).
- Una solicitud usa `pending`; aceptar cambia a `accepted` y rechazar a `declined`. El ID de amistad se construye con los dos UID ordenados.
- `visibleToUserIds` define la audiencia de Amigos: si falta o está vacía, se interpreta como todos los amigos aceptados; si contiene UID, es una audiencia seleccionada. `nearbyCell` habilita el descubrimiento en General. `locationCell` solo sirve para distancia aproximada en Amigos y no publica por sí misma el capricho. Ningún campo guarda coordenadas GPS exactas.
- Las nuevas fotos se guardan en `media/image`; `hasImage` indica su presencia. Los lectores conservan compatibilidad con el `imageUrl` antiguo del documento principal.
- Cada autor puede confirmar `finalDecision` y `finalDecisionAt` después del cierre. Los votos se guardan por UID en un único documento y se permiten durante los cinco minutos posteriores a `timestamp`; el autor no puede votar.
- Las denuncias se guardan tanto bajo `caprices/.../reports/{reporterId}` como en el registro privado del usuario denunciante `users/.../reportedCaprices/{capriceID}`. No eliminan el capricho ni bloquean automáticamente al autor.
- Los comentarios se guardan bajo el capricho visible para el usuario. Las reglas validan identidad, nombre de usuario, texto de hasta 200 caracteres y hora de servidor; `capriceOwnerUserId` permite consultas de comentarios de publicaciones propias.

## Alcance de privacidad en las reglas actuales

El cliente filtra Amigos, bloqueos y audiencia para presentar los feeds. Sin embargo, las reglas versionadas permiten leer documentos de `caprices` a cualquier usuario autenticado; por tanto, ese filtrado del cliente no garantiza privacidad frente a un cliente modificado. `visibleToUserIds` no debe describirse como una barrera de seguridad efectiva hasta que las reglas y consultas lo hagan cumplir.

Las reglas del repositorio son la referencia versionada; el contenido desplegado en Firebase debe verificarse por separado. Los límites de compresión, cachés, paginación y notificaciones pertenecen a los documentos de cada módulo, no a este contrato.
