# Contrato de datos de Firebase — Caprichómetro

Referencia para que Android e iOS utilicen los mismos nombres y tipos en Firestore.

## Colecciones y campos

```text
users/{uid}
  username: string
  createdAt: Timestamp
  bio: string (opcional; ausencia equivale a "")
  photoUrl: string (opcional; data URI WebP/JPEG/JPG/PNG o URL HTTPS de Firebase Storage / Google Cloud Storage; ausencia equivale a "")
  locationCell: string (opcional; celda aproximada v1_<latIdx>_<lonIdx> de 0,05° para respaldo de distancia en Amigos)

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
  type: string (etiqueta: Compra, Plan, Ropa, Tecnología, Comida, Viajes u Otro; Android e iOS ofrecen las siete)
  question: string
  answer1: string
  answer2: string
  price: number (opcional; euros; si falta, el capricho no muestra precio)
  timestamp: entero en milisegundos desde Unix epoch
  hasImage: boolean (opcional; true cuando el capricho tiene foto en media/image o en imageUrl legado)
  imageUrl: string (legado / opcional, URL HTTPS o data URI "data:image/webp;base64,...")
  visibleToUserIds: array de UID (opcional en documentos antiguos; escrituras nuevas con audiencia explícita incluyen al autor)
  nearbyCell: string (opcional; opta por mostrar en General / Para ti a usuarios autenticados permitidos por Firestore)
  locationCell: string (opcional en Android e iOS; celda v1_lat_lon de 0,05° guardada al crear un capricho si el usuario ya concedió permiso, para mostrar distancia en Amigos sin habilitar visibilidad pública)
  finalDecision: 1 | 2 (opcional; 1 para answer1, 2 para answer2; ausencia equivale a pendiente)
  finalDecisionAt: entero en milisegundos desde Unix epoch (opcional; momento en que el autor confirma su decisión)

caprices/{documentID}/votes/{voterId}
  option: 1 | 2 (entero: 1 para answer1, 2 para answer2)
  voterId: string (UID del votante)
  timestamp: entero en milisegundos desde Unix epoch

caprices/{documentID}/comments/{commentId}
  userId: string (UID de quien comenta)
  capriceOwnerUserId: string (UID del autor de caprices/{documentID}; opcional en comentarios antiguos)
  username: string (nombre de usuario al publicar)
  text: string (1 a 200 caracteres)
  createdAt: Timestamp (hora del servidor)

caprices/{documentID}/media/image
  imageUrl: string (URL HTTPS o data URI "data:image/webp;base64,...")
  userId: string (UID del autor del capricho)
  createdAt: entero en milisegundos desde Unix epoch

caprices/{documentID}/reports/{reporterId}
  capriceId: string
  capriceOwnerUserId: string
  reporterUserId: string
  reason: string ("spam" | "offensive" | "inappropriate" | "other")
  details: string (opcional; el cliente recorta a 200 caracteres)
  createdAt: Timestamp (hora del servidor)

users/{uid}/reportedCaprices/{capriceId}
  capriceId: string
  capriceOwnerUserId: string
  reason: string
  createdAt: Timestamp (hora del servidor)
```

**Denuncias de publicaciones (Android e iOS):** cada cliente escribe atómicamente el reporte y el registro privado del denunciante con las rutas anteriores. El ID del reporte es el UID denunciante (un documento por persona y publicación); `reportedCaprices` permite reconstruir qué debe ocultar cada usuario. Los clientes mezclan esa lista con caché local por UID y filtran publicaciones en Amigos y General. Una denuncia no borra el capricho ni bloquea automáticamente al autor; la interfaz ofrece el bloqueo como paso opcional mediante la colección `userBlocks`. La validación de 200 caracteres y el rechazo de auto-denuncias son del cliente. El despliegue de las reglas que autorizan estas rutas debe confirmarse por separado; esta actualización no despliega reglas.

