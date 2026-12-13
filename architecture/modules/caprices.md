# Caprichos, fotos y feeds

## 1. Crear y publicar

```text
[ 📝 CapriceScreen.kt / CreateCapriceView.swift — Formulario: pregunta, opciones A/B y foto opcional ]
       │
       ▼ (1. Valida los campos antes de publicar — Chain of Responsibility en ambas plataformas)
[ 🛡️ CapriceValidators.kt / .swift — Pregunta no vacía ──> Longitud ──> Opciones no vacías y diferentes ]
       │
       ▼ (2. Construye la entidad garantizando invariantes)
[ 🧱 Caprice.Builder (Caprice.kt / Caprice.swift) — Crea el objeto Caprice inmutable con timestamp ]
       │
       ▼ (3. Coordina compresión de imagen y guardado)
[ ⚙️ CreateCapriceViewModel.kt / CapriceViewModel.swift — Coordina el guardado ]
       │
       ├── Si hay foto ──> [ 🗜️ ImageCompressor.kt / CapriceImageProcessor.swift — WebP, hasta 800 px ]
       │                         │
       │                         ▼
       │                   [ 🧠 UploadCapriceImageUseCase ──> 💾 Base64ImageStorageRepository ]
       │                   (Genera la cadena WebP data URI para el documento media)
       │
       ▼ (4. Persiste el capricho)
[ 🧠 SaveCapriceUseCase — audiencia vacía = amistades actuales y futuras; lista explícita = selección fija ]
       │
       ▼
[ ☁️ FirestoreCapriceRepository — Escribe caprices/{id}; con foto añade media/image y hasImage en el mismo WriteBatch ]
       │ (firebase/firestore.rules — valida timestamp ±120 s frente a request.time al crear; no cambia el documento)
       │
       ▼ (5. Navega automáticamente a la pantalla de votación activa)
[ ⏱️ ActivePollScreen.kt / ActivePollView.swift — Muestra la cuenta atrás de 5 min ]
```

En Android el formulario está en `CapriceScreen` y en iOS en `CreateCapriceView`. Las siete categorías son Compra, Plan, Ropa, Tecnología, Comida, Viajes y Otro. El usuario puede cambiar las respuestas sugeridas.

- `CapriceValidators` encadena las validaciones. La pregunta admite hasta 200 caracteres y cada respuesta hasta 60. Las dos opciones deben tener contenido y ser distintas. El precio es opcional, entre 0 y 1 000 000 de euros.
- `Caprice.Builder` reúne los datos de la publicación. El tiempo de votación se calcula a partir de `timestamp`, expresado en milisegundos Unix. Las [reglas de creación](../../firebase/firestore.rules) admiten un desfase máximo de dos minutos respecto al servidor.
- La app comprime la foto en el dispositivo y la guarda en `media/image`. Al cargar la lista, `hasImage` indica si hace falta recuperar la imagen. Se conserva la lectura de `imageUrl` en publicaciones antiguas. Véase la [decisión sobre compresión y caché](../decisions/001-base64-webp-spark-y-cache-ram.md).

## 2. Audiencia y ubicación

| Elección | Qué muestra la app |
|---|---|
| Todos tus amigos | Si falta `visibleToUserIds` o está vacío, los amigos aceptados después también ven las publicaciones anteriores. |
| Selección personalizada | La lista explícita limita la publicación en Amigos a las personas elegidas que mantienen la amistad. |
| Mostrar también en General | `nearbyCell` permite descubrir la publicación fuera del círculo de amigos. La selección de Amigos no limita el alcance de General. |

`locationCell` permite estimar la distancia sin publicar en General. Para publicaciones antiguas se puede usar la celda del perfil. Las celdas representan zonas de 0,05° y no contienen coordenadas exactas. Véase la [decisión sobre ubicación](../decisions/002-celdas-aproximadas-privacidad-y-general.md).

Estos filtros se aplican en los clientes. Las reglas versionadas permiten a cualquier usuario autenticado leer el documento principal del capricho. El [contrato de Firebase](../firebase-data-contract.md) detalla el alcance de la privacidad.

## 3. Carga de Amigos y General

