# Creación, Fotos WebP y Feed de Caprichos — Caprichómetro

Este documento describe la validación desacoplada, la construcción inmutable, la compresión de fotos a WebP/Base64 y el feed social de amigos en Caprichómetro, junto con una guía rápida de qué hace cada clase del módulo.

---

## 1. Esquemas del Flujo (con explicación de cada clase)

### 1.1 Flujo de Creación y Publicación de un Capricho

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
[ ⚙️ CapriceViewModel.kt / CreateCapriceViewModel.swift — Activa isLoading y lanza el guardado ]
       │
       ├── Si hay foto ──> [ 🗜️ ImageCompressor.kt / CapriceImageProcessor.swift — WebP 800px al 75% ]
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
[ ⏱️ ActivePollScreen.kt / ActivePollView.swift — Muestra cuenta atrás de 5 min y programa aviso ]
```

### 1.2 Flujo del Feed de Inicio (Dudas de Amigos)

```text
[ 🏠 HomeScreen.kt / CapriceFeedView.swift — Pestaña Inicio; recalcula cada 60s "Ahora/Xm/Xh" ]
       │
       ▼ (1. Primera entrada, cambios de cuenta/amigos o refresco manual; al volver se reutiliza el feed)
[ ⚙️ CapriceViewModel.kt / CapriceFeedViewModel.swift — Pone isFeedLoading = true (ruedita de carga) ]
       │
       ▼ (2. Ejecuta el caso de uso del feed social)
[ 🧠 GetFriendsCapricesUseCase — Descarga y combina las dudas de tus amigos ]
       ├── Android: GetAcceptedFriendsUseCase resuelve los amigos aceptados y sin bloqueo
       ├── iOS: reutiliza los UserProfile que FriendRequestsViewModel ya cargó para la sesión
       ├── Consulta caprichos por userId y ordena/recorta localmente; iOS usa hasta ocho peticiones en vuelo con emisiones parciales
       ├── Une cada duda con el perfil de su autor en CapriceFeedItem (Caprice + UserProfile)
       └── 4º Ordena por fecha descendente y entrega las candidatas del feed al ViewModel
       │
       ▼ (3. Devuelve la lista al ViewModel)
[ 📦 CapriceState (en CapriceViewModel) — Apaga la ruedita (isFeedLoading = false) y guarda feedItems ]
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
[ ⏱️ ActivePollScreen.kt / ActivePollView.swift — Muestra "Duda de @amigo" y su cuenta atrás real ]
```

---

### 1.3 Avatar propio y última duda activa (Android e iOS)

    iOS: LoggedInView (.task por UID, primer plano y reintento) -> OwnActiveCapriceViewModel -> FirestoreOwnCapriceObservationRepository
    Android: MainActivity + CapriceViewModel.latestCaprices (fetchUserCaprices + createCaprice) -> HomeScreen.OwnHomeAvatarButton

En iOS, el adaptador emite snapshots completos y el caso de uso elige la última publicación propia abierta con `timestamp + 300.000 ms > ahora`. En Android, `HomeScreen` muestra `OwnHomeAvatarButton` en la cabecera con el avatar en vivo y un anillo en lima que descuenta segundo a segundo (`PollTiming.remainingMillis`) mientras exista un capricho propio activo sin lecturas extra de Firestore. En ambos, al pulsar el avatar propio se abre la publicación activa o, si no hay ninguna, el perfil propio.

### 1.4 Tarjeta social del feed y comentarios

    CapriceFeedView.feedCardContent / HomeFeedComponents.CapriceFeedCard
        ├── cardHeader → avatar/@username, distancia aproximada y estado de tiempo
        ├── pregunta → abre ActivePollView/ActivePollScreen o ResultView/ResultScreen
        ├── photoButton → FullScreenImageViewer
        ├── opciones/resultados → porcentajes, avatares y ganador en cerradas
        └── FeedCommentPreviewButton
              └── FeedCommentsPreviewSheet (iOS: comentarios reales; Android: muestras locales)

En iOS la cabecera omite categoría/compra y antigüedad; Android conserva la línea breve bajo `@username` junto a la distancia. La foto mide 250 dp/pt y el precio opcional se superpone abajo a la derecha (sin imagen, conserva etiqueta propia), sin badges A/B en las opciones.

En iOS, `FirestoreCapriceCommentRepository` escucha `caprices/{id}/comments` ordenados por `createdAt` y guarda `userId`, `username`, `text` y `createdAt` del servidor. `ObserveCapriceCommentsUseCase` conecta la lectura y `PostCapriceCommentUseCase` exige texto no vacío y máximo 200 caracteres, usando el perfil del UID autenticado. `CapriceCommentsViewModel` mantiene la lista, el envío y los errores; el feed escucha solo el último comentario por tarjeta, la hoja escucha todos y el detalle activo/cerrado puede abrirla. Los listeners se cancelan al destruir la tarea de SwiftUI. Al borrar el capricho, iOS elimina sus comentarios antes del padre. Android mantiene muestras locales sin Firestore y debe adoptar el contrato de datos y las reglas compartidas para llegar a paridad.

### 1.5 Presentación del veredicto en iOS

`ResultView` muestra la pregunta sobre la foto, que mide 320 pt. La decisión final del autor aparece superpuesta dentro de la foto, arriba a la izquierda; sin foto, aparece antes de la información del capricho. Tipo y ubicación aproximada comparten una fila y el precio opcional queda debajo. No se repiten titulares de ganador/empate/sin votos ni la frase «Ganó…».

Las dos opciones del resultado van en una fila equilibrada, con ancho máximo conjunto de 340 pt y altura determinada por el texto. El estado ganador y su porcentaje comparten la fila superior; debajo queda la respuesta. No hay círculos A/B. Se conservan porcentajes, selección ganadora, datos de votación y accesos a votantes. El botón fijo inferior «Volver con mis amigos» se elimina; permanece la navegación superior existente.

## 2. Guía Rápida de Clases del Módulo Caprichos (¿Qué hace cada archivo?)

| Clase (Android `.kt` / iOS `.swift`) | Capa | ¿Qué hace en una frase? |
| --- | --- | --- |
| `Caprice.kt` / `Caprice.swift` | Domain | Entidad inmutable de una duda (`id`, `userId`, `type`, `question`, `options`, `price?`, `timestamp`, `hasImage`, `imageUrl` legado) y `Builder`. |
| `CapriceFeedItem.kt` / `.swift` | Domain | Modelo que empareja un `Caprice` con el `UserProfile` de su autor para mostrar su `@username` en el feed. |
| `CapriceValidators.kt` / `.swift` | Domain | Cadena de validadores de pregunta/opciones; iOS conserva el mínimo de seis caracteres y sus reglas actuales. |
| `CapriceRepository.kt` / `.swift` | Domain | Puerto (interfaz) para guardar caprichos, consultar por UID y agrupar lecturas del feed de amigos. |
| `ImageStorageRepository.kt` / `.swift` | Domain | Puerto (interfaz) para transformar o almacenar los bytes de una imagen optimizada y devolver su URI/URL. |
| `SaveCapriceUseCase.kt` / `.swift` | Application | Recibe un `Caprice` validado y ordena su persistencia en el repositorio del dominio. |
| `GetCapricesUseCase.kt` / `.swift` | Application | Obtiene dudas de uno o varios usuarios y mantiene orden cronológico por autor. |
| `GetFriendsCapricesUseCase.kt` / `.swift` | Application | Cruza tus amigos aceptados con sus dudas en paralelo y devuelve las 20 más recientes del grupo. |
| `UploadCapriceImageUseCase.kt` / `.swift` | Application | Envía la imagen ya comprimida en WebP al adaptador de almacenamiento y devuelve el `imageUrl`. |
| `FirestoreCapriceRepository.kt` / `.swift` | Infrastructure | Lee y escribe `caprices`; iOS consulta hasta 30 autores con `userId IN`, `timestamp DESC` y `.limit(200)` por consulta, con fallback limitado por autor si falta el índice. La presentación aplica hasta 100 por autor y 200 globales. La consulta individual también limita en Firestore y usa un fallback de hasta `max(limit, 100)`. Las fotos nuevas van a `media/image` con `hasImage` y se conserva lectura heredada de `imageUrl`. |
| `FirestoreCapriceDecoder.kt` / `FirestoreCapriceDecoder.swift` | Infrastructure | Convierte documentos Firestore en `Caprice`; ambos omiten pregunta u opciones vacías. iOS admite timestamp nativo, número en milisegundos y string numérico legado; sus pruebas leen fixtures JSON de `shared-docs/contracts/`. |
| `Base64ImageStorageRepository.kt` / `.swift` | Infrastructure | Convierte los bytes WebP en un Data URI `data:image/webp;base64,...`; Firestore lo guarda en `media/image`, no en el padre para nuevas publicaciones. |
| `FirebaseStorageImageRepository.kt` | Infrastructure | Adaptador alternativo para subir imágenes a Firebase Cloud Storage cuando se dispone de plan Blaze. |
| `ImageCompressor.kt` / `CapriceImageProcessor.swift` | Infrastructure | Redimensiona y corrige orientación antes de WebP. iOS prueba 800 px con calidades 75/55/40/25 para quedar ≤ 550 KB; si hace falta, reintenta a 400 px/calidad 40 y rechaza si sigue excediendo. |
| `ImageModelHelper.kt` / `CapriceImageView.swift` | UI / Helper | Muestra fotos sin parpadeos; Android mantiene `BoundedImageByteCache` (4 MiB) y iOS carga `media/image` con `FirestoreCapriceMediaRepository` (`NSCache` de 4 MiB) y estado de `CapriceMediaStore`. |
| `CapriceCameraPicker.swift` | UI / Helper (iOS) | Envuelve `UIImagePickerController` en SwiftUI para capturar fotos directamente con la cámara nativa. |
| `CapriceViewModel.kt` / `CreateCapriceViewModel.swift` + `CapriceFeedViewModel.swift` | UI / Presentation | Gestiona el estado reactivo (`CapriceState`) del formulario y de la carga paginada/progresiva de feeds. |
| `HomeScreen.kt` / `CapriceFeedView.swift` | UI / Presentation | Inicio con pestañas Amigos/General; Amigos ordenado por fecha y General con secciones de 50 km; paginación progresiva y reloj de 60s. |
| — / `FeedCommentsPreviewSheet.swift` | UI / Presentation (iOS) | Muestra el último comentario real y la hoja con lectura/envío en directo mediante `CapriceCommentsViewModel`. |
| CapriceScreen.kt / CreateCapriceView.swift | UI / Presentation | «Todos» guarda audiencia vacía/dinámica y la selección personalizada guarda UID explícitos fijos; selector Compra/Plan, toggle General y foto WebP. |
| `ActivePollScreen.kt` / `ActivePollView.swift` | UI / Presentation | Pantalla de encuesta en vivo con cuenta atrás segundo a segundo de 5 minutos (propia, amigo o General) y `CapriceLocationPill`. |
| `ResultScreen.kt` / `ResultView.swift` | UI / Presentation | Pantalla de veredicto final tras cerrarse la votación (porcentajes, `CapriceLocationPill` y decisión final con rectificación). |

---

## 3. Patrones de Diseño Aplicados en el Módulo

1. **Chain of Responsibility (`Validator<T>`):** Cada validador comprueba una regla concreta (`NotBlankValidator` $\to$ `MinLengthValidator` $\to$ `DifferentOptionsValidator`) y delega al siguiente eslabón.
2. **Builder (`Caprice.Builder`):** Reúne los datos y valida los campos de creación antes de entregar un modelo inmutable. En iOS se conserva el inicializador ordinario para lectura de documentos y fixtures.
3. **UDF / Estado Reactivo (`StateFlow<CapriceState>` / `@Observable`):** El ViewModel expone interruptores claros (`isFeedLoading` para la carga del feed de amigos, `isLoading` para el botón de publicar) evitando mezclar estados entre pantallas.
4. **Caché de imágenes acotada en RAM:** Android usa `BoundedImageByteCache` (4 MiB) para los bytes de imagen. iOS carga la URL desde `media/image` bajo demanda y limita `NSCache` a 4 MiB; el barrido de sesión invalida las cachés existentes al cambiar de cuenta.

En iOS, `SessionDataCleanup` vacía también `CapriceReadCache`, `CachedUserProfileRepository`, ubicación y estado de media. `ContentView` cancela el estado/listeners de sesión y cambia la identidad de `LoggedInView` por UID, lo que descarta tareas y cursores de General de la cuenta anterior. No hay una caché de bloqueos en `develop`; no se añade una en este cambio.


## 4. Visor de fotos iOS — votación y resultados (9 de noviembre de 2026)

Implementado sobre iOS `feature/voting` `574f1ee`, contrastado con `FullScreenImageViewer.kt` de Android `057fad1`. Esta etapa incluye `ActivePollView` y `ResultView`; la extensión al feed se incorpora en el apartado 5.

```text
Foto del poll / ResultView.onOpenPhoto
    └── ActivePollView.showsPhoto > fullScreenCover
        └── FullScreenImageViewer (SwiftUI: fondo, cierre, ayuda)
            └── CapriceImageView (lector existente Base64/HTTPS)
                └── ZoomableImageView (UIViewRepresentable)
                    └── ImageZoomScrollView + UIImageView
                        ├── Pellizco y paneo de UIKit
                        ├── Escala 1…4,5 y doble toque 2,5/restablecer
                        └── Coordinator > escala SwiftUI, fuera del layout