**Comentarios:** iOS lee el último comentario de cada tarjeta del feed y escucha la lista del capricho en directo; también se accede desde la votación activa y el veredicto. Recorta espacios exteriores y limita el texto a 200 caracteres antes de escribir. `userId` procede de Firebase Auth; `username` se toma de `users/{uid}`; el nuevo campo `capriceOwnerUserId` se deriva del documento padre y permite escuchar comentarios recientes de las publicaciones propias con una consulta `collectionGroup`, sin una escucha por publicación. El campo puede faltar en comentarios antiguos. Android sigue mostrando comentarios locales de muestra y aún no escribe ni lee esta subcolección. Las reglas validan el dueño del capricho cuando se incluye el campo y permiten al autor leer comentarios de sus publicaciones; las consultas requieren el índice de grupo `comments` versionado. No se restringen los comentarios a los cinco minutos de votación. Al borrar un capricho propio, iOS borra su subcolección `comments` antes del documento padre. Los comentarios del usuario en caprichos ajenos no se eliminan todavía al cerrar su cuenta.

**Avisos de comentarios en iOS:** mientras la app está activa, una escucha collection-group consulta comentarios posteriores al inicio de la escucha y del autor autenticado. No notifica comentarios propios ni los ya existentes al comenzar; la notificación local incluye el `capriceID` y al tocarla abre ese capricho. No son push remotas y no se garantiza su entrega con la app en segundo plano o cerrada. Los comentarios antiguos sin `capriceOwnerUserId` no generan avisos.

Las nuevas fotos de Android e iOS se escriben en `caprices/{documentID}/media/image`; el documento padre incluye `hasImage: true` y el padre y el medio se guardan atómicamente con `WriteBatch`. Los clientes siguen leyendo el `imageUrl` del documento padre como formato heredado. No se añade una colección raíz ni se cambia el tipo de `imageUrl`.

Las reglas Firestore activas se han versionado en [`firebase/firestore.rules`](../firebase/firestore.rules) el 30 de noviembre de 2026. La ampliación para comentarios se desplegó al proyecto `caprichometro-7b290` con `firebase deploy --only firestore:rules --project caprichometro-7b290 --config firebase.json`. El resto de permisos desplegados se conservó; las reglas de comentarios requieren Auth, visibilidad heredada del capricho, UID y username coherentes, texto de 1 a 200 caracteres y `createdAt == request.time`. La colección raíz `caprices` sigue permitiendo lecturas amplias a usuarios autenticados: `visibleToUserIds` aún no constituye privacidad garantizada frente a clientes modificados.

Para caprichos, iOS genera WebP con un máximo inicial de 800 px y prueba calidades 75, 55, 40 y 25 hasta quedar en `550.000` bytes; si hace falta, reintenta a 400 px y calidad 40. Si aún supera el límite, muestra un error en vez de guardar. Al convertir a Data URI también exige un máximo de `900.000` caracteres. Son límites de cliente, no campos nuevos ni cambios de reglas. Las fotos de perfil mantienen su compresión independiente de 300 px/calidad 75.

**Edición y borrado de caprichos (Android e iOS):** editar conserva `timestamp`, `visibleToUserIds`, `nearbyCell`, `locationCell` y el documento de `media`; solo cambia `type`, `question`, `answer1`, `answer2`, `price` y `hasImage`. Los clientes permiten editar únicamente al autor, antes de los cinco minutos y si una lectura actual de `votes` no devuelve votos. El cero votos es una comprobación de cliente: no se afirma que las reglas lo hagan cumplir. Al borrar, se limpian `votes`, `media` y `comments` y después `caprices/{documentID}`. El autor no puede listar `reports`: cada denunciante solo puede leer su propio documento. Android intenta leer esa subcolección e ignora el permiso denegado; iOS la omite. Por ello, pueden quedar denuncias huérfanas y sus documentos espejo bajo `users/{reporterId}/reportedCaprices`; Firestore no elimina subcolecciones automáticamente. iOS conserva el padre si falla la limpieza de las colecciones que sí puede leer. No se añaden campos ni colecciones.

`Timestamp` es el tipo nativo de Firestore. El campo `caprices.timestamp` es numérico: Android usa `Long` e iOS usa `Int64`.

