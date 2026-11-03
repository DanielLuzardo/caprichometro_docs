# Creación y Ciclo de Caprichos — Caprichómetro

Este documento describe la validación desacoplada, la construcción inmutable y la persistencia de las dudas de votación en Caprichómetro.

---

## 1. Esquema del Flujo

```text
[ CapriceScreen (Formulario) ]
       │
       ▼ (Chain of Responsibility)
[ Chain: NotBlankValidator ──> MinLengthValidator ──> DifferentOptionsValidator ]
       │
       ▼ (Validación superada)
[ Caprice.Builder ] ──── Construye modelo inmutable validando campos obligatorios
       │
       ▼
[ SaveCapriceUseCase ] ──> [ FirestoreCapriceRepository ]
                                       │
                                       ▼ (db.collection("caprices").add)
                       [ Persistencia en Firestore ]
                       (userId, type, question, answer1, answer2, timestamp)
                                       │
                                       ▼
                       [ Navegación inmediata a ActivePollScreen ]
```

---

## 2. Patrones de Diseño Aplicados

1. **Chain of Responsibility (`Validator<T>`):** Cada validador comprueba una regla concreta (`NotBlankValidator` verifica presencia $\to$ `MinLengthValidator` longitud mínima $\to$ `DifferentOptionsValidator` que ambas opciones difieran) y delega al siguiente elemento de la cadena.
2. **Builder (`Caprice.Builder`):** Construye la entidad inmutable `Caprice` garantizando que todos los invariantes (pregunta no vacía, dos opciones obligatorias) se satisfacen antes de instanciarla.

---

## 3. Implementación actual en iOS — 3 de noviembre de 2026

Los apartados 1 y 2 recogen la implementación Android. iOS mantiene las mismas capas y el formato compartido de datos, con los siguientes componentes propios.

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
6. La pantalla muestra pregunta, foto opcional, dos opciones y una cuenta atrás actualizada cada segundo desde la fecha de cierre. No reinicia el plazo al crear la vista. En cero muestra «Votación cerrada» y `00:00`.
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
- Las tarjetas del feed son enlaces al detalle y muestran «Activa» o «Cerrada» comparando la fecha con `expirationTimestamp`. `ActivePollView` recibe el capricho y el nombre del autor; muestra el `@username` y conserva la fecha original para la cuenta atrás o el estado cerrado.
- Si hay `imageURL`, cada tarjeta añade `CapriceImageView` debajo de la pregunta y antes de las opciones, dentro de su enlace al poll. Usa el campo de los documentos ya consultados, sin añadir otra consulta a Firestore. Sin foto mantiene la tarjeta de texto.
- La antigüedad y el estado de la tarjeta se recalculan cada 60 segundos. La antigüedad se expresa como «Ahora», minutos, horas o días. Esta actualización visual no consulta Firestore; la cuenta atrás del detalle sigue actualizándose cada segundo.

### Límites actuales

- Las opciones son texto: todavía no se guardan votos ni se calculan resultados.
- El cierre mostrado se deriva del tiempo; no escribe un estado nuevo en Firestore.
- No hay pantalla de perfil ni historial propio. Tampoco se restaura automáticamente el capricho activo al iniciar de nuevo la app.
- El usuario confirmó el flujo de publicación a pantalla activa. La app compiló para iOS Simulator arm64 con SDK 27.2; las pruebas de estos avances no se han ejecutado.

La navegación del feed compiló el 3 de noviembre de 2026 para iOS Simulator arm64 con SDK 27.2. Se añadió una preview de un capricho cerrado de un amigo; la interacción al pulsar tarjetas y volver al feed todavía requiere comprobación manual.

También compilaron las fotos, la cámara y las fotos del feed. Las comprobaciones temporales verificaron Base64 con un WebP Android, guardado con/sin foto en memoria, corrección del bucle de carga y orientación vertical/callbacks de cámara con una imagen ficticia. No se añadieron suites al repo ni se escribieron datos reales en Firebase. Siguen pendientes los permisos y la captura física, el recorrido real de publicación/lectura entre plataformas y las tarjetas con/sin foto y su navegación en la app.

