# Contrato de datos de Firebase — Caprichómetro

Referencia para que Android e iOS utilicen los mismos nombres y tipos en Firestore.

## Colecciones y campos

```text
users/{uid}
  username: string
  createdAt: Timestamp

usernames/{username}
  uid: string

friendships/{friendshipID}
  memberIDs: array de dos UID (string)
  requestedBy: string
  status: "pending" | "accepted" | "declined"
  createdAt: Timestamp
  updatedAt: Timestamp

caprices/{documentID}
  userId: string
  type: string
  question: string
  answer1: string
  answer2: string
  timestamp: entero en milisegundos desde Unix epoch
```

`Timestamp` es el tipo nativo de Firestore. El campo `caprices.timestamp` es numérico: Android usa `Long` e iOS usa `Int64`.

## Usuarios

- El UID procede de Firebase Authentication. El ID de `users/{uid}` identifica al perfil; no se guarda otro campo `uid` dentro de ese documento.
- El username se normaliza recortando espacios exteriores, quitando un `@` inicial y convirtiéndolo a minúsculas.
- La búsqueda obtiene el UID desde `usernames/{username}` y después lee `users/{uid}`.
- Una cuenta Auth puede existir sin perfil Firestore. El `displayName` de Auth no sustituye al campo `username`.

## Amistades y caprichos

- `friendshipID` se forma ordenando los dos UID y uniéndolos con `_`. El remitente es `requestedBy`, independientemente del orden de `memberIDs`.
- Una solicitud entrante tiene al usuario actual en `memberIDs`, estado `pending` y otro usuario en `requestedBy`. Los amigos tienen estado `accepted`; rechazar cambia el estado a `declined`. Responder actualiza también `updatedAt`.
- Android añade un campo `id` a las amistades. Es adicional: iOS utiliza el ID del documento y Android puede leerlo si falta ese campo.
- Los caprichos usan ID automático. La clave guardada del propietario es exactamente `userId`, aunque la propiedad Swift se llame `userID`.
- Android consulta caprichos por `userId`, ordenados por `timestamp` descendente y con un límite. Esa consulta aún no está implementada en la base iOS revisada.

## Diferencias actuales

- Android valida usernames de 3 a 15 caracteres; iOS, de 3 a 20. Ambos admiten letras, números y `_`. No hay un máximo unificado todavía.
- Si falta el perfil de un remitente, iOS puede fallar al cargar las solicitudes. Android intenta recuperar el username o muestra un perfil de reemplazo. El cambio solicitado para Android es omitir solo esa solicitud; todavía no aparece aplicado en el código revisado.
- Las escrituras actuales no incluyen los antiguos campos de nombre y precio de caprichos. Los campos para fotos, votos y expiración todavía no tienen un formato compartido definido.
