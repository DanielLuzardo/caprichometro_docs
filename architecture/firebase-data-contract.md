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
- Tras un rechazo se puede reenviar: el mismo documento vuelve a `pending` con nuevas marcas de tiempo. iOS admite también el valor provisional `rejected` para permitir ese reenvío; no sobrescribe relaciones pendientes o aceptadas.
- Eliminar una amistad aceptada borra el documento completo, no los perfiles. Ambos participantes pueden eliminarla y después enviar una nueva solicitud.
- Android añade un campo `id` a las amistades. Es adicional: iOS utiliza el ID del documento y Android puede leerlo si falta ese campo.
- Los caprichos usan ID automático. La clave guardada del propietario es exactamente `userId`, aunque la propiedad Swift se llame `userID`.
- Android consulta caprichos por `userId`, ordenados por `timestamp` descendente y con un límite. Esa consulta aún no está implementada en la base iOS revisada.

## Bloqueos

- El primer UID identifica a quien bloquea y el segundo a la persona bloqueada. No se añade un estado nuevo a `friendships`.
- iOS crea el bloqueo y elimina el documento de amistad en la misma transacción. Repetir un bloqueo existente conserva su fecha original.
- Basta un bloqueo en cualquiera de los dos sentidos para que iOS oculte esa relación e impida enviar o responder solicitudes. Los errores al consultar bloqueos se propagan.
- La implementación Android se deja para después. Las comprobaciones actuales son del cliente iOS: todavía no se han publicado reglas específicas para proteger los bloqueos o hacer cumplir esta política a todos los clientes.
- El desbloqueo se implementará con los perfiles. Deberá retirar solo el bloqueo del usuario que lo creó; no restablecerá automáticamente la amistad.

## Diferencias actuales

- El estado de rechazo es `declined` en iOS y en el Android revisado. La compatibilidad iOS con documentos provisionales `rejected` se limita al reenvío; no se han migrado esos documentos.
- Android valida usernames de 3 a 15 caracteres; iOS, de 3 a 20. Ambos admiten letras, números y `_`. No hay un máximo unificado todavía.
- iOS omite solicitudes y amistades con datos mal formados o perfiles ausentes o mal formados; los errores de consulta, red y permisos siguen propagándose. Android intentaba recuperar el username o mostrar un perfil de reemplazo en la última revisión: queda pendiente comprobar allí la omisión de cada relación inválida. Este comportamiento no cambia los campos guardados.
- Las escrituras actuales no incluyen los antiguos campos de nombre y precio de caprichos. Los campos para fotos, votos y expiración todavía no tienen un formato compartido definido.