**Fecha de publicación:** las reglas versionadas exigen al crear `caprices/{id}` que `timestamp` sea un entero de milisegundos Unix a no más de 120 segundos de `request.time` del servidor, tanto hacia el pasado como hacia el futuro. La zona horaria no influye. Si el dispositivo tiene la fecha mal ajustada o una escritura pendiente llega demasiado tarde al servidor, se rechaza; al reintentar, Android e iOS generan una fecha nueva. El rechazo `PERMISSION_DENIED` puede deberse también a otros permisos, por lo que ambos clientes sugieren comprobar hora automática y permisos. Los documentos existentes no se corrigen ni se invalidan al leerlos. Las escrituras con Admin SDK eluden estas reglas y el generador de datos debe validar su propio reloj. **Reglas desplegadas en `caprichometro-7b290` el 8 de diciembre de 2026.** La regla pasó pruebas con el emulador para desfases de 10 segundos y un minuto y rechazó desfases de un día; todavía no se ha probado la publicación desde ambos móviles tras el despliegue.

Los clientes escriben `caprices.timestamp` como milisegundos Unix numéricos. Para leer documentos antiguos, el decoder iOS también acepta un `Timestamp` de Firestore o un string numérico; si una lectura permisiva no puede convertirlo, usa `0`, igual que el lector Android. Ambos clientes omiten una publicación si `question`, `answer1` o `answer2` faltan o están vacíos. `FirestoreCapriceDecoderTests` en iOS consume los fixtures canónicos de [`contracts/`](../contracts/README.md); esto no modifica el esquema de escritura.

## Usuarios

- iOS lee `users/{uid}.bio`; el modelo `UserProfile.bio` usa `""` si falta o no es una cadena, sin invalidar perfiles antiguos. No se rellenan bios de demostración ni se exige migración.
- La edición iOS actualiza solo `bio` con `updateData` en el perfil del UID de sesión y limita el valor a 160 caracteres. Rechaza el texto vacío o compuesto por espacios, por lo que actualmente no permite borrar una bio desde el editor. Conserva `username`, `createdAt` y `usernames`; no recrea un usuario eliminado. La bio se muestra en perfiles propios y de amigos tras la lectura al abrir/actualizar, sin una escucha nueva.
- Android `851d2dc` ya incluye `UserProfile.bio` y `UpdateBioUseCase`, con escritura parcial de `bio`. Ambos clientes permiten guardar `bio: ""` para vaciarla, actualizando solo ese campo. Android recorta espacios exteriores; iOS conserva el texto introducido. `FirestoreUserProfileRepository.saveProfile` en Android ya utiliza `SetOptions.merge()` en `users/{uid}` y `usernames/{username}` conservando campos opcionales (`bio`, `photoUrl`, `locationCell`). La prueba real de lectura entre plataformas sigue pendiente.
- Android e iOS usan el campo opcional `users/{uid}.photoUrl`. Ambos comprimen localmente fotos de cámara/galería a WebP de 300 px y calidad 75 como data URI `data:image/webp;base64,...`; no suben la imagen a Firebase Storage. Los lectores conservan compatibilidad con Data URI WebP/JPEG/JPG/PNG y admiten URLs HTTPS de Firebase Storage/Google Cloud Storage. iOS lee el campo en `FirestoreUserProfileRepository`, lo expone como `UserProfile.photoURL` y usa `UserAvatarView` con respaldo de inicial. `UpdateUserPhotoUseCase` escribe solo `photoUrl` mediante `updateData`, con comprobación del UID autenticado; guardar `""` quita la foto. Los perfiles antiguos siguen siendo válidos si falta el campo. En `feature/profile` ya se conecta en Perfil, feed, votación activa, detalle abierto desde aviso, Amigos/búsqueda/solicitudes, hoja de opciones de amistad y bloqueados; `ResultView` en `feature/voting` también muestra la foto del autor con `UserAvatarStore`; el selector de audiencia en `feature/caprices` también muestra los avatares con `UserAvatarStore`. iOS usa `UserAvatarStore`: mantiene una escucha Firestore por UID mientras haya avatares visibles, actualiza sus instancias al cambiar `photoUrl` y elimina la escucha al desaparecer el último suscriptor; no conserva caché al cerrar las vistas.
- Android e iOS sincronizan `users/{uid}.locationCell` (`v1_<latIdx>_<lonIdx>` de `0,05°`) solo cuando hay permiso aproximado; la escritura modifica únicamente ese campo. La celda no almacena coordenadas exactas ni hace públicas publicaciones. Para calcular distancia en Amigos, `Caprice.effectiveDistanceCell(authorLocationCell)` prioriza `caprices/{id}.locationCell`, después usa `nearbyCell` y finalmente el perfil del autor (`users/{uid}.locationCell`). Así también puede calcularse distancia de publicaciones históricas sin `locationCell` si el autor ha sincronizado su perfil. `locationCell` no es secreto por sí mismo: quién puede leer `users/{uid}` lo determinan las reglas actuales de Firestore; este cambio no modifica esas reglas.

