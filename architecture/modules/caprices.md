# Creación y Ciclo de Caprichos — Caprichómetro

Este documento describe la validación desacoplada, la construcción inmutable, la persistencia de las dudas de votación y el feed social de amigos en Caprichómetro.

---

## 1. Esquemas del Flujo (con función de cada clase)

### 1.1 Flujo de Creación y Publicación

```text
[ 📝 CapriceScreen.kt — Formulario donde el usuario escribe pregunta, opciones A/B y elige foto ]
       │
       ▼ (Chain of Responsibility: cadena de reglas)
[ 🛡️ CapriceValidators.kt — NotBlank ──> MinLength (≥6) ──> DifferentOptions (A ≠ B) ]
       │
       ▼ (Validación superada)
[ 🧱 Caprice.Builder (Caprice.kt) — Construye el modelo inmutable validando campos obligatorios ]
       │
       ▼
[ ⚙️ CapriceViewModel.kt — Comprime foto (si hay) y coordina el guardado ]
       │
       ▼
[ 🧠 SaveCapriceUseCase.kt — Caso de uso que invoca al repositorio del dominio ]
       │
       ▼
[ ☁️ FirestoreCapriceRepository.kt — Guarda en Firestore: users/{userId}/caprices ]
       │
       ▼
[ ⏱️ ActivePollScreen.kt — Pantalla de cuenta atrás (5 min) y alarma local del autor ]
```

### 1.2 Flujo del Feed de Inicio (Dudas de Amigos)

```text
[ 🏠 HomeScreen.kt — Pantalla de Inicio; recalcula cada 60s "Ahora/Xm/Xh" y "Activa/Cerrada" ]
       │
       ▼ (1. Al entrar en Inicio o pulsar 'Actualizar')
[ ⚙️ CapriceViewModel.kt — Pone isFeedLoading = true (ruedita de carga) y pide el feed ]
       │
       ▼ (2. Ejecuta la lógica de negocio)
[ 🧠 GetFriendsCapricesUseCase.kt — Descarga las dudas de tus amigos ]
       ├── Consulta GetAcceptedFriendsUseCase.kt (amigos aceptados y sin bloqueo)
       ├── Pide en paralelo a FirestoreCapriceRepository.kt hasta 20 dudas por amigo
       ├── Une cada duda con su autor en CapriceFeedItem.kt (Caprice + UserProfile)
       └── Ordena por fecha y devuelve las 20 dudas más recientes
       │
       ▼ (3. Devuelve la lista al ViewModel)
[ 📦 CapriceState (en CapriceViewModel.kt) — Apaga la ruedita (isFeedLoading = false) y guarda feedItems ]
       │
       ▼ (4. La pantalla detecta el cambio y dibuja las tarjetas)
[ 🃏 CapriceFeedCard (en HomeScreen.kt) — Muestra @username, foto WebP sin parpadeo y opciones A/B ]
       │
       ▼ (5. Si el usuario toca la tarjeta de un amigo)
[ ⏱️ ActivePollScreen.kt (con authorUsername) — Muestra "Duda de @amigo" y su cuenta atrás (sin alarmas propias) ]
```

---

## 2. Patrones de Diseño Aplicados

1. **Chain of Responsibility (`Validator<T>`):** Cada validador comprueba una regla concreta (`NotBlankValidator` verifica presencia $\to$ `MinLengthValidator` longitud mínima $\to$ `DifferentOptionsValidator` que ambas opciones difieran) y delega al siguiente elemento de la cadena.
2. **Builder (`Caprice.Builder`):** Construye la entidad inmutable `Caprice` garantizando que todos los invariantes (pregunta no vacía, dos opciones obligatorias) se satisfacen antes de instanciarla.
3. **UDF / Estado Reactivo (`StateFlow<CapriceState>`):** El ViewModel expone una única "caja de datos" (`CapriceState`) con interruptores como `isFeedLoading` o `isLoading` para que la vista muestre el indicador de carga o la lista de tarjetas automáticamente.