---

## 4. Subida y Optimización de Imágenes

Este apartado conserva los componentes y el flujo documentado para Android. La implementación iOS de cámara, galería y fotos se describe en el apartado 3 y utiliza el mismo formato compartido.

Para no saturar el almacenamiento ni incurrir en costes obligatorios con tarjeta de crédito en Firebase Storage (plan Blaze), las imágenes capturadas con el selector nativo (`Photo Picker`) se optimizan y comprimen localmente en memoria a formato WebP (~40-60 KB). El almacenamiento soporta tanto Data URIs Base64 directos (0€ / Spark) como URLs públicas de Cloud Storage / Cloudinary.

```text
[ 📱 Móvil (Android/iOS) ]
       │
       ▼ (1. Usuario elige foto de la galería con Photo Picker)
[ Archivo original (4.5 MB) ]
       │
       ▼ (2. Compresión local en memoria)
[ Imagen optimizada WebP (~40-60 KB) ]
       │
       ▼ (3. Adaptador de Almacenamiento: Base64 o Storage)
┌────────────────────────────────────────────────────────────────────────┐
│ - Opción Gratuita Base64: data:image/webp;base64,... (0€, sin tarjeta) │
│ - Opción Cloud Storage: https://firebasestorage... (Plan Blaze)        │
└────────────────────────────────────────────────────────────────────────┘
       │
       ▼ (4. Guardado en Firestore con usecase existente)
[ Firestore: caprices/{id} ]
       ├── question: "¿Me compro esto?"
       ├── type: "Compra"
       └── imageUrl: "data:image/webp;base64,..." | "https://..."
```

### Componentes y Responsabilidades (Arquitectura Hexagonal):
- **Capa de Dominio (`domain`)**:
  - `Caprice.kt`: Atributo inmutable opcional `imageUrl: String = ""` y método `.setImageUrl(url: String)` en el `Builder`. Permanece 100% puro en Kotlin sin dependencias de Android ni Firebase.
  - `ImageStorageRepository.kt`: Puerto de salida con la función de suspensión:
    `suspend fun uploadCapriceImage(imageBytes: ByteArray, capriceId: String): Result<String>`
- **Capa de Aplicación (`application`)**:
  - `UploadCapriceImageUseCase.kt`: Coordina la subida invocando al puerto `ImageStorageRepository`.
- **Capa de Infraestructura (`infrastructure`)**:
  - `ImageCompressor.kt`: Utilidad de compresión en memoria. Escala la imagen proporcionalmente a una resolución máxima de 800 px y la comprime en formato `WebP` con calidad al 75%, reduciendo drásticamente el peso de 4-10 MB a ~40-60 KB en `Dispatchers.IO`.
  - `Base64ImageStorageRepository.kt`: Adaptador de coste cero que codifica los bytes WebP a un Data URI (`data:image/webp;base64,...`), apto para persistir directamente en Firestore (límite de 1 MB por documento) sin necesidad de tarjeta ni servicios de pago.
  - `FirebaseStorageImageRepository.kt`: Adaptador alternativo para subir el `ByteArray` a Firebase Storage (`caprices/{capriceId}.webp`) cuando se disponga de bucket activo en Google Cloud.
  - `ImageModelHelper.kt`: Parsea tanto URLs `https://...` como cadenas `data:image/...;base64,...` a `ByteArray` para que Coil lo renderice al instante sin latencia de red ni parpadeos (con caché en memoria `LruCache`).
  - `CapriceViewModel.kt` y `CapriceScreen.kt`: El usuario selecciona la imagen opcionalmente mediante `PickVisualMedia`, se visualiza en miniatura con opción de deselección (`✖`), y al pulsar "Publicar" se comprime en segundo plano y se guarda de forma síncrona antes de navegar.
  - `ActivePollScreen.kt`, `ResultScreen.kt` y `ProfileScreen.kt`: Renderizan la imagen del capricho utilizando `AsyncImage` de Coil mediante `ImageModelHelper.parseImageModel(imageUrl)` y `remember(imageUrl)`.