- El UID procede de Firebase Authentication. El ID de `users/{uid}` identifica al perfil; no se guarda otro campo `uid` dentro de ese documento.
- El username se normaliza recortando espacios exteriores, quitando un `@` inicial y convirtiéndolo a minúsculas.
- La búsqueda obtiene el UID desde `usernames/{username}` y después lee `users/{uid}`.
- Una cuenta Auth puede existir sin perfil Firestore. El `displayName` de Auth no sustituye al campo `username`.
- Con reglas privadas que requieren `request.auth != null` para leer `usernames/{username}`, el registro crea primero la cuenta Auth y consulta/reserva el username ya autenticado. Android lo implementa en `014395b`; iOS sigue el mismo orden y elimina la cuenta recién creada si falla la consulta o el guardado del perfil (con `signOut()` de respaldo si falla la eliminación). La unicidad final se conserva en la transacción de `FirestoreUserProfileRepository.save`.

## Amistades y caprichos

- `friendshipID` se forma ordenando los dos UID y uniéndolos con `_`. El remitente es `requestedBy`, independientemente del orden de `memberIDs`.
- Una solicitud entrante tiene al usuario actual en `memberIDs`, estado `pending` y otro usuario en `requestedBy`. Los amigos tienen estado `accepted`; rechazar cambia el estado a `declined`. Responder actualiza también `updatedAt`.
- Tras un rechazo se puede reenviar: el mismo documento vuelve a `pending` con nuevas marcas de tiempo. Android e iOS admiten también el valor provisional `rejected` para permitir ese reenvío; no sobrescriben relaciones pendientes o aceptadas.
- Eliminar una amistad aceptada borra el documento completo, no los perfiles. Ambos participantes pueden eliminarla y después enviar una nueva solicitud.
- Android añade un campo `id` a las amistades. Es adicional: iOS utiliza el ID del documento y Android puede leerlo si falta ese campo.
- Ambos clientes observan las amistades cuyo `memberIDs` contiene el UID de la sesión y separan solicitudes pendientes de amigos aceptados. Los perfiles y bloqueos se consultan al procesar cada actualización; cambiar solo esos documentos no dispara por sí mismo una actualización de `friendships`.
- Los caprichos usan ID automático. La clave guardada del propietario es exactamente `userId`, aunque la propiedad Swift se llame `userID`.
- Android e iOS admiten el campo opcional `caprices.price` como número en euros: lo omiten si el usuario deja vacío el campo y lo interpretan como ausente en documentos antiguos (`Double?` en Android/iOS).
- La consulta individual iOS `getCaprices(userID:limit:)` usa `userId`, `timestamp DESC` y `limit` en Firestore, igual que Android. Ante `FAILED_PRECONDITION`, consulta sin orden hasta `max(limit, 100)`, ordena localmente y aplica el límite. La caché de 30 s conserva el límite consultado y si el resultado era completo; no reutiliza una página corta para una petición mayor.
- El feed iOS obtiene caprichos de amigos aceptados y no bloqueados en grupos de hasta 30 UID con `whereField("userId", in:)`, `order(by: "timestamp", descending: true)` y `.limit(200)` por consulta. Si falta el índice compuesto `(userId ASC, timestamp DESC)`, consulta autores individuales con límite. La presentación conserva hasta 100 por autor y 200 elementos globales; los grupos se consultan hasta ocho a la vez y emiten resultados parciales. Se mantiene la lectura `.cache` seguida de `.server` y la caché en memoria de 30 segundos. Son lecturas puntuales, no una escucha de caprichos; el feed no añade los propios.
- Los avisos iOS usan una escucha por amigo aceptado/no bloqueado (`FirestoreCapriceObservationRepository.observeFriendUpdates`, `userId == amigo`) ordenada por `timestamp DESC` y limitada a 10. El snapshot inicial se filtra por fecha: emite publicaciones con `timestamp > inicio` y decisiones con `finalDecisionAt > inicio`; las siguientes emisiones procesan altas y modificaciones. Una decisión modificada en una publicación más antigua que las diez recientes puede quedar fuera del listener. Una misma escucha cubre caprichos nuevos y decisiones finales mientras la app está abierta; no actualiza automáticamente el feed.
- Al iniciar o reanudar, iOS recupera avisos pendientes por separado del listener en vivo. `FriendCapriceNotificationsViewModel` solicita hasta 20 caprichos recientes por amigo para buscar el último capricho visible y la última decisión final no notificados. El `limit(10)` del listener en vivo y el `limit(20)` de recuperación son límites separados. El historial de avisos por cuenta/amigo está en `UserDefaults`, no en una colección nueva.
- Pulsar un aviso iOS lee `caprices/{capriceID}` del servidor, fuera del límite del feed. Admite el capricho propio o de un amigo aceptado/no bloqueado y mantiene el cierre original. `capriceID` y `recipientUserID` se incluyen en el contenido local del aviso; no son campos nuevos del documento. No se han cambiado las reglas de Firestore.
- El `id` del modelo iOS procede de `document.documentID`; no se añade un campo `id` al documento de capricho. `SaveCapriceUseCase` devuelve ese modelo completo tras guardar.
- El cierre se calcula como `timestamp + 300_000`. `expirationTimestamp` es una propiedad calculada de iOS, sin escritura adicional en Firestore. El contador, el aviso local y la transición a resultados usan esa fecha; ambos clientes guardan y leen votos, e iOS mantiene también la lectura puntual de Estadísticas. No se añade un campo persistido de estado cerrado.
- Android (20 de noviembre) e iOS (24 de noviembre de 2026) guardan las nuevas fotos en `caprices/{documentID}/media/image` (`imageUrl`, `userId`, `createdAt`) y marcan `hasImage: true` en el padre, en un `WriteBatch` atómico. La imagen se carga bajo demanda; iOS limita su caché de URL en memoria a 4 MiB y la limpia al cambiar de sesión. Los lectores mantienen compatibilidad con `caprices/{documentID}.imageUrl` legado. Sin foto, el padre no lleva `imageUrl`. Las reglas de `media` deben permitir la escritura atómica mediante `getAfter(...)`; el cliente iOS no añade cambios de reglas.
- **Audiencia de Amigos (visibleToUserIds?: string[]):** el modo predeterminado «Todos» guarda el campo vacío o ausente. La app lo interpreta dinámicamente: cualquier amistad actualmente aceptada puede ver la publicación, incluidas las amistades aceptadas después de publicarla. En modo personalizado, las apps guardan [userId, ...selectedFriendIds], sin duplicados ni UID vacíos; esa lista es una instantánea y no se amplía al aceptar amigos nuevos. Los documentos antiguos sin campo o con lista vacía mantienen la semántica dinámica; los antiguos con lista explícita conservan esa lista. En iOS, isVisibleInFriendsFeed(to:) aplica el filtro a Amigos, notificaciones, apertura de avisos y recuerdos de perfil visitante aunque exista nearbyCell; General sigue siendo público cuando tiene esa celda. isVisible(to:) conserva la regla que permite votar en General. Este filtrado ocurre en las apps y no es una regla de seguridad de Firestore. No se cambiaron reglas; para privacidad efectiva frente a lecturas directas hace falta restringirlas y adaptar las consultas de ambas apps.
- **Descubrimiento público opcional (`nearbyCell`) y distancia privada en Amigos (`locationCell`):** al activar «Mostrar también en General», el cliente guarda `nearbyCell` en celdas de 0,05°; iOS mantiene el mismo campo aunque antes la interfaz lo llamase «Para ti». Android e iOS pueden guardar `locationCell` en caprichos y en el perfil para calcular distancia aproximada en Amigos, sin hacer públicas las publicaciones. Ningún campo guarda coordenadas exactas. La visibilidad pública depende exclusivamente de `nearbyCell`; `isVisible(to:)` no usa `locationCell`, mientras `isVisibleInFriendsFeed(to:)` filtra la audiencia seleccionada. Una publicación con `nearbyCell` se puede descubrir desde cualquier distancia por usuarios que permitan las reglas; `visibleToUserIds` sigue controlando Amigos, no General. Android separa ambos feeds por 50 km y pagina resultados progresivamente. iOS etiqueta General los resultados a más de 50 km como «Caprichos lejos de ti»: consulta primero hasta 50 documentos de la caché local en las 25 celdas cercanas, después hasta 5 resultados próximos de servidor y la primera página global de 5; carga páginas globales de 20 al acercarse al final de lo descargado. Los candidatos ya descargados se ordenan por distancia ascendente, fecha descendente e ID. Se mantienen todos los kilómetros y no hay radio máximo; la primera carga limita lecturas, pero recorrer toda la colección puede terminar leyendo todos los documentos. iOS ya muestra distancias en Amigos, pero todavía no agrupa esa pestaña por el radio de 50 km ni ofrece allí la paginación de servidor equivalente. Las reglas no se modificaron y deben permitir las consultas y votos previstos.
- **Decisión final del autor (`finalDecision?: 1 | 2`, `finalDecisionAt?: number`):** Tras cerrarse el capricho (`timestamp + 300_000`), el autor puede confirmar qué opción eligió finalmente (`1` para `answer1`, `2` para `answer2`) mediante actualización parcial únicamente de esos dos campos (`finalDecision` y `finalDecisionAt`). Si faltan, el capricho cerrado se interpreta como **pendiente de decisión**. Los avisos a amigos reutilizan la observación/recuperación en cliente filtrando por `visibleToUserIds` (sin Cloud Functions ni FCM).

