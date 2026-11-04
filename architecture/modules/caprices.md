# Creación y Ciclo de Caprichos — Caprichómetro

Este documento describe la validación desacoplada, la construcción inmutable, la persistencia de las dudas de votación y la consulta del feed social de amigos en Caprichómetro.

---

## 1. Esquemas de Flujo

### 1.1 Flujo de Creación y Publicación de una Duda

```text
┌────────────────────────────────────────────────────────┐
│ CapriceScreen (Vista del formulario)                   │
│ - El usuario introduce pregunta, opciones A/B y foto   │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼ (Cadena de validadores)
┌────────────────────────────────────────────────────────┐
│ Chain of Responsibility:                               │
│ 1. NotBlankValidator        (Verifica textos no vacíos)│
│ 2. MinLengthValidator       (Exige al menos 6 caract.) │
│ 3. DifferentOptionsValidator(Evita que A y B sean igual)
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼ (Validación superada)
┌────────────────────────────────────────────────────────┐
│ Caprice.Builder (Patrón Creacional)                    │
│ - Ensambla la entidad Caprice garantizando invariantes │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│ SaveCapriceUseCase (Caso de uso en 'application')      │
│ - Asigna fecha en milisegundos y coordina el guardado  │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│ FirestoreCapriceRepository (Adaptador en 'infrastructure)
│ - Escribe en Firestore: users/{userId}/caprices        │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼ (Navegación inmediata)
┌────────────────────────────────────────────────────────┐
│ ActivePollScreen (Pantalla de votación activa)         │
│ - Cuenta atrás de 5 min y notificación local al autor  │
└────────────────────────────────────────────────────────┘
```

---

### 1.2 Flujo del Feed Social de Inicio (Dudas de Amigos)

