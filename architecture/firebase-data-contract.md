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

userBlocks/{blockerID}/blockedUsers/{blockedUserID}
  createdAt: Timestamp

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
- Tras un rechazo se puede reenviar: el mismo documento vuelve a `pending` con nuevas marcas de tiempo. Android e iOS admiten también el valor provisional `rejected` para permitir ese reenvío; no sobrescriben relaciones pendientes o aceptadas.
- Eliminar una amistad aceptada borra el documento completo, no los perfiles. Ambos participantes pueden eliminarla y después enviar una nueva solicitud.
- Android añade un campo `id` a las amistades. Es adicional: iOS utiliza el ID del documento y Android puede leerlo si falta ese campo.
- Ambos clientes observan las amistades cuyo `memberIDs` contiene el UID de la sesión y separan solicitudes pendientes de amigos aceptados. iOS comparte una escucha para las dos listas durante la sesión. Los perfiles y bloqueos se consultan al procesar cada actualización; cambiar solo esos documentos no dispara por sí mismo una actualización de `friendships`.
- Los caprichos usan ID automático. La clave guardada del propietario es exactamente `userId`, aunque la propiedad Swift se llame `userID`.
- Android consulta caprichos por `userId`, ordenados por `timestamp` descendente y con un límite. Esa consulta aún no está implementada en la base iOS revisada.

## Bloqueos

- El primer UID identifica a quien bloquea y el segundo a la persona bloqueada. No se añade un estado nuevo a `friendships`.
- Android e iOS crean el bloqueo y eliminan el documento de amistad en la misma transacción. Repetir un bloqueo existente conserva su fecha original.
- Ambos clientes comprueban los dos sentidos para ocultar relaciones bloqueadas e impedir enviar o responder solicitudes. iOS propaga los errores al consultar bloqueos; las diferencias al cargar listas se indican abajo.
- Estas comprobaciones se realizan en los clientes Android e iOS. Todavía no se han publicado reglas específicas para proteger los bloqueos o hacer cumplir esta política a todos los clientes.
- El desbloqueo se implementará con los perfiles. Deberá retirar solo el bloqueo del usuario que lo creó; no restablecerá automáticamente la amistad.

## Diferencias actuales

- El estado de rechazo es `declined` en ambos clientes. Los documentos provisionales `rejected` se admiten para reenviar; no se han migrado esos documentos.
- Android valida usernames de 3 a 15 caracteres; iOS, de 3 a 20. Ambos admiten letras, números y `_`. No hay un máximo unificado todavía.
- iOS omite relaciones mal formadas y perfiles ausentes o mal formados; los errores de consulta, red y permisos se propagan. Android omite las relaciones cuyo perfil no puede resolver y puede recuperarlo desde el índice `usernames`. Sus listas usan `getOrNull()` para perfiles y `getOrDefault(false)` para bloqueos: un fallo puede omitir el perfil o tratarse como ausencia de bloqueo. El manejo de errores no es equivalente entre clientes.
- Las escrituras actuales no incluyen los antiguos campos de nombre y precio de caprichos. Los campos para fotos, votos y expiración todavía no tienen un formato compartido definido.