## Votaciones en Tiempo Real (feature/voting)

- Los resultados se derivan en el cliente de los mismos documentos de `votes`: ganador por mayoría, empate con votos o ausencia de votos. iOS `ResultView` reutiliza el flujo del poll incluso después del cierre para recibir confirmaciones atrasadas; espera el primer snapshot confirmado y conserva el último recuento ante errores. No se añade una colección de resultados ni campos de ganador/porcentajes/cierre. La ventana de voto y rectificación se comprueba también en las reglas desplegadas con `request.time` frente al `timestamp` del capricho.

- iOS tiene lectura puntual para Estadísticas mediante `VoteRepository.getVotes`, recuperación del voto propio con `getUserVote`, emisión inicial con `castVote` y rectificación con `updateVote` desde `ActivePollView`. Estadísticas consulta en servidor los caprichos cerrados del perfil y comparte el resultado por ID con los distintivos de Recuerdos; no hace otra lectura por tarjeta ni realiza escrituras. El mapa de veredictos solo vive en memoria, con refresco/reintento y sin listeners por recuerdo. El detalle ya escucha la misma subcolección con `observeVotes` para mostrar recuentos y porcentajes en vivo. El adaptador espera snapshots confirmados por servidor antes de publicar las cifras; Estadísticas conserva sus lecturas puntuales. No modifica el esquema. Omite opciones distintas de 1/2 y propaga errores de consulta; para compatibilidad con Android, un `voterId` ausente usa el ID del documento y un timestamp ausente usa 0.
- El indicador de perfil llamado «Hice caso» en Android e iOS calcula victorias de la primera opción entre todas las dudas cerradas cargadas (hasta 50). Empates y dudas sin votos no suman victorias; no se persiste una confirmación de que el usuario siguió la decisión.

