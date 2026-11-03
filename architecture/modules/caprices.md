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

Para no saturar el almacenamiento ni incurrir en costes elevados en Firebase Storage o Cloudinary, las imágenes capturadas con el selector nativo (`Photo Picker`) se optimizan y comprimen localmente en memoria antes de ser subidas. El dominio almacena únicamente la URL pública de descarga.

```text
[ 📱 Móvil (Android/iOS) ]
       │
       ▼ (1. Usuario elige foto de la galería con Photo Picker)
[ Archivo original (4.5 MB) ]
       │
       ▼ (2. Compresión local en memoria)
[ Imagen optimizada WebP (~150 KB) ]
       │
       ▼ (3. Subida directa a Storage / API)
[ Servidor de Archivos (Firebase Storage / Cloudinary) ] ──> Devuelve URL pública ("https://...")
       │
       ▼ (4. Guardado en Firestore con usecase existente)
[ Firestore: caprices/{id} ]
       ├── question: "¿Me compro esto?"
       ├── type: "Compra"
       └── imageUrl: "https://..."   <-- Solo guardamos este enlace
```

### Componentes y Responsabilidades (Arquitectura Hexagonal):
- **Capa de Dominio (`domain`)**:
  - `Caprice.kt`: Atributo inmutable opcional `imageUrl: String = ""` y método `.setImageUrl(url: String)` en el `Builder`. Permanece 100% puro en Kotlin sin dependencias de Android ni Firebase.
  - `ImageStorageRepository.kt`: Puerto de salida con la función de suspensión:
    `suspend fun uploadCapriceImage(imageBytes: ByteArray, capriceId: String): Result<String>`
- **Capa de Aplicación (`application`)**:
  - `UploadCapriceImageUseCase.kt`: Coordina la subida invocando al puerto `ImageStorageRepository`.
- **Capa de Infraestructura (`infrastructure`)**:
  - `ImageCompressor.kt`: Utilidad de compresión en memoria. Escala la imagen proporcionalmente a una resolución máxima de 1080 px y la comprime en formato `WebP` con calidad al 80%, reduciendo drásticamente el peso de 4-10 MB a ~100-200 KB en `Dispatchers.IO`.
  - `FirebaseStorageImageRepository.kt`: Adaptador secundario que sube el `ByteArray` a Firebase Storage bajo la ruta `caprices/{capriceId}.webp` con metadatos `image/webp` y obtiene la URL pública de descarga `downloadUrl.toString()`.
  - `CapriceViewModel.kt` y `CapriceScreen.kt`: El usuario selecciona la imagen opcionalmente mediante `PickVisualMedia`, se visualiza en miniatura con opción de deselección (`✖`), y al pulsar "Publicar" se comprime en segundo plano y se sube antes de persistir el documento `Caprice` en Firestore.
  - `ActivePollScreen.kt` y `ResultScreen.kt`: Renderizan la imagen del capricho utilizando `AsyncImage` de Coil cuando `imageUrl` está presente.