```

Se reutiliza la decodificación y sus errores/cancelación; no hay otro lector Base64 ni consultas a Firestore. Los nuevos parámetros de `CapriceImageView` son opcionales para conservar creación, feed y miniaturas. La presentación pertenece al contenedor estable del capricho y el resultado usa un callback; abrir/cerrar la imagen no reinicia los cinco minutos.

El scroll ajusta la proporción a su área, centra mediante insets y recalcula el ajuste si cambia de tamaño. Una actualización con la misma `UIImage` no reinicia el zoom. El doble toque calcula el rectángulo en coordenadas de la imagen; un toque simple cierra cuando está sin ampliar. SwiftUI añade cierre circular, fondo oscuro y ayuda. El coordinador desactiva su publicación al desmontar para no actualizar una presentación cerrada.

Compilación con SDK 27.2 para iOS Simulator arm64 y revisión de fuentes/accesos/ciclo de vida. No se arrancó simulador/Canvas ni se ejecutaron gestos, suites XCTest o Firebase real. Los archivos entran en el target por la carpeta sincronizada, sin dependencias ni cambios del proyecto Xcode.


## 5. Abrir el visor desde el feed iOS (10 de noviembre de 2026)

Implementado sobre iOS `feature/voting` `abdc8d0`, contrastado con `HomeScreen.CapriceFeedCard` de Android `develop` `2b5dc13`, donde `onImageClick` abre `FullScreenImageViewer`.

`CapriceFeedView` separa los controles de cada tarjeta: nickname al perfil; foto al visor; tipo, pregunta, opciones y tiempo al capricho. Todos son botones hermanos con estilo plano. La foto sale del botón que antes contenía la pregunta y el resto del contenido, evitando que su pulsación navegue también al poll.

```text
Foto del feed > selectedPhoto = PhotoRoute(id, imageURL)
    └── fullScreenCover(item:) en la raíz del feed
        └── FullScreenImageViewer existente