- Los votos se guardan en la subcolección `caprices/{documentID}/votes/{voterId}`.
- El ID del documento de voto es obligatoriamente el `voterId` (UID de Firebase Auth). Así cada persona conserva un único documento de voto por capricho; puede actualizar su opción mientras la encuesta siga abierta.
- El campo `option` toma el valor numérico `1` para `answer1` y `2` para `answer2`.
- Android e iOS usan **transacciones en Firestore** para el voto inicial y la rectificación. Un reintento normal de `castVote` conserva el voto ya guardado; `allowChange = true` utiliza `VoteRepository.updateVote` y actualiza el mismo `votes/{voterId}` solo si ya existe. Ambas rutas comprueban sesión, existencia/autor del capricho, visibilidad, plazo de 5 minutos, amistad aceptada cuando la publicación no es pública y ausencia de bloqueos bidireccionales. Se mantienen ruta, campos y colecciones; cambia `option` y se renueva `timestamp` al rectificar. Las reglas versionadas permiten `create` y `update` al mismo UID y comprueban el cierre con `request.time`; las comprobaciones adicionales de amistad, bloqueos y audiencia siguen en los clientes.
- Pueden votar las cuentas con acceso al capricho conforme a su audiencia y sin bloqueo; para publicaciones solo de Amigos se requiere amistad aceptada. El voto inicial y cada rectificación se admiten mientras la encuesta esté activa (`timestamp_actual < timestamp + 300_000`).
- Si una escritura falla cuando ya venció ese plazo, iOS limpia la opción que habría reintentado y sale del modo de rectificación; muestra si quedó fuera de plazo el voto pendiente o su cambio. No persiste una cola y nunca reenvía el voto después del cierre. La escucha puede confirmar antes un voto que sí llegó al servidor, en cuyo caso no se muestra un error de cierre.
- El autor del capricho no puede emitir votos sobre su propia duda (`voterId != caprice.userId`).
- Android e iOS muestran porcentajes al autor, a quien ya votó y al cerrar; el contador total se ve también antes de votar. iOS calcula el resumen en memoria, sin campos de totales/porcentajes en Firestore. Cancela la observación al salir, ir a segundo plano o perder acceso; conserva el último recuento ante errores con reintento. La rectificación usa la misma escucha y actualiza los recuentos en tiempo real. Las reglas versionadas en este repositorio determinan si el `update` está autorizado.