---

## 3. Implementación actual en iOS — 4 de noviembre de 2026

Los apartados 1 y 2 recogen la arquitectura compartida y los patrones de Android. iOS mantiene las mismas capas y el formato compartido de datos, con los siguientes componentes propios.

### Modelo y validaciones

- `Caprice` es un `struct` inmutable, `Identifiable` y `Hashable`, con ID del documento, propietario, tipo, pregunta, dos respuestas, fecha en milisegundos e `imageURL` con valor por defecto vacío.
- `expirationTimestamp` calcula `timestamp + 300_000`; no es un campo guardado. Los campos persistidos están en el [contrato de Firebase](../firebase-data-contract.md).
- `CreateCapriceViewModel` recorta espacios exteriores, exige una pregunta de seis caracteres como mínimo y dos opciones no vacías. Impide opciones iguales ignorando mayúsculas y espacios exteriores, muestra el aviso y desactiva el botón.
- Estas validaciones están en el ViewModel. iOS todavía no incorpora la cadena de validadores ni el Builder del apartado Android.

### Guardado y pantalla activa

1. `CreateCapriceView` recoge los datos y el ViewModel obtiene el UID de la sesión.
2. `SaveCapriceUseCase` genera el `timestamp` y pide guardar a `CapriceRepository`.
3. `FirestoreCapriceRepository` guarda los seis campos de texto/fecha y añade `imageUrl` si hay foto; devuelve el ID automático del documento.
4. El caso de uso devuelve un `Caprice` completo con ese ID, el mismo `timestamp` y su imagen.
5. El ViewModel asigna `createdCaprice`, limpia el formulario y la vista abre `ActivePollView` mediante `navigationDestination(item:)`.
6. La pantalla muestra pregunta, foto opcional, dos opciones y una cuenta atrás actualizada cada segundo desde la fecha de cierre. No reinicia el plazo al crear la vista. En cero muestra «Votación cerrada», `00:00` y la fecha/hora de cierre.
7. Después del guardado, el ViewModel coordina los [avisos locales](notifications.md) con un manejo de errores separado.

### Fotos desde cámara o galería

- `ImageStorageRepository` es el puerto del dominio (`Data` → `String` asíncrono); `UploadCapriceImageUseCase` lo invoca. El adaptador activo `Base64ImageStorageRepository` convierte WebP en `data:image/webp;base64,...`. `CapriceComposition` inyecta estas dependencias.
- «Elegir foto»/«Cambiar foto» abre un menú con cámara y galería. La galería usa `PhotosPicker`; `CapriceCameraPicker` adapta la cámara nativa, muestra la captura a pantalla completa y gestiona disponibilidad y permiso. `NSCameraUsageDescription` está en el plist de la app. Cancelar conserva la foto previa; si el permiso está denegado, ofrece abrir Ajustes.
- La cámara entrega un `UIImage` que `cameraImageData(from:)` convierte a datos en segundo plano. Ambas fuentes pasan por `prepareImage(using:)` y `CapriceImageProcessor`: máximo 800 px, proporciones/orientación conservadas y WebP al 75 % con `SDWebImageWebPCoder`. El tamaño final depende de la imagen.
- Durante la preparación se desactiva guardar. Las versiones de selección y la cancelación evitan colocar una carga antigua sobre una foto retirada; el guardado correcto limpia la selección.
- Al publicar, el ViewModel obtiene el data URI mediante el caso de uso de imágenes y lo pasa a `SaveCapriceUseCase`. El repositorio conserva el formato del [contrato](../firebase-data-contract.md). Sin foto omite `imageUrl`; al leer un documento sin el campo, devuelve `imageURL = ""`.
- `CapriceImageView` muestra Base64 o HTTPS en miniatura y poll. Mantiene la imagen y `loadedSource` en estado y ejecuta la carga desde un `ZStack` estable; cambiar entre indicador e imagen ya no reinicia la tarea. Un fallo de foto se muestra dentro del componente.

