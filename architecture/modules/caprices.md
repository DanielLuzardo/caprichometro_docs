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

## 3. Subida y Optimización de Imágenes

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
  - `ImageModelHelper.kt`: Parsea tanto URLs `https://...` como cadenas `data:image/...;base64,...` a `ByteArray` para que Coil lo renderice al instante sin latencia de red.
  - `CapriceViewModel.kt` y `CapriceScreen.kt`: El usuario selecciona la imagen opcionalmente mediante `PickVisualMedia`, se visualiza en miniatura con opción de deselección (`✖`), y al pulsar "Publicar" se comprime en segundo plano y se guarda de forma síncrona antes de navegar.
  - `ActivePollScreen.kt`, `ResultScreen.kt` y `ProfileScreen.kt`: Renderizan la imagen del capricho utilizando `AsyncImage` de Coil mediante `ImageModelHelper.parseImageModel(imageUrl)`.