## Bloqueos

- El primer UID identifica a quien bloquea y el segundo a la persona bloqueada. No se añade un estado nuevo a `friendships`.
- Android e iOS crean el bloqueo y eliminan el documento de amistad en la misma transacción. Repetir un bloqueo existente conserva su fecha original.
- Ambos clientes comprueban los dos sentidos para ocultar relaciones bloqueadas e impedir enviar o responder solicitudes. Al preparar las listas de amistades, propagan los errores reales al consultar bloqueos o perfiles.
- La ruta `userBlocks/{blockerId}/blockedUsers/{blockedUserId}` ya tiene permisos específicos: solo quien bloquea puede escribir; ambos implicados pueden leer. Los clientes comprueban el bloqueo bidireccional para la lógica social; las reglas aún no impiden todas las acciones entre usuarios bloqueados.
- Android e iOS listan los perfiles bloqueados y permiten desbloquear desde Perfil > Ajustes > Privacidad. Borran solo `userBlocks/{UID de sesión}/blockedUsers/{UID seleccionado}`; no borran el bloqueo inverso ni restablecen automáticamente la amistad. No se añaden campos o colecciones para el desbloqueo.

## Eliminación de cuenta

- Ambos clientes borran caprichos cuyo `userId` coincide con el UID, todos los votos contenidos en esos caprichos, bloqueos salientes `userBlocks/{uid}/blockedUsers`, amistades, perfil, reserva de username y finalmente la cuenta de Auth. Android lo incorpora en `851d2dc`; iOS lo añade en la ampliación local de `feature/profile` del 7 de noviembre de 2026. No se ha implementado aquí limpieza de votos del usuario en caprichos ajenos ni de bloqueos creados por otras cuentas. El esquema no cambia.
- iOS reautentica con contraseña o Google antes de limpiar Firestore y comprueba el UID entre etapas. Consulta los caprichos en páginas de hasta 450 y repite lotes de hasta 450 para votos, bloqueos salientes y amistades; borra cada capricho individualmente tras sus votos, sin agrupar padres con fotos Base64 grandes. Borra los votos antes de sus caprichos: Firestore no elimina subcolecciones automáticamente. Conserva cada padre hasta confirmar la limpieza de sus votos para que un reintento lo encuentre si falla esa limpieza. Busca las reservas por `uid` y comprueba su propietario en una transacción; un reintento no debe borrar un username que ya pertenezca a otra cuenta. La compilación y lógica local están verificadas; la limpieza real en Firebase queda pendiente de prueba manual.
- Firestore y Auth no comparten una transacción global. iOS informa de los fallos por etapa y permite reintentar. En Android, `DeleteAccountUseCase` comprueba primero la sesión reciente (`ensureRecentLoginForDeletion()`) y propaga cualquier `Result.failure` de la limpieza de caprichos+votos, bloqueos o amistades, deteniendo el borrado antes de eliminar perfil o Auth. No se añaden campos ni reglas nuevas.