```text
[ 🏠 HomeScreen.kt / CapriceFeedView.swift — Pestaña Inicio; recalcula cada 60s "Ahora/Xm/Xh" ]
       │
       ▼ (1. Primera entrada, cambios de cuenta/amigos o refresco manual; al volver se reutiliza el feed)
[ ⚙️ HomeFeedViewModel.kt / CapriceFeedViewModel.swift — Inicia la carga ]
       │
       ▼ (2. Ejecuta el caso de uso del feed social)
[ 🧠 GetFriendsCapricesUseCase — Descarga y combina las dudas de tus amigos ]
       ├── Android: GetAcceptedFriendsUseCase resuelve los amigos aceptados y sin bloqueo
       ├── iOS: reutiliza los UserProfile que FriendRequestsViewModel ya cargó para la sesión
       ├── Consulta por autor o grupo de autores (hasta 30 por lote en iOS)
       ├── Une cada duda con el perfil de su autor en CapriceFeedItem (Caprice + UserProfile)
       └── Ordena por fecha descendente y entrega las candidatas del feed al ViewModel
       │
       ▼ (3. Devuelve la lista al ViewModel)
[ 📦 Estado del feed — Actualiza las tarjetas con los datos de caché y servidor ]
       │
       ▼ (4. La pantalla detecta el cambio y dibuja cada tarjeta)
[ 🃏 CapriceFeedCard — Muestra @username, estado Activa/Cerrada, foto WebP sin parpadeo y opciones A/B ]
       │
       ├── En Android: usa [ 🖼️ ImageModelHelper.kt — Caché BoundedImageByteCache (4 MiB) en RAM ]
       └── En iOS:     usa [ 🖼️ CapriceImageView.swift — Conserva loadedSource estable en memoria ]
       │
       ├── Al acercarse a las últimas cinco tarjetas ──> [ 📜 HomeFeedList.kt / CapriceFeedView.swift — Detecta el scroll y pide el siguiente bloque automáticamente, sin botón ]
       │
       ├── [ ⚙️ HomeFeedViewModel.kt / CapriceFeedViewModel.swift — Avanza 10 tarjetas y las revela de 5 en 5 ]
       │
       ▼ (5. Si el usuario toca la tarjeta de un amigo)
[ ⏱️ ActivePollScreen.kt / ActivePollView.swift — Abre la votación o el veredicto si ya cerró ]
```

| Pestaña | Lectura y orden |
|---|---|
| Amigos | `GetFriendsCapricesUseCase` reúne las publicaciones de amistades aceptadas y muestra primero las más recientes. La distancia es informativa. En iOS se agrupan hasta 30 autores por consulta. |
| General | `GetNearbyCapricesUseCase` combina resultados cercanos y globales, descarta duplicados y ordena por distancia, fecha e identificador. Se separan las publicaciones a más de 50 km sin imponer un radio máximo. |

La primera tanda visible contiene hasta diez publicaciones. Se muestran primero cinco y se completa la tanda en grupos de cinco. Al acercarse a las últimas cinco tarjetas, la lista avanza automáticamente de diez en diez. Amigos tiene un máximo de 200 elementos. General mantiene un cursor de Firestore. El tamaño de las consultas puede diferir del número de tarjetas que se muestran.

En Android, `HomeFeedList` observa el desplazamiento con `snapshotFlow`. En iOS, la aparición de las tarjetas avisa a `CapriceFeedViewModel` o `NearbyCapriceFeedViewModel`. Cada pestaña conserva su propio estado. El primer resultado puede venir de caché mientras se consulta el servidor. Si falla la red, la interfaz permite reintentar sin descartar los elementos disponibles.

## 4. Interacción y comentarios

El avatar propio permite volver a la última votación activa. En las tarjetas, el autor abre su perfil, la imagen abre el visor y la pregunta lleva a la [votación o al veredicto](voting.md). Los bloqueos se aplican en ambos sentidos y retiran las publicaciones afectadas del feed.

Los comentarios se escuchan en `caprices/{id}/comments` y se ordenan por fecha de servidor. Admiten de 1 a 200 caracteres. Al pulsar el avatar se abre el perfil del comentarista. Las nuevas escrituras incluyen `capriceOwnerUserId` para que el autor reciba [avisos de comentarios](notifications.md).

## 5. Editar, borrar y denunciar

- **Edición.** `UpdateCapriceUseCase` comprueba la autoría, que la votación siga abierta y que aún no haya votos. La comprobación de cero votos se realiza en el cliente. Se mantienen la audiencia, la ubicación y el vencimiento. El aviso de cierre se reprograma con la pregunta actualizada.
- **Borrado.** El autor puede eliminar publicaciones abiertas o cerradas. En iOS se eliminan votos, fotos y comentarios antes del documento principal. Si falla la limpieza, se conserva el documento para reintentar. Las denuncias y sus copias privadas pueden quedar sin publicación asociada porque Firestore no elimina automáticamente las subcolecciones.
- **Denuncia.** `ReportCapriceUseCase` impide denunciar una publicación propia. Se guarda la denuncia y una copia privada para ocultar el capricho al denunciante. El bloqueo del autor es una acción independiente. Los campos y motivos admitidos figuran en el [contrato](../firebase-data-contract.md).