### Lectura y feed de amigos

- `CapriceRepository.getCaprices(userID:limit:)` y `GetCapricesUseCase` consultan por `userId`, con `timestamp` descendente y un límite.
- `GetFriendsCapricesUseCase` reutiliza el cargador de amistades para obtener amigos aceptados y no bloqueados. Consulta hasta 20 caprichos por amigo, combina las listas y conserva los 20 más recientes en total.
- `CapriceFeedItem` une cada capricho con el perfil del autor. `CapriceFeedViewModel` gestiona carga, error, cancelación y resultados correspondientes a la sesión actual.
- `LoggedInView` contiene Inicio y Crear. Inicio muestra el `@username`, tipo, pregunta y opciones, con estado vacío, reintento y actualización manual. Los caprichos se cargan al entrar mediante `.task`; no hay escucha en tiempo real del feed.
- Las tarjetas del feed son enlaces al detalle y muestran los minutos restantes («Quedan 3 min», «Queda 1 min») o cuánto hace que cerró («Cerró ahora», «Cerró hace 2 min»). `ActivePollView` recibe el capricho y el nombre del autor; muestra el `@username` y conserva la fecha original para la cuenta atrás o el cierre.
- Si hay `imageURL`, cada tarjeta añade `CapriceImageView` debajo de la pregunta y antes de las opciones, dentro de su enlace al poll. Usa el campo de los documentos ya consultados, sin añadir otra consulta a Firestore. Sin foto mantiene la tarjeta de texto.
- La antigüedad y el estado de la tarjeta se recalculan cada 60 segundos. La antigüedad se expresa como «Ahora», minutos, horas o días. Esta actualización visual no consulta Firestore; la cuenta atrás del detalle sigue actualizándose cada segundo.

### Avisos y apertura por ID

- Una escucha independiente detecta publicaciones nuevas de amigos con la app abierta. Al volver consulta solo el último capricho de cada amigo y evita repetirlo mediante un historial local por cuenta; la recuperación admite el último cerrado. El feed conserva sus consultas puntuales.
- Pulsar un aviso propio o de un amigo abre el documento exacto mediante `CapriceDetailsRepository` y `GetNotificationCapriceUseCase`. `NotificationCapriceView` reutiliza `ActivePollView` con carga, error y reintento; no depende de los 20 elementos del feed. El router conserva la petición hasta preparar la sesión y se comprueba la cuenta receptora y el acceso propio/de amigos.
- El flujo completo, las diferencias entre avisos propios/amigos y los límites con la app cerrada están en [notificaciones](notifications.md). No hay campos ni colecciones nuevos; las consultas están en el [contrato](../firebase-data-contract.md).

### Límites actuales

- Las opciones son texto: todavía no se guardan votos ni se calculan resultados.
- El cierre mostrado se deriva del tiempo; no escribe un estado nuevo en Firestore.
- No hay pantalla de perfil ni historial propio. Tampoco se restaura automáticamente el capricho activo al iniciar de nuevo la app.
- El usuario confirmó el flujo de publicación a pantalla activa. La app compiló para iOS Simulator arm64 con SDK 27.2; las suites XCTest históricas no se han vuelto a ejecutar por estos avances.

La navegación del feed compiló el 3 de noviembre de 2026 para iOS Simulator arm64 con SDK 27.2. Se añadió una preview de un capricho cerrado de un amigo; la interacción al pulsar tarjetas y volver al feed todavía requiere comprobación manual.

También compilaron las fotos, la cámara y las fotos del feed. Las comprobaciones temporales verificaron Base64 con un WebP Android, guardado con/sin foto en memoria, corrección del bucle de carga y orientación vertical/callbacks de cámara con una imagen ficticia. No se añadieron suites al repo ni se escribieron datos reales en Firebase. Siguen pendientes los permisos y la captura física, el recorrido real de publicación/lectura entre plataformas y las tarjetas con/sin foto y su navegación en la app.