## Diferencias actuales

- El estado de rechazo es `declined` en ambos clientes. Los documentos provisionales `rejected` se admiten para reenviar; no se han migrado esos documentos.
- Ambos clientes normalizan y validan usernames de 3 a 20 caracteres (`^[a-z0-9_]{3,20}$`).
- Ambos clientes omiten relaciones mal formadas y perfiles ausentes, y propagan errores de consulta, red y permisos al cargar amistades. La validación no es idéntica: iOS exige `Timestamp` para las fechas de perfiles y amistades; Android acepta algunas fechas numéricas, usa la fecha actual si falta o falla la del perfil y puede reutilizar `createdAt` si falta `updatedAt` en una amistad. Android omite usernames de perfil vacíos; iOS comprueba el tipo `String`. Estas diferencias no son una migración del contrato.
- Las escrituras actuales no incluyen los antiguos campos de nombre y precio de caprichos. El campo `imageUrl` admite una URL HTTPS o la imagen WebP codificada como `data:image/webp;base64,...`, según el adaptador de almacenamiento.

## Invitaciones por username — Android e iOS

- Flujo vigente: enlace HTTPS → abrir la app → buscar al username → enviar solicitud manual → aceptar. Abrir o compartir no escribe amistades.
- Android e iOS comparten la misma página GitHub Pages: `https://adrianrobaina102.github.io/Caprichometro-Android/invite/?u={username}`, con el enlace completo dentro de un único texto. La página intenta abrir `caprichometro://invite/{username}` y ofrece botón de respaldo. Se mantiene en la publicación Pages del repo Android; cualquier cambio de ruta/scheme se coordina entre equipos.
- iOS recibe el username desde el enlace HTTPS de GitHub Pages o `caprichometro://invite/{username}`; también reconoce enlaces compatibles anteriores. En `SearchUserView`, el campo de búsqueda admite un username, una URL pegada o texto de invitación pegado que contenga el enlace/`@username`. `InviteNavigationRouter` conserva el destino durante el login y después abre Amigos con la búsqueda preparada. Los enlaces nuevos no dependen de Firebase Hosting. No son Universal Links ni instalación diferida; se requiere la app instalada para abrirla directamente.
- La hoja iOS permite copiar el enlace HTTPS y compartir el mensaje completo mediante el menú del sistema. Esto cubre el flujo funcional de Android; el diseño visual VIP con avatar aún no está alineado.
- Compartir lee el username del perfil propio. Buscar usa `usernames/{username}` y `users/{uid}`. No se añade ninguna colección ni campo para las invitaciones.
- La solicitud sigue usando el contrato existente de `friendships`: el receptor del enlace es `requestedBy` al enviarla, con estado `pending`; la otra persona responde y actualiza a `accepted` o `declined`. Se mantienen bloqueos y controles de relaciones existentes.
- Los enlaces son reutilizables. No hay uso único, tokens ni aceptación automática.

### Retirada de las invitaciones automáticas anteriores

Se eliminan de iOS el modelo/repositorio/casos de canje y su pantalla. Los tokens pendientes locales se descartan; la web y el parser ya no los procesan. La colección antigua `friendInvitations` queda denegada para lectura/escritura en las reglas, evitando transacciones de canje de clientes anteriores. No se borran sus documentos ni amistades existentes. El campo legado `invitationID` que pudiera quedar en una amistad se ignora y no vuelve a escribirse. El acceso de las demás colecciones se conserva.