@nickname > selectedFriendID > FriendProfileView
Tipo/pregunta/opciones/tiempo > selectedPoll > ActivePollView
```

La ruta conserva una copia del ID y la fuente de imagen pulsada. El presentador pertenece al feed, fuera de `ForEach` y del reloj de cada tarjeta; un refresco no cambia la foto ya abierta. Se conservan la carga puntual, los límites y la navegación existente. No cambia el visor, el lector Base64/HTTPS, los repositorios ni el contrato de Firebase.

Verificado: compilación con SDK 27.2 para iOS Simulator arm64, revisión de las rutas y de botones/presentador. Sin simulador/Canvas, interacciones, suites XCTest o Firebase real.


## 6. Optimización iOS de consultas y feed (10 de noviembre de 2026)

Referencia: Android `develop` `2b5dc13` (`FirestoreCapriceRepository`, `GetFriendsCapricesUseCase`, `FirestoreUserProfileRepository` y `HomeScreen`); iOS `feature/caprices` sobre `275a7fc`.

1. **Lectura puntual sin orden compuesto.** `FirestoreCapriceRepository.getCaprices` filtra solo por `userId`, mapea, ordena por `timestamp` descendente y después toma el límite (20 feed, 50 Recuerdos, 1 recuperación de aviso). Empates por ID para orden estable. Se conserva el origen de lectura y el formato compartido. No se cambian las consultas de escucha, las reglas o índices.
2. **Consultas concurrentes.** `GetFriendsCapricesUseCase` inicia hasta cuatro peticiones con `withThrowingTaskGroup`; cuando una termina programa otro amigo. Une y ordena el conjunto para devolver las 20 más recientes. `Sendable` identifica los tres modelos inmutables usados en el intercambio. La red asíncrona cede el actor principal; no equivale a ejecutar código de UI en hilos sin control. Cancelar la tarea cancela el grupo. Los errores continúan propagándose a la presentación.
3. **Caché de perfiles del feed.** `CachedUserProfileRepository` decora el puerto existente, conectado desde `CapriceComposition`. Guarda valores por UID durante 60 segundos y se limpia al cambiar de cuenta. No guarda ausencia ni error. El reloj es inyectable; las escrituras delegadas invalidan/actualizan y una revisión impide que lecturas previas repueblen una entrada invalidada. Los adaptadores de amistades/bloqueos siguen verificando acceso.
4. **Reutilización de Inicio.** `loadIfNeeded(friendIDs:)` no repite cargas correctas para la misma cuenta/amigos, incluso con resultado vacío. La tarea SwiftUI depende de esas identidades y fuerza nueva carga al cambiar. `load()` sigue siendo refresco manual/Reintentar; las versiones y cancelación impiden publicar respuestas antiguas. El diseño se conserva. La recuperación de avisos ya tenía un grupo de tareas y no se modifica.

**Diferencias deliberadas del mecanismo:** Android lanza una petición por amigo y mantiene su caché de perfiles sin expiración explícita; iOS limita a ocho y usa 60 segundos. Android silencia algunos errores devolviendo listas vacías; iOS conserva sus errores visibles. La paridad corresponde a la consulta simple, concurrencia, reutilización de perfiles y ausencia de recargas al volver a Inicio.

**Coste:** ambos enfoques leen todos los documentos del propietario antes de ordenar/limitar localmente. No afirmar que se descargan solo 20/50/1 documentos, ni que reduce lecturas o que será más rápido para cualquier historial. Un historial grande requerirá valorar índices y paginación en otra tarea.

**Verificación:** 19 tests XCTest permanentes en `GetFriendsCapricesUseCaseTests` (5), `CapriceFeedViewModelTests` (7) y `CachedUserProfileRepositoryTests` (7); dobles en `CapriceLoadingTestDoubles.swift`. Se verifica inicio de cuatro peticiones antes de esperar, quinto tras un hueco, orden/límite global, cancelación de hijas, propagación de errores, reutilización, vacío confirmado, refresco, cambio de amigos/cuenta, expiración y coherencia de caché. Target real compilado con `build-for-testing` para iOS Simulator arm64/SDK 27.2; **69 XCTest superados, 0 fallos**, sobre los mismos fuentes en macOS mediante runner temporal, más el ejemplo de Swift Testing. Sin simulador/Canvas ni Firebase real. La forma de la consulta SDK se revisó en código; no se midió latencia de red.


### Reutilización de amigos en el feed de iOS (17 de noviembre de 2026)

`FriendRequestsViewModel` carga amigos y solicitudes en paralelo y mantiene la lista de perfiles de la sesión. `CapriceFeedView` espera a `hasLoadedFriends` y entrega esa lista a `CapriceFeedViewModel.loadIfNeeded(friends:)`; las sobrecargas de `GetFriendsCapricesUseCase` reciben los perfiles directamente. De ese modo, la carga del feed no vuelve a consultar y resolver la lista de amistades ni sus perfiles. El caso de uso mantiene las consultas de caprichos cache-first y hasta ocho tareas concurrentes.

Al construir la lista de amigos, `Application/Friendship/LoadIncomingFriendRequestsUseCase.friends(from:for:)` resuelve hasta ocho perfiles concurrentemente y omite usuarios bloqueados. `FirestoreFriendshipRepository.isBlocked` inicia a la vez las lecturas de bloqueo en ambas direcciones. Esto reduce esperas secuenciales, pero siguen siendo dos lecturas de Firestore por comprobación; no reduce el coste facturable de esas lecturas. No cambia el esquema ni las reglas.


## 7. Chain of Responsibility y Builder en iOS (10 de noviembre de 2026)

Implementados en `feature/caprices` sobre `8cade8b`, con referencia Android `develop` `2b5dc13` (`Validator.kt`, `CapriceValidators.kt`, `Caprice.Builder` y su uso en `CapriceViewModel`). La paridad corresponde a los patrones; se conservan las reglas iOS ya acordadas y su reparto de capas.

### Cadena de responsabilidad

`Domain/Validation/Validator.swift` define el contrato genérico `Validator<Input>` y `BaseValidator<Input>`, que conserva el siguiente eslabón. `setNext` devuelve el nuevo eslabón para montar la cadena. Cada validador comprueba su regla; si pasa llama a `super.validate`, si falla lanza un error y no continúa.

`CapriceValidators.makeChain()` crea esta secuencia para `CapriceDraft`:

1. `NotBlankQuestionValidator`: pregunta no vacía.
2. `MinQuestionLengthValidator`: mínimo **seis** caracteres.
3. `NotBlankOptionsValidator`: primera y segunda respuesta no vacías, en ese orden.
4. `DifferentOptionsValidator`: respuestas distintas, sin distinguir mayúsculas ni espacios exteriores.

`CapriceDraft` recorta espacios exteriores de pregunta/opciones y conserva sus espacios internos. Su comparación de duplicadas se reutiliza para el aviso del formulario aunque la cadena se detenga antes. No hay límites nuevos para tipo, foto, ID o fecha. Los errores `CapriceValidationError` distinguen cada fallo sin importar SwiftUI/Firebase.

### Construcción y guardado

`Caprice.Builder`, anidado mediante una extensión en `Caprice.swift`, tiene setters que devuelven `self`. `build()` crea el borrador, aplica la cadena y devuelve el `Caprice` inmutable. El timestamp nace una sola vez en ese Builder y puede fijarse explícitamente; construir otra vez con el ID definitivo conserva fecha, foto y el valor anterior.

`CreateCapriceViewModel` mantiene sus propiedades públicas y `canSave` usa la cadena; sesión y progreso siguen en presentación. Captura el borrador antes de las esperas de la foto. `SaveCapriceUseCase` conserva su firma y monta un Builder con tipo, propietario, texto y foto; valida antes de llamar a `repository.save`. Luego asigna el ID recibido usando ese mismo Builder. El repositorio Firestore no participa en las validaciones y no cambia.

El inicializador original se conserva para mapeo de documentos y fixtures, por lo que el patrón protege la **ruta de creación**, no declara válidos todos los documentos antiguos. A diferencia del UUID inicial de Android, iOS mantiene el ID vacío hasta recibir el ID automático de Firestore. El Builder iOS reutiliza todas las reglas de la cadena; el Android revisado comprueba campos obligatorios en `build`. No cambia el contrato persistido ni el diseño del formulario.

### Verificación

15 tests permanentes nuevos: `CapriceValidatorsTests` (8), `CapriceBuilderTests` (4) y tres adicionales en `SaveCapriceUseCaseTests` (ahora 4). Comprueban corte/orden, seis caracteres, opciones vacías/iguales, normalización, metadata y conservación del plazo, independencia del valor construido antes de asignar ID, rechazo antes de escribir y propagación del error del repositorio.

`build-for-testing` compila app y target real con esquema `Caprichometro`, SDK 27.2, arm64 y destino genérico iOS Simulator. **84 XCTest superados, 0 fallos** ejecutando los mismos fuentes puros y tests en un runner SwiftPM temporal macOS; también pasa el ejemplo inicial de Swift Testing. La integración del ViewModel de creación se compila y revisa. Sin ejecución de interfaz, simulador/Canvas o Firebase real. Los nuevos archivos pertenecen al target por las carpetas sincronizadas; no hay dependencias ni ajustes de proyecto nuevos.

## 8. Diseño de creación iOS como Android (11 de noviembre de 2026)

Referencia: `CapriceScreen.kt` de Android `develop` `3b9e723`. `CreateCapriceView` sustituye el `Form` nativo por un `ScrollView` con campos delineados, selector Compra/Plan, foto opcional y tarjetas informativas. `safeAreaInset(edge: .bottom)` reserva espacio para el botón «Lanzar a mis amigos» sobre la barra de pestañas.

La foto ocupa 110 puntos sin selección o 180 con imagen recortada, controles Cambiar/Quitar y hoja inferior con cámara/galería. La fuente elegida se abre en `onDismiss` de la hoja para evitar presentar dos selectores simultáneamente. `CapriceImageView` añade `contentMode` opcional al inicializador de datos; `.fit` sigue siendo el valor predeterminado de los demás usos. Se mantiene su cargador estable.

El botón conserva `canSave` y `save()` de `CreateCapriceViewModel`, sus errores, preparación de imagen y destino `ActivePollView`. No cambia dominio, casos de uso, consultas, datos ni reglas de Firebase.

Verificación: compilación `build` del esquema `Caprichometro` con SDK 27.2 y destino genérico iOS Simulator, sin abrir simulador/Canvas ni ejecutar pruebas de interfaz. Revisión del diff y formato Markdown.

## 9. Diseño del feed iOS como Android (11 de noviembre de 2026)

Referencia: `HomeScreen.kt` de Android `develop` `3b9e723`. `CapriceFeedView` usa `ScrollView` y `LazyVStack` con tarjetas de radio 18, separación de 14 y margen horizontal de 16 puntos. La cabecera se fija con `safeAreaInset(edge: .top)`: Inicio, subtítulo, actualizar y el acceso iOS a Amigos con su contador compartido. Al refrescar conserva las tarjetas y muestra progreso; los estados sin contenido quedan centrados y mantienen sus acciones.

Cada tarjeta muestra inicial lima de 38 puntos, `@username`, tipo/antigüedad, estado activo/cerrado, pregunta, foto opcional de 200 puntos y opciones A/B. En Amigos, avatar/nickname abren el perfil del amigo; en General, abren el perfil del amigo o `GeneralAuthorProfileSheet` para un autor que aún no sea amigo. En iOS, desde esa hoja se envía la solicitud directamente con `SearchUserViewModel`. Foto/lupa abre el visor; tipo/fecha, estado, pregunta, opciones y fondo abren el poll. Los botones son independientes, sin un gesto padre que intercepte la foto o el perfil.

Se conservan `PollRoute`, `PhotoRoute` y su presentador único, la retirada del perfil si desaparece la amistad, `feedLoadID` y `loadIfNeeded`, refresco/reintento con `load()` y formatos iOS de antigüedad/cierre. El `TimelineView` de un minuto solo actualiza la cabecera de la tarjeta, sin meter la foto en ese reloj ni consultar Firestore. `LoggedInView` únicamente conecta el botón de Amigos a la búsqueda existente. No cambia el ViewModel, la caché, las notificaciones, el límite de 20 ni el contrato de datos.

La barra inferior compartida de `LoggedInView` sigue la captura aportada por Daniel: fondo negro plano, separador y solo los iconos Inicio/Crear/Perfil, grises salvo el seleccionado en lima. La barra nativa se oculta en cada pestaña y los botones propios se colocan en `safeAreaInset(edge: .bottom)`. Se conserva el `TabView` y el mismo `selectedTab`, las pilas de navegación, ViewModels y la vuelta de Crear a Inicio; las etiquetas siguen disponibles para VoiceOver.

Verificación: `build` del esquema `Caprichometro` con SDK 27.2 y destino genérico iOS Simulator completado. Revisión de navegación, fuentes conservadas y diff. No se ejecutó la interfaz, el simulador/Canvas ni Firebase real.


## 10. Audiencia selectiva por capricho (12 de noviembre de 2026)

Android e iOS permiten elegir quién ve cada capricho en Amigos. El selector está en CapriceScreen / CreateCapriceView; por defecto usa el modo «Todos». Si falla la carga de amigos, el formulario no permite publicar con una audiencia incompleta. En modo «Todos», la vista pasa null al ViewModel y el modelo queda con audiencia vacía: Android omite el campo e iOS puede escribirlo como lista vacía. Ambas apps ya interpretan campo ausente/vacío como visibilidad para amistades aceptadas actualmente; por eso una amistad aceptada después también ve la publicación. En modo personalizado se pasan UID explícitos, se añade el autor sin duplicados y se guarda una instantánea; una amistad nueva no se incorpora automáticamente. Los formularios muestran esta diferencia.

`CreateCapriceView` pasa los UID seleccionados a `CapriceViewModel.save(visibleToUserIDs:)`. `SaveCapriceUseCase` construye la lista sin duplicados, añade siempre el UID del autor y la entrega al Builder. `FirestoreCapriceRepository` guarda `visibleToUserIds`; los lectores de caprichos, detalles y avisos convierten el campo a la propiedad `Caprice.visibleToUserIDs`. Una lista ausente o vacía conserva el comportamiento de documentos antiguos.

El cliente filtra caprichos ajenos en el feed, los recuerdos de perfil visitante, la apertura desde notificación y el poll; la transacción de voto vuelve a comprobar el campo antes de escribir. En iOS isVisibleInFriendsFeed(to:) aplica la audiencia a Amigos, avisos y perfil visitante aunque el autor también publique en General. General conserva la visibilidad pública basada en nearbyCell; Android aplica su propio predicado. Las consultas siguen siendo por userId, por lo que el filtro se aplica tras descargar documentos. Los caprichos antiguos con una lista no vacía no se migran: pueden ser audiencias personalizadas y no existe un dato que permita distinguirlas de una antigua lista de todos los amigos.

**Límite de seguridad:** esta comprobación es lógica de las apps. No se cambiaron las reglas de Firestore y no impide que un cliente autenticado consulte datos directamente si las reglas lo permiten. Para que la audiencia sea confidencial se deben endurecer las reglas y adaptar consultas de ambas plataformas; el detalle está en el [contrato de Firebase](../firebase-data-contract.md#amistades-y-caprichos) y el [roadmap](../../roadmaps/ROADMAP.md). No afirmar que `visibleToUserIds` por sí solo protege los documentos.

## 11. Feed público opcional «Para ti» por cercanía (15 de noviembre de 2026)

La pestaña Inicio alterna entre **Amigos** y **Para ti**. Amigos conserva su feed de publicaciones recientes de amistades. Para ti descubre publicaciones que el autor marcó expresamente como públicas al crear el capricho.

### Publicar y consultar

- Al activar «Mostrar también en Para ti», `CreateCapriceView` solicita la ubicación necesaria y `SaveCapriceUseCase` guarda una celda aproximada `nearbyCell` junto al capricho. `NearbyCellGrid` usa celdas de 0,05 grados (`v1_<índiceLatitud>_<índiceLongitud>`); no se guarda la coordenada precisa.
- Al abrir Para ti, `CoreLocationLocationRepository` obtiene la ubicación aproximada actual con permiso «Al usar la app». `FirestoreNearbyCapriceRepository` prioriza cinco documentos de la cuadrícula 5×5 alrededor de la ubicación y luego consulta todos los documentos con `nearbyCell` en páginas globales de 5 y 20. No hay radio máximo ni corte a 10 km.
- `GetNearbyCapricesUseCase` descarta publicaciones propias, calcula la distancia al centro de cada celda y ordena de menor a mayor distancia; los empates se ordenan por fecha más reciente y después por ID. La distancia que se muestra es aproximada.
- El feed resuelve los perfiles de autor, pero no habilita el perfil de personas desconocidas desde Para ti. El detalle permite votar a usuarios autenticados no amigos en publicaciones públicas, conservando las restricciones de autor, plazo y bloqueos.
- `NearbyCapriceFeedViewModel` mantiene los resultados durante 60 segundos y los recarga al actualizar manualmente. Cada carga recorre todas las páginas públicas; las lecturas y el tiempo de carga aumentan según crezca la colección.

iOS solicita la ubicación solo al activar la opción o cargar Para ti. `CoreLocationLocationRepository` usa permiso durante el uso, solicita precisión de unos 3 km y rechaza lecturas antiguas o con precisión peor que 20 km antes de convertirlas en celda. En la tarjeta se muestra la distancia aproximada; `CoreLocationPlaceNameRepository` obtiene para el detalle la localidad o zona administrativa del centro de la celda. Si no hay nombre disponible, el detalle puede continuar sin él.

El plan Kotlin paso a paso y los criterios de alcance/paridad están en la [Tarea 13 del roadmap](../../roadmaps/ROADMAP.md). Debe reutilizar el mismo formato de celda, orden y significado público para que los documentos sean compatibles entre plataformas.

### Visibilidad y Firebase

Una publicación con `nearbyCell` puede descubrirse desde cualquier distancia por usuarios autenticados permitidos por las reglas; no se limita a amistades ni a `visibleToUserIds`. La celda solo aproxima el lugar y no demuestra la presencia física del autor. La consulta iOS de celdas cercanas adelanta resultados, pero el recorrido global sigue siendo necesario para incluir todos los kilómetros y ordenar el conjunto; no reduce las lecturas totales. Si falla esa consulta, el repositorio continúa con el recorrido global. Las reglas de Firestore deben permitir listar estos documentos y leer/escribir los votos permitidos. Esta funcionalidad no desplegó ni modificó reglas. Consulta el [contrato de Firebase](../firebase-data-contract.md#amistades-y-caprichos) antes de cambiar campos o consultas.

**Implementación Android (`feature/caprices`, 15 de noviembre de 2026 — carga progresiva cache-first, distancia en ambos feeds y secciones `< 50 km` / `> 50 km`):**
- **Dominio puro (`domain/`):** `Caprice.nearbyCell: String?` (+ `Builder.setNearbyCell`), `Caprice.locationCell: String?` (+ `Builder.setLocationCell`, `distanceCell()` y `effectiveDistanceCell(authorLocationCell)`; privado respecto a General pues `isVisibleTo` lo ignora), `UserProfile.locationCell: String?`, `CapriceFeedItem` (`canOpenAuthorProfile`, `approximateDistanceMeters`), `ProgressiveFeedBatch` (`totalAvailableCount`, `hasViewerLocation`), `CapriceFeedSections` (`splitByDistanceRadius`, `sortFriendsFeedItems`, `sortNearbyFeedItems`, `sortedByFriendsFeedOrder`, `sortedByNearbyFeedOrder`, `LOCAL_RADIUS_METERS = 50_000.0`), `ApproximateLocation`, `DeviceLocationException`, `NearbyCellGrid` (`v1_<latIdx>_<lonIdx>` de `0,05°`, centro de celda, distancia Haversine y etiquetas «En tu zona» / «Aprox. X km») y puertos `CapriceRepository.getCachedCaprices`, `UserProfileRepository` (`getCachedUserById`, `updateLocationCell`), `FriendshipRepository` (`getCachedFriendships`, `getCachedBlockedUserIds`, `isCachedBlocked`), `CapriceObservationRepository.observeFriendUpdates`, `DeviceLocationRepository`, `ApproximatePlaceNameRepository` y `NearbyCapriceRepository.streamDiscoverableCaprices`.
- **Casos de uso (`application/`):** `GetFriendsCapricesUseCase.observeProgressiveFeed` + `observeNextPage` + `refreshCachedDistances` (paso inmediato por caché local entregando primero hasta `5` ítems y completando la primera página de `20` de `5` en `5`; ordena primero candidatos ligeros sobre perfiles cacheados en `Source.CACHE`, resuelve `getUserById(uid)` frescos desde servidor para la página visible y difiere páginas posteriores a `observeNextPage`; calcula `approximateDistanceMeters` cuando existe permiso usando `effectiveDistanceCell(author?.locationCell)` —de modo que caprichos históricos/iOS heredan la celda aproximada de perfil si el amigo abrió la app con permiso— y recalcula distancias/orden en memoria con **0 lecturas extras** de Firestore al otorgarse permiso posteriormente; en refresco manual espera a completar para no encoger el feed) y `GetNearbyCapricesUseCase.observeProgressiveFeed` + `observeNextPage` (transmite caché —`5` primeros + resto hasta `20`— y páginas `Source.SERVER` excluyendo propios/inválidos/bloqueos salientes, hidratando autores de `20` en `20` bajo demanda con `canOpenAuthorProfile = false`), junto con `GetApproximatePlaceNameUseCase`, `ObserveFriendCapricesUseCase.observeAllUpdates` y `CastVoteUseCase` (admite voto de no amigos únicamente si `!caprice.nearbyCell.isNullOrBlank()`, manteniendo voto único, veto de autor, ventana de 5 minutos y bloqueos bidireccionales).
- **Adaptadores e interfaz (`infrastructure/`):** `AndroidManifest.xml` declara solo `ACCESS_COARSE_LOCATION`; `AndroidLocationRepository` (caché en memoria `memoryCachedLocation` de 10 min compartida entre pestañas y creación, sonda paralela entre proveedores habilitados, coalescencia `Mutex` y timeout de 2 500 ms), `AndroidApproximatePlaceNameRepository` (`Geocoder` en español con caché por celda), `FirestoreNearbyCapriceRepository` (`whereNotEqualTo("nearbyCell", "")`, `orderBy("nearbyCell")`, caché `Source.CACHE` + páginas `Source.SERVER` de `5` y luego `20` con `startAfter`), `FirestoreCapriceRepository` (guarda `locationCell` y expone `getCachedCaprices`), `FirestoreUserProfileRepository` (`updateLocationCell` parcial con `.update(...)` omitiendo escrituras duplicadas) y `FirestoreFriendshipRepository` con lecturas `Source.CACHE`, compuerta escalonada y sincronización inicial de permiso en `MainActivity`, `CapriceViewModel` con `PagedFeedController` (muestra primeros `5` al instante y revela el resto de cada página de `20` de `5` en `5` cada `60 ms`, ocultando el pie hasta completar cada tramo; sincroniza `users/{uid}.locationCell` una sola vez cuando hay permiso y recalcula en memoria ante concesión de permiso en mitad de la carga sin bucle recursivo si el proveedor devuelve timeout), indicador sutil `LinearProgressIndicator` en segundo plano (`isFriendsBackgroundSyncing` / `isNearbyBackgroundSyncing`), pestañas `Amigos` | `General` (`HomeFeedTab.GENERAL`), solicitud única de permiso al entrar en Inicio + banner no bloqueante/descartable `FriendsLocationPermissionBanner` en `Amigos` cuando falta permiso, secciones **`< 50 km`** sin cabecera ni texto arriba + **`«Caprichos más lejanos > 50 km»`** debajo en ambos feeds, fila dedicada de distancia con pin en **ambos** feeds, paginación incremental **20 en 20** (`FeedPaginationFooter`), toggle optativo «Mostrar también en General» en `CapriceScreen` (con obtención de `locationCell` al guardar si hay permiso y aún faltaba), insignia `GENERAL` + píldora compartida `CapriceLocationPill` (`ActivePollViewModel` resuelve zona sobre `effectiveDistanceCell(authorLocationCell)`) y navegación interactiva desde todos los avatares/cabeceras de perfil (`resolveAuthorTapAction`, `GeneralAuthorProfileSheet` en General/búsqueda no amiga, `FullScreenImageViewer` en foto de amigo, perfil propio desde VIP/propios y avisos en listas).
- **Verificación Android:** **133 tests unitarios JUnit5 en verde (`0` fallos, `0` errores, `0` omitidos en 29 suites)** + `assembleDebug` y comprobación en emulador (Amigos: auto-prompt sin bucle de recarga, banner `FriendsLocationPermissionBanner`, recalcular en memoria al conceder permiso, píldora de ubicación + `@autor` y avatar clicables en `ResultScreen` → `ProfileScreen` de amigo → `FullScreenImageViewer` → perfil propio). Resta confirmar en vivo con dos cuentas la escritura de un voto de no amigo dentro de los 5 minutos frente a las reglas vigentes de Firebase. iOS ya tiene distancia privada en Amigos y detalle, General progresivo, paginación/revelado por tramos y apertura de perfiles desconocidos desde General. Sigue pendiente la división visual de Amigos por 50 km; el título de la sección lejana en General es deliberadamente distinto.

**Actualización iOS del 18 de noviembre de 2026 — distancia aproximada en Amigos:** `Caprice` incluye `locationCell` opcional, separado de `nearbyCell`. La pantalla Inicio sincroniza la celda aproximada del dispositivo a `users/{uid}.locationCell` solo con permiso; usa primero la última celda aproximada local de `UserDefaults` (vigencia de 24 horas) y refresca Core Location en segundo plano. Reintenta una vez los errores temporales de ubicación. Las tarjetas de Amigos calculan distancia localmente usando la celda del capricho, `nearbyCell` o, como respaldo para publicaciones antiguas, la celda del perfil del autor. El detalle activo y el veredicto muestran la distancia aproximada y la localidad/zona si se puede resolver. Se conserva el orden cronológico de Amigos. El permiso denegado se representa con un banner descartable que permite abrir Ajustes. Guardar `locationCell` no habilita General: `Caprice.isVisible(to:)` no consulta ese campo.

El callback de carga construye primero `allItems` con `addingDistances(to:)` y deriva de ahí la primera página visible. Así el primer lote no usa los modelos sin distancia de la respuesta original y la ubicación aparece sin tener que cambiar a General y volver (arreglo iOS `1f2c95e`).

La resolución de la celda usada para medir distancia es explícita en el modelo:

```swift
func effectiveDistanceCell(authorLocationCell: String? = nil) -> String? {
    [locationCell, nearbyCell, authorLocationCell]
        .compactMap { $0?.trimmingCharacters(in: .whitespacesAndNewlines) }
        .first { !$0.isEmpty }
}
```

La persistencia del perfil es parcial (`users/{uid}.updateData(["locationCell": cell])`) y solo se intenta para el UID autenticado. La lógica de publicación sigue comprobando `nearbyCell`; no debe reutilizarse `locationCell` en consultas de General. Este campo no es secreto por sí mismo: su lectura sigue sujeta a las reglas vigentes de `users`; esta implementación no cambia esas reglas.

**Actualización iOS del 6 de diciembre de 2026:** la celda local usada para mostrar la distancia al reabrir Amigos tiene una vigencia de 10 minutos. `CoreLocationLocationRepository` reutiliza también ubicaciones recientes de hasta 10 minutos y después solicita una nueva.

**Paridad:** Android e iOS comparten el contrato `nearbyCell`, la rejilla `0,05°`, la ubicación aproximada y el voto público sujeto a reglas. Ambos muestran distancia privada en Amigos y en el detalle, y ordenan Amigos por fecha descendente sin agrupar publicaciones por distancia. La separación de menos/más de 50 km se aplica solo a General; Android titula la sección «Caprichos más lejanos > 50 km» e iOS «Caprichos lejos de ti». Ambos tienen carga progresiva y apertura de perfiles desde General.


## 12. Feed General progresivo en iOS (16 de noviembre de 2026)

Implementado en `feature/caprices`, commit iOS `461a95b`. La pestaña y los textos de publicación pasan de «Para ti» a **General**; el contrato Firestore `nearbyCell` no cambia. La pestaña Amigos conserva su carga y UI existentes.

### Flujo de lectura

1. `NearbyCapriceFeedViewModel.loadIfNeeded` mantiene el resultado por UID durante 60 segundos y evita recargas innecesarias; el refresco manual llama a `load(userID:)`.
2. `GetNearbyCapricesUseCase.observeProgressiveFeed` obtiene ubicación aproximada, bloqueos y lotes del puerto `NearbyCapriceRepository`. Descarta publicaciones propias, autores bloqueados, autores incluidos en la lista actual de amigos aceptados y documentos sin celda pública; resuelve perfiles de autor en grupos de hasta 5. Si no puede resolver un perfil, omite esa tarjeta. Las publicaciones de amigos permanecen en Amigos.
3. `FirestoreNearbyCapriceRepository.streamDiscoverableCaprices` consulta `caprices` con `nearbyCell != ""` y `order(by: "nearbyCell")`. Primero intenta una lectura local `.cache` y emite los documentos disponibles si hay alguno. Después consulta el servidor: primera página de 5 documentos y páginas posteriores de 20 con `start(afterDocument:)`; deduplica por ID y omite documentos mal formados individualmente. No limita la distancia ni modifica reglas.
4. Cada lote del servidor incluye los documentos ya recogidos; el caso de uso vuelve a calcular y ordenar los candidatos conocidos por distancia al centro de celda, fecha descendente e ID. La UI se actualiza durante la lectura; el orden final es global al terminar la última página. Mientras carga, cada orden provisional solo cubre lo recibido hasta ese momento.
5. `CapriceFeedView` muestra los resultados de hasta 50 km primero sin cabecera y, si hay elementos más lejanos, añade «Caprichos lejos de ti» antes del grupo de más de 50 km. El corte se aplica a General, no a Amigos.
Android (`a871183`, 17 de noviembre de 2026) e iOS (18 de noviembre de 2026) incluyen en General las publicaciones de amigos aceptados con `nearbyCell` válido. `GetNearbyCapricesUseCase` sigue excluyendo las publicaciones propias y las de autores bloqueados por el usuario. En iOS los UID de amistades se usan para invalidar la caché de General y volver a comprobar bloqueos cuando cambia la lista, por ejemplo, al bloquear a un amigo.

## 14. Precio opcional del capricho en iOS (17 de noviembre de 2026)

`CreateCapriceView` ofrece un campo opcional de precio en euros. `CreateCapriceViewModel` acepta coma o punto decimal, interpreta el campo vacío como `nil` e impide publicar si el valor escrito no es numérico o es negativo. `SaveCapriceUseCase` lo pasa al `Caprice.Builder`; la entidad conserva `price: Double?`.

`FirestoreCapriceRepository` escribe `price` solo cuando existe y todos los lectores iOS y Android (`toCapriceOrNull`) lo convierten a `Double?`. Los documentos antiguos sin ese campo siguen cargando y no muestran precio. `CapricePriceLabel` (iOS) y `CapricePrice.formatEuros` (Android) lo presentan con formato EUR en el feed, la votación activa y el veredicto. No requiere migración, índice ni cambio de reglas. El contrato está en [firebase-data-contract.md](../firebase-data-contract.md); ambos clientes alcanzan paridad completa.

En el estado documentado el 16 de noviembre, General recorría todas las páginas públicas del servidor y todavía no tenía barra «Cargar más». La actualización del 17 de noviembre de este documento añade paginación visual y carga diferida de perfiles; sigue recorriendo todos los documentos públicos para ordenar la cercanía global. iOS conserva el título solicitado por el usuario, mientras Android muestra «Caprichos más lejanos > 50 km».

## 13. Resultados cerrados en tarjetas del feed iOS (17 de noviembre de 2026)

Al cerrarse una encuesta, las tarjetas de Amigos y General muestran el porcentaje de cada opción, resaltan la ganadora y colocan hasta tres avatares de los primeros votantes de cada opción junto a su porcentaje. Si hay más votantes, `+N` resume los perfiles no mostrados. En empate se muestran los avatares por opción sin marcar una ganadora; sin votos se indica que nadie votó.

### Flujo

1. `CapriceFeedView` actualiza el reloj de la tarjeta y pide el resultado cuando detecta que el capricho venció; si la tarjeta ya estaba cerrada al entrar en el feed, lo carga de inmediato.
2. `FeedPollResultViewModel` conserva los resultados en memoria durante la vida de la pantalla y evita lecturas repetidas para la misma tarjeta.
3. `GetFeedPollResultUseCase` consulta `VoteRepository.getVotes`, calcula `VoteSummary` y `StandardVerdictStrategy`, y busca como máximo los tres primeros perfiles por opción, ordenados por la fecha del voto. Un perfil inexistente no impide mostrar los porcentajes.
4. `FeedPollResult` entrega a la vista el veredicto y los perfiles parciales. `UserAvatarView` reutiliza `UserAvatarStore` para cargar las fotos de perfil y mantiene la inicial como respaldo.

Esta lectura se hace solo para encuestas cerradas que aparecen en pantalla; no añade listeners por tarjeta, campos, colecciones ni cambios en las reglas de Firestore. Android implementa el flujo equivalente en `GetFeedPollResultUseCase`, `CapriceViewModel.loadClosedPollResultIfNeeded` (reutilizando perfiles de sesión y evitando lecturas duplicadas) y `HomeFeedComponents`, logrando paridad completa entre ambas plataformas.

## 15. Paginación progresiva de Amigos y General en iOS (17 de noviembre de 2026)

`CapriceFeedView` reutiliza un pie de paginación para ambos feeds. Cada ViewModel enseña 5 caprichos al principio y añade 5 más cada 60 ms hasta completar una página de 20. Después, «Cargar N más» revela la siguiente parte ya almacenada en memoria. El pie informa «Mostrando X de Y caprichos» y permanece oculto mientras se carga o revela una tanda.

### Amigos

1. `CapriceComposition.makeFeedViewModel` crea lecturas `FirestoreSource.cache` y `FirestoreSource.server` separadas.
2. `GetFriendsCapricesUseCase.observeProgressiveFeed` carga amistades aceptadas una vez. Intenta primero lecturas `FirestoreSource.cache` y emite subtotales no vacíos según terminan las consultas; después repite con `FirestoreSource.server` y emite el resultado completo confirmado. Mantiene hasta ocho consultas concurrentes, un máximo de 100 caprichos por amigo y 200 en el feed, ordenados por fecha descendente e ID.
3. `CapriceFeedViewModel` conserva el resultado confirmado al refrescar hasta recibir la respuesta completa del servidor. El pie permite revelar páginas en memoria sin repetir esas consultas.

El adaptador actual filtra por `userId`, descarga los documentos de ese amigo y ordena/aplica el límite en memoria; por tanto, `limit` no reduce las lecturas de Firestore. La paginación de la interfaz tampoco es paginación real de servidor.

### General

1. `FirestoreNearbyCapriceRepository.streamFirstDiscoverableCapricePage` emite hasta 50 documentos de caché local para las 25 celdas próximas, consulta esas celdas en servidor con límite 5 y obtiene la primera página global del servidor de 5. Devuelve un cursor opaco respaldado por el último `QueryDocumentSnapshot`; `loadNextDiscoverableCapricePage` solicita páginas globales de 20 con `start(afterDocument:)` solo bajo demanda.
2. `GetNearbyCapricesUseCase.observeCandidates` descarta candidatos propios, de autores bloqueados o con `nearbyCell` ausente o inválido, y ordena los candidatos descargados por distancia ascendente, fecha descendente e ID. `NearbyCapriceCandidate` mantiene la publicación y distancia sin resolver el autor. Las páginas que solo contienen elementos filtrados se saltan hasta encontrar resultados o terminar.
3. `NearbyCapriceFeedViewModel` muestra inicialmente hasta 10 elementos; al acercarse a los últimos cinco solicita otra página de 20. Solo hidrata perfiles de los elementos que revela, en lotes de cinco. La vista muestra un indicador al descargar. Las tarjetas con perfil inexistente continúan omitiéndose.
4. El refresco sustituye los candidatos por la primera respuesta nueva del servidor y conserva los estados de carga/error existentes; el usuario vuelve a avanzar progresivamente por el cursor.

La consulta cercana adelanta los primeros resultados y la paginación reduce las lecturas iniciales si el usuario no recorre todo el feed. No hay radio máximo: si se cargan todas las páginas, la sesión puede terminar leyendo toda la colección pública con `nearbyCell`. El orden por distancia es exacto entre los candidatos descargados; el orden global solo se conoce cuando se recorren todas las páginas, porque Firestore no ordena por distancia calculada del cliente. La consulta cercana usa `nearbyCell IN (...)` + `timestamp DESC`; si falla (por ejemplo, por índice no disponible), continúa con la consulta global. No se modificaron el esquema, reglas ni índices de Firestore. Android e iOS muestran páginas de 10, avanzan automáticamente al acercarse a las últimas cinco tarjetas y revelan los elementos de cinco en cinco; no hay botón manual de «Cargar más». Amigos mantiene el orden cronológico y no se divide por distancia en Android ni en iOS; el corte de 50 km se aplica solo a General.


## 16. Pulido visual del feed, creación y detalle iOS (17 de noviembre de 2026)

- La foto de una tarjeta del feed ocupa 230 puntos y se abre tocándola directamente; se quitó el icono de lupa superpuesto. El título conserva su acción separada para abrir el capricho.
- Las fotos de `ActivePollView` y `ResultView` ocupan 260 puntos, con recorte de relleno y esquinas redondeadas.
- `CreateCapriceView` registra las áreas de sus campos: un toque fuera de ellos cierra el teclado y tocar otro campo mantiene el foco. El botón fijo deja 45 puntos adicionales respecto a la barra inferior.
- `ActivePollView` permite volver con un gesto horizontal que empieza en los 28 puntos del borde izquierdo y debe desplazarse al menos 90 puntos, principalmente en horizontal.

Son cambios de presentación e interacción SwiftUI. No cambian el modelo, los casos de uso, el esquema de Firestore ni las reglas. Android alinea las alturas de imagen (`230.dp` en `HomeFeedComponents` y `260.dp` en `ActivePollScreen` / `ResultScreen`); el resto de detalles queda registrado en la matriz del [roadmap](../../roadmaps/ROADMAP.md).

## 17. Abrir autores desconocidos desde General en iOS (18 de noviembre de 2026)

En General, tocar el avatar o `@username` navega a `FriendProfileView` si el autor ya es amigo aceptado; para cualquier otro autor presenta `GeneralAuthorProfileSheet`. En Amigos se conserva la navegación existente al perfil de amistad.

`GetNearbyCapricesUseCase` marca `canOpenAuthorProfile = true` al hidratar los elementos públicos. `CapriceFeedView` usa esa propiedad en las acciones del avatar y del nombre, y conserva el `UserProfile` del propio `CapriceFeedItem`: no hace otra lectura de perfil para abrir la hoja. La hoja enseña el username y la biografía, no recuerdos privados, y ofrece enviar una solicitud.

Para reutilizar el flujo ya existente, la hoja prepara `SearchUserViewModel` con `prepareResult(for:)` usando el perfil recibido; el botón llama a `sendFriendRequest()`, con los mismos estados de carga, solicitud enviada, solicitud existente y errores de la pantalla de búsqueda. No se añaden consultas, colecciones, campos ni reglas de Firestore. El roadmap compartido describe en Android la apertura de `GeneralAuthorProfileSheet` y el acceso a búsqueda/solicitud en «Tu gente», pero queda pendiente revisar su código actual para confirmar si la solicitud también se envía dentro de la hoja. Android debe avisar personalmente a Daniel del comportamiento; si difiere, ambos decidirán qué interacción conservar antes de hacer más cambios.

## 18. Respuestas iniciales según el tipo de capricho en iOS (21 de noviembre de 2026)

`CreateCapriceViewModel` proporciona estos valores iniciales al formulario:

| Tipo | Respuesta 1 | Respuesta 2 | Ejemplo del campo de pregunta |
| --- | --- | --- | --- |
| `Compra` | `Sí, cómpratelo` | `No, no te lo compres` | `Ej. ¿Me compro estas zapatillas?` |
| `Plan` | `Sí, hazlo.` | `No, no lo hagas` | `Ej. ¿Voy a correr?` |

La selección de categoría llama a `selectType(_:)`. El ViewModel compara **las dos** respuestas actuales con los valores predeterminados del tipo anterior. Solo si ambas siguen intactas actualiza las respuestas al par del nuevo tipo; si el usuario ha personalizado cualquiera de ellas, conserva las dos respuestas introducidas. De este modo no se pisan respuestas escritas al alternar Compra/Plan. Los placeholders de pregunta y respuestas siguen el tipo activo. Tras una publicación correcta se limpia el borrador y el formulario vuelve a Compra con sus respuestas iniciales; un error de publicación conserva el borrador.

Esto es comportamiento de presentación y estado del formulario. `Caprice.answer1` y `Caprice.answer2` se guardan como texto normal: no cambia el modelo, la validación, `SaveCapriceUseCase`, el payload de Firestore ni las reglas. El equivalente Android debe seguir el contrato en [roadmaps/ROADMAP.md](../../roadmaps/ROADMAP.md#8-respuestas-iniciales-de-compra-y-plan-en-android).

## 19. Media subcollection, bloqueo bidireccional y validadores anti-spam en iOS (24 de noviembre de 2026)

### 19.1 Fotos en subcolección `caprices/{id}/media/image`

iOS alinea el almacenamiento de fotos de capricho con Android:

- **Escritura:** `FirebaseCapriceRepository` escribe `hasImage: true` en el documento padre y la imagen (`imageUrl`, `userId`, `createdAt`) en `caprices/{id}/media/image` dentro de un `WriteBatch`.
- **Lectura:** `FirestoreCapriceMediaRepository` carga la imagen bajo demanda desde la subcolección y limita la caché de URL a 4 MiB con `NSCache`. `GetCapriceMediaUseCase` comparte peticiones concurrentes del mismo `capriceId`.
- **Vista:** `CapriceMediaStore` (observable) gestiona el estado de carga por capricho. `CapriceImageView`, `ActivePollView`, `ResultView`, `ProfileMemoryCard` y `FeedCommentsPreviewSheet` usan `CapriceMediaStore` en lugar de leer `imageUrl` del documento padre.
- **Retrocompatibilidad:** Los caprichos sin `hasImage` usan `imageUrl` del documento padre como fallback. `FirestoreCapriceDecoder` resuelve `hasImage` como `true` si el campo está presente o si existe `imageUrl` no vacío.
- **Limpieza:** `CaprichometroApp` limpia la caché de media al cerrar sesión.

### 19.2 Decoder centralizado

`FirestoreCapriceDecoder` unifica la decodificación de documentos Firestore a `Caprice` en todos los repositorios: `FirestoreCapriceDetailsRepository`, `FirestoreCapriceObservationRepository`, `FirestoreNearbyCapriceRepository` y `FirestoreOwnCapriceObservationRepository`. Elimina la duplicación de lógica de parseo de `timestamp`, `hasImage`, `visibleToUserIds` y `nearbyCell`.

### 19.3 Bloqueo bidireccional en General

`GetNearbyCapricesUseCase.observeCandidates` carga ubicación y bloqueos salientes en paralelo; si falla una de esas dependencias, esa carga del feed falla. Después, `hydrateCandidates` comprueba bloqueos en ambos sentidos por autor y carga el perfil. Si falla la comprobación o la lectura del perfil de un autor, omite solo sus tarjetas (cierre seguro); no deja pasar el capricho por un error de red. El modo progresivo también propaga errores de ubicación/bloqueo inicial y omite autores cuyo bloqueo o perfil no se pudo resolver.

### 19.4 Validadores anti-spam

`CapriceValidators` alinea los límites con Android:

| Campo | Límite |
| --- | --- |
| Pregunta | ≤ 200 caracteres |
| Opción (answer1, answer2) | ≤ 60 caracteres |
| Precio | 0 – 1 000 000 |
| Biografía | ≤ 160 caracteres |

La pregunta y las opciones pasan por `CapriceValidators` y `Caprice.Builder`; la UI muestra contadores en vivo. El precio se valida al construir el capricho y la bio mediante `UpdateUserBiographyUseCase` (máximo 160; iOS rechaza valores vacíos).

La escritura de media no añade campos raíz nuevos aparte de `hasImage` ni requiere índices. Las reglas de `media` deben autorizar el `WriteBatch` mediante `getAfter(...)`; este commit solo documenta el comportamiento existente y no cambia reglas.

## 20. Arranque del feed y ubicación single-flight en iOS (25 de noviembre de 2026)

- `CapriceFeedViewModel.initialFeedReadyUserID` marca el primer resultado utilizable de Amigos (un lote no vacío de caché/servidor, una respuesta final vacía o un error). `LoggedInView` incluye ese estado en el ID de la observación y no inicia el listener de avisos a amigos antes de ese punto; un fallo del feed no deja los avisos bloqueados indefinidamente.
- `CapriceComposition` crea una sola instancia de `CoreLocationLocationRepository` y la inyecta a Amigos, General, creación y detalle. Las llamadas concurrentes comparten una tarea de `CLLocationManager`; la caché de ubicación aceptada conserva su vigencia de diez minutos.
- No cambia el contrato Firestore, la precisión de ubicación ni la sincronización de `locationCell`. Reduce solicitudes duplicadas, pero no es una medición de latencia.

## 21. Propagación de bloqueos al feed de Amigos iOS (`feature/friendships`, 28 de noviembre de 2026)

- Tras confirmar `BlockUserUseCase`, `FriendRequestsViewModel` elimina el usuario de amigos/solicitudes y publica su UID en `blockedUserIDs`.
- `CapriceFeedView` observa ese conjunto y elimina inmediatamente las tarjetas cuyo autor está bloqueado. Si cambia la lista aceptada de amigos, `CapriceFeedViewModel` conserva los posts de los amigos restantes mientras vuelve a consultar, en vez de dejar el feed vacío.
- Android (`HomeFeedViewModel.onUserBlocked`) hace la misma purga inmediata en Amigos y General y además invalida sus cachés de perfil/caprichos. La rama iOS `feature/friendships` no contiene General, así que este cambio solo cubre el feed de Amigos; no se trasladan commits de `develop` a esta rama.


## 22. Categorías de capricho ampliadas en iOS (1 de diciembre de 2026)

El selector de CreateCapriceView ofrece Compra, Plan, Ropa, Tecnología, Comida, Viajes y Otro. Cada valor se persiste en el campo type ya existente, que sigue siendo una cadena; no se añaden campos, colecciones, índices ni reglas.

CreateCapriceViewModel adapta el ejemplo de pregunta y respuestas iniciales a cada categoría. Al cambiar de categoría solo sustituye las respuestas si el usuario aún no había editado las respuestas predeterminadas; el texto personalizado se conserva. Tras publicar correctamente, el formulario vuelve a Compra.

En iOS, ProfileCategoryStatistics y ProfileCategoryCapricesSheet reconocen y filtran las siete categorías. ProfileMemoryCard usa iconos acordes con Tecnología, Viajes y Otro. Android mantiene Compra/Plan en el formulario y cuatro grupos de estadísticas (Compras, Planes, Ropa y Otros); la creación y clasificación de las categorías nuevas queda pendiente de paridad.

## 23. Limpieza visual de caprichos en iOS (1 de diciembre de 2026)

El formulario muestra Compra, Plan, Ropa, Tecnología, Comida, Viajes y Otro sin emojis; conserva las claves de traducción ES/EN. Se elimina la instrucción redundante debajo del campo «Precio opcional» y la flecha decorativa del botón de publicación. En las tarjetas de opciones se mantiene «GANADOR» (localizado como “WINNER” en inglés), sin el trofeo emoji. En la vista previa del comentario se conserva el icono de burbuja por decisión del usuario. No cambian el ViewModel, la creación, los datos, las consultas ni Firebase.

## 24. Denuncias de publicaciones en iOS (3 de diciembre de 2026)

- La acción de bandera abre `CapriceReportSheet` en las tarjetas de Amigos/General y en `ActivePollView`/`ResultView`, también cuando se llega desde el perfil o una notificación; no aparece en publicaciones propias.
- `CapriceReportReason` usa los valores wire `spam`, `offensive`, `inappropriate` y `other`. `ReportCapriceUseCase` valida UID, impide denunciar el propio capricho y recorta detalles a 200 caracteres.
- `FirestoreCapriceReportRepository` escribe los dos documentos del contrato en un único `WriteBatch`. El registro `users/{reporterUid}/reportedCaprices/{capriceId}` permite reconstruir los elementos ocultos; una sola lectura remota por UID/sesión se comparte entre feeds. La caché `UserDefaults` por UID los oculta inmediatamente y al reiniciar.
- Los view models de ambos feeds filtran la caché y retiran una publicación recién denunciada. Después de guardar, la hoja ofrece bloquear también al autor; el bloqueo usa `FriendRequestsViewModel.blockUser` y la lógica existente de `userBlocks`. Denunciar no borra el documento ni bloquea por sí solo.
- Las rutas y reglas ya están descritas en el contrato compartido. Este cambio no modifica ni despliega reglas.

## 25. Edición y borrado de caprichos en iOS (3 de diciembre de 2026)

`UpdateCapriceUseCase` permite editar la publicación propia solo antes de `timestamp + 300_000` y tras leer los votos desde servidor y confirmar que no hay ninguno. Valida pregunta, respuestas y precio con los validadores existentes; actualiza categoría, pregunta, respuestas, precio y `hasImage`, conservando ID, timestamp, audiencia, ubicación y media. `ActivePollView` solo presenta «Editar» en una votación abierta sin votos; el caso de uso vuelve a comprobar plazo, autor y votos antes de escribir. Tras guardar, reprograma el aviso local de cierre con la pregunta nueva y mantiene el vencimiento original; no vuelve a generar el aviso de creación.

`DeleteCapriceUseCase` permite al autor borrar tanto encuestas abiertas como cerradas. `FirestoreCapriceRepository` elimina `votes`, `media` y `comments` antes del documento padre, con lotes de hasta 450 documentos (media se borra de uno en uno por el tamaño potencial de los Data URI). Omite `reports`: sus documentos solo son legibles por el denunciante, por lo que la consulta del propietario recibe `Missing or insufficient permissions`; Android intenta leerlos e ignora cualquier error de lectura. Las denuncias y sus documentos espejo pueden quedar huérfanos porque Firestore no elimina subcolecciones automáticamente. Si falla la limpieza de las colecciones accesibles, deja el padre para permitir reintentar. Al completarse invalida la caché y cancela los avisos locales de creación/cierre; la presentación retira el elemento de feeds y recuerdos y recalcula estadísticas. No hay campos nuevos ni cambios de reglas. El control de cero votos para editar es una validación de cliente, como en Android; las reglas desplegadas deben seguir permitiendo el conjunto de campos editable.


## 17. Paginación automática del feed Android e iOS (6 de diciembre de 2026)

Ambas plataformas empiezan con una página visible de 10 caprichos, revelan primero cinco y completan la tanda en grupos de cinco. Al acercarse a los últimos cinco elementos visibles, solicitan automáticamente la siguiente página de 10 mediante el scroll; se eliminó el botón manual «Cargar más». Android usa `HomeFeedList` (`LazyListState` + `snapshotFlow`) y `HomeFeedViewModel`; iOS usa la aparición de las tarjetas y `CapriceFeedViewModel`. Amigos conserva un máximo de 200 elementos; General continúa usando su cursor de servidor.