El 4 de noviembre compilaron los avisos, la recuperación del último pendiente y la apertura por ID. Las comprobaciones temporales con repositorios ficticios verificaron recuperación e historial (13 casos) y rutas/carga/acceso/cancelación (14 casos). No usaron Firebase real ni añadieron suites al repo. El banner nativo, su pulsación y el arranque desde cerrado requieren comprobación en dispositivo; el registro detallado está en la [guía iOS](../../agent-guides/ios.md).

---

## 4. Subida, Optimización de Imágenes y Feed en Android

Para no saturar el almacenamiento ni incurrir en costes obligatorios con tarjeta de crédito en Firebase Storage (plan Blaze), las imágenes capturadas con el selector nativo (`Photo Picker`) se optimizan y comprimen localmente en memoria a formato WebP (~40-60 KB). El almacenamiento soporta tanto Data URIs Base64 directos (0€ / Spark) como URLs públicas de Cloud Storage.

```text
[ 📱 CapriceScreen.kt — Usuario elige foto de la galería con Photo Picker ]
       │
       ▼ (1. Archivo original de 4 a 10 MB)
[ 🗜️ ImageCompressor.kt — Escala a máx. 800 px y comprime a WebP (75% calidad, ~40-60 KB) ]
       │
       ▼ (2. UploadCapriceImageUseCase.kt invoca al adaptador de almacenamiento)
[ 💾 Base64ImageStorageRepository.kt — Codifica bytes a "data:image/webp;base64,..." (0€ / Sin tarjeta) ]
       │
       ▼ (3. SaveCapriceUseCase.kt guarda el documento completo)
[ ☁️ Firestore: users/{userId}/caprices/{id} — Guarda pregunta, opciones e imageUrl ]
       │
       ▼ (4. Lectura sin parpadeos en HomeScreen, ActivePollScreen, ResultScreen y ProfileScreen)
[ 🖼️ ImageModelHelper.kt — Caché LruCache en memoria que entrega el ByteArray estable a AsyncImage ]
```

### Componentes y Responsabilidades en Android (Arquitectura Hexagonal):
- **Capa de Dominio (`domain`)**:
  - `Caprice.kt`: Entidad con atributo opcional `imageUrl: String = ""` y `.setImageUrl(url)` en su `Builder`.
  - `CapriceFeedItem.kt`: Une un `Caprice` con el `UserProfile` de su autor para mostrar `@username` en el feed.
  - `ImageStorageRepository.kt`: Puerto de salida para transformar o subir la imagen comprimida.
- **Capa de Aplicación (`application`)**:
  - `UploadCapriceImageUseCase.kt`: Coordina la codificación/subida de la imagen.
  - `GetFriendsCapricesUseCase.kt`: Obtiene los amigos aceptados (sin bloqueos), descarga en paralelo hasta 20 dudas por amigo y devuelve las 20 más recientes globales.
- **Capa de Infraestructura (`infrastructure`)**:
  - `ImageCompressor.kt`: Compresor en memoria a WebP (800 px, 75%).
  - `Base64ImageStorageRepository.kt`: Adaptador gratuito que genera el Data URI Base64.
  - `ImageModelHelper.kt`: Parsea URLs o Base64 con caché `LruCache` para evitar recomposiciones o parpadeos cada segundo.
  - `HomeScreen.kt`: Pantalla del feed de amigos con refresco visual cada 60 segundos (`Ahora`, `Xm`, `Xh`, `Xd` e insignia `Activa` / `Cerrada`).
  - `ActivePollScreen.kt`, `ResultScreen.kt` y `ProfileScreen.kt`: Vistas que muestran la foto optimizada y el detalle de cada duda (propia o de un amigo).
