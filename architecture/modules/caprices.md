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

- `Caprice` es un `struct` inmutable, `Identifiable` y `Hashable`, con ID del documento, propietario, tipo, pregunta, dos respuestas y fecha en milisegundos.
- `expirationTimestamp` calcula `timestamp + 300_000`; no es un campo guardado. Los campos persistidos están en el [contrato de Firebase](../firebase-data-contract.md).
- `CreateCapriceViewModel` recorta espacios exteriores, exige una pregunta de seis caracteres como mínimo y dos opciones no vacías. Impide opciones iguales ignorando mayúsculas y espacios exteriores, muestra el aviso y desactiva el botón.
- Estas validaciones están en el ViewModel. iOS todavía no incorpora la cadena de validadores ni el Builder del apartado Android.

### Guardado y pantalla activa

1. `CreateCapriceView` recoge los datos y el ViewModel obtiene el UID de la sesión.
2. `SaveCapriceUseCase` genera el `timestamp` y pide guardar a `CapriceRepository`.
3. `FirestoreCapriceRepository` guarda los seis campos actuales y devuelve el ID automático del documento.
4. El caso de uso devuelve un `Caprice` completo con ese ID y el mismo `timestamp`.
5. El ViewModel asigna `createdCaprice`, limpia el formulario y la vista abre `ActivePollView` mediante `navigationDestination(item:)`.
6. La pantalla muestra pregunta, dos opciones y una cuenta atrás actualizada cada segundo desde la fecha de cierre. No reinicia el plazo al crear la vista. En cero muestra «Votación cerrada» y `00:00`.
7. Después del guardado, el ViewModel coordina los [avisos locales](notifications.md) con un manejo de errores separado.

### Lectura y feed de amigos

- `CapriceRepository.getCaprices(userID:limit:)` y `GetCapricesUseCase` consultan por `userId`, con `timestamp` descendente y un límite.
- `GetFriendsCapricesUseCase` reutiliza el cargador de amistades para obtener amigos aceptados y no bloqueados. Consulta hasta 20 caprichos por amigo, combina las listas y conserva los 20 más recientes en total.
- `CapriceFeedItem` une cada capricho con el perfil del autor. `CapriceFeedViewModel` gestiona carga, error, cancelación y resultados correspondientes a la sesión actual.
- `LoggedInView` contiene Inicio y Crear. Inicio muestra el `@username`, tipo, pregunta y opciones, con estado vacío, reintento y actualización manual. Los caprichos se cargan al entrar mediante `.task`; no hay escucha en tiempo real del feed.
- Las tarjetas del feed son enlaces al detalle y muestran «Activa» o «Cerrada» comparando la fecha con `expirationTimestamp`. `ActivePollView` recibe el capricho y el nombre del autor; muestra el `@username` y conserva la fecha original para la cuenta atrás o el estado cerrado.
- La antigüedad y el estado de la tarjeta se recalculan cada 60 segundos. La antigüedad se expresa como «Ahora», minutos, horas o días. Esta actualización visual no consulta Firestore; la cuenta atrás del detalle sigue actualizándose cada segundo.

### Límites actuales

- Las opciones son texto: todavía no se guardan votos ni se calculan resultados.
- El cierre mostrado se deriva del tiempo; no escribe un estado nuevo en Firestore.
- No hay fotos, pantalla de perfil ni historial propio. Tampoco se restaura automáticamente el capricho activo al iniciar de nuevo la app.
- El usuario confirmó el flujo de publicación a pantalla activa. La app compiló para iOS Simulator arm64 con SDK 27.2; las pruebas de estos avances no se han ejecutado.

La navegación del feed compiló el 3 de noviembre de 2026 para iOS Simulator arm64 con SDK 27.2. Se añadió una preview de un capricho cerrado de un amigo; la interacción al pulsar tarjetas y volver al feed todavía requiere comprobación manual.

---

## 4. Subida y Optimización de Imágenes

Este apartado recoge el flujo documentado para Android y sirve de referencia de compatibilidad. La selección, compresión, almacenamiento y visualización de fotos siguen pendientes en iOS.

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