```text
┌────────────────────────────────────────────────────────────────────────────┐
│ HomeScreen (Pantalla de Inicio)                                            │
│ - Se abre al pulsar el icono de casa.                                      │
│ - Ticker cada 60s: recalcula "Ahora/Xm/Xh" e insignias "Activa"/"Cerrada"  │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │
                                      ▼ (Al entrar o pulsar 'Actualizar')
┌────────────────────────────────────────────────────────────────────────────┐
│ CapriceViewModel.loadFriendsFeed()                                         │
│ - Activa el estado: isFeedLoading = true (muestra indicador de carga)      │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │
                                      ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ GetFriendsCapricesUseCase (Caso de uso en 'application')                   │
│ 1. Consulta GetAcceptedFriendsUseCase (obtiene amigos confirmados, sin blq)│
│ 2. Consulta en paralelo (async/awaitAll) capriceRepository.getCaprices()   │
│ 3. Une cada Caprice con su autor (CapriceFeedItem)                         │
│ 4. Ordena por fecha descendente y conserva los 20 caprichos más recientes  │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │
                                      ▼ (Retorna List<CapriceFeedItem>)
┌────────────────────────────────────────────────────────────────────────────┐
│ CapriceViewModel actualiza CapriceState                                    │
│ - isFeedLoading = false                                                    │
│ - feedItems = [CapriceFeedItem(caprice, autor), ...]                       │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │
                                      ▼ (La vista se redibuja automáticamente)
┌────────────────────────────────────────────────────────────────────────────┐
│ HomeScreen dibuja la lista (LazyColumn)                                    │
│ - CapriceFeedCard: Avatar pastel, @username, foto WebP, opciones A y B     │
│                                                                            │
│ [ Al pulsar una tarjeta ] ──────────────────────────────────────────────┐  │
└─────────────────────────────────────────────────────────────────────────┼──┘
                                                                          │
                                                                          ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ ActivePollScreen(caprice, authorUsername)                                  │
│ - Muestra cabecera "Duda de @amigo" y opciones A y B                       │
│ - Cuenta atrás sincronizada con la fecha original del amigo                │
│ - No programa notificaciones locales de autor en el móvil del visitante   │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Patrones de Diseño Aplicados

1. **Chain of Responsibility (`Validator<T>`):** Cada validador comprueba una regla concreta (`NotBlankValidator` verifica presencia $\to$ `MinLengthValidator` longitud mínima $\to$ `DifferentOptionsValidator` que ambas opciones difieran) y delega al siguiente elemento de la cadena.
2. **Builder (`Caprice.Builder`):** Construye la entidad inmutable `Caprice` garantizando que todos los invariantes (pregunta no vacía, dos opciones obligatorias) se satisfacen antes de instanciarla.
3. **MVI / UDF (Unidirectional Data Flow con `StateFlow`):** La vista solo observa un objeto inmutable de estado (`CapriceState`). Al realizar una acción (`loadFriendsFeed()`), el ViewModel emite un nuevo estado inmutable con flags como `isFeedLoading = true`, provocando que la UI dibuje reactivamente el indicador adecuado.

---

## 3. Implementación Compartida (Android e iOS)

Ambas plataformas comparten la misma estructura de datos en Firestore y la misma lógica de negocio:

### Lectura y feed de amigos
- `CapriceRepository.getCaprices(userID, limit)` y `GetCapricesUseCase` consultan por `userId`, con `timestamp` descendente y un límite.
- `GetFriendsCapricesUseCase` reutiliza el caso de uso de amistades para obtener amigos aceptados y no bloqueados. Consulta hasta 20 caprichos por amigo en paralelo, combina las listas y conserva los 20 más recientes en total.
- `CapriceFeedItem` une cada capricho con el perfil del autor (`UserProfile`).
- `HomeScreen` (Android) / `CapriceFeedView` (iOS): Muestra el `@username`, tipo (*Compra/Plan*), pregunta, foto y opciones, con estado vacío, reintento y actualización manual.
- Las tarjetas del feed muestran la insignia «Activa» o «Cerrada» comparando la fecha actual con el tiempo límite (5 minutos).
- Al pulsar una tarjeta, abre `ActivePollScreen` / `ActivePollView` pasando el capricho y el nombre de usuario del amigo.
- La antigüedad (`Ahora`, `Xm`, `Xh`, `Xd`) y el distintivo se recalculan localmente cada 60 segundos sin realizar peticiones adicionales a Firestore.

---

## 4. Subida y Optimización de Imágenes

Para no saturar el almacenamiento ni incurrir en costes obligatorios con tarjeta de crédito en Firebase Storage (plan Blaze), las imágenes capturadas con el selector nativo (`Photo Picker`) se optimizan y comprimen localmente en memoria a formato WebP (~40-60 KB). El almacenamiento soporta tanto Data URIs Base64 directos (0€ / Spark) como URLs públicas de Cloud Storage / Cloudinary.

```text
┌────────────────────────────────────────────────────────┐
│ 📱 Dispositivo (Android / iOS)                         │
│ - Usuario selecciona foto de la galería o de la cámara │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼ (Archivo original: 4 - 10 MB)
┌────────────────────────────────────────────────────────┐
│ ImageCompressor / CapriceImageProcessor                │
│ - Escala a resolución máxima de 800 px                 │
│ - Comprime en memoria a formato WebP al 75% calidad    │
│ - Peso resultante: ~40 - 60 KB                         │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│ Adaptador: Base64ImageStorageRepository                │
│ - Convierte a Data URI: data:image/webp;base64,...     │
│ - Coste: 0€ (Sin tarjeta de crédito / plan Spark)      │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│ Firestore: users/{userId}/caprices/{capriceId}         │
│ - Campo: imageUrl = "data:image/webp;base64,..."       │
└────────────────────────────────────────────────────────┘
```

### Componentes y Responsabilidades (Arquitectura Hexagonal):
- **Capa de Dominio (`domain`)**:
  - `Caprice.kt`: Atributo inmutable opcional `imageUrl: String = ""` y método `.setImageUrl(url: String)` en el `Builder`. Permanece 100% puro en Kotlin sin dependencias de Android ni Firebase.
  - `CapriceFeedItem.kt`: Modelo que une `Caprice` con `UserProfile` para enriquecer la tarjeta del feed con datos del autor.
  - `ImageStorageRepository.kt`: Puerto de salida con la función de suspensión:
    `suspend fun uploadCapriceImage(imageBytes: ByteArray, capriceId: String): Result<String>`
- **Capa de Aplicación (`application`)**:
  - `UploadCapriceImageUseCase.kt`: Coordina la subida invocando al puerto `ImageStorageRepository`.
  - `GetFriendsCapricesUseCase.kt`: Obtiene y combina las dudas de los amigos para el feed social.
- **Capa de Infraestructura (`infrastructure`)**:
  - `ImageCompressor.kt`: Utilidad de compresión en memoria (800 px, WebP 75%).
  - `Base64ImageStorageRepository.kt`: Adaptador de coste cero que codifica los bytes WebP a Data URI (`data:image/webp;base64,...`).
  - `ImageModelHelper.kt`: Caché `LruCache` en memoria que parsea Data URIs a `ByteArray` para eliminar cualquier parpadeo de imagen durante recomposiciones.
  - `HomeScreen.kt`: Vista en Compose que dibuja el feed de dudas de amigos con recálculo temporal en tiempo real.
  - `ActivePollScreen.kt`: Pantalla de votación adaptada para aceptar `authorUsername` en dudas de amigos.
