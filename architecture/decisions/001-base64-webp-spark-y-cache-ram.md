# ADR-001: Imágenes WebP en Base64 (plan Spark 0 €) y caché RAM acotada

- **Estado:** Vigente (diseñada como decisión reversible mediante Arquitectura Hexagonal)
- **Fecha:** 2026-11-15

## Contexto

Caprichómetro admite fotos opcionales en los caprichos y foto de perfil (`photoUrl`). El proyecto se desarrolla sin presupuesto de infraestructura ni backend dedicado, sobre el plan gratuito **Firebase Spark** compatible de forma idéntica entre los clientes Android e iOS.

## Decisión

1. **Compresión previa en cliente a WebP:**
   - Fotos de capricho: redimensionado máximo a `800 px` y calidad `75` (`ImageCompressor.compressUriToWebP` en Android / `CapriceImageProcessor` en iOS).
   - Foto de perfil: redimensionado a `300 px` y calidad `75`.
2. **Persistencia como Data URI (`data:image/webp;base64,...`) dentro de Firestore:**
   - Cada imagen se guarda junto con su documento (`caprices/{id}.imageUrl` o `users/{uid}.photoUrl`) mediante `Base64ImageStorageRepository`.
3. **Caché RAM controlada en UI (Android):**
   - `ImageModelHelper` decodifica una vez por entrada usando `BoundedImageByteCache`, acotada estrictamente a **`4 MiB`** totales (y excluyendo entradas sueltas `> 1 MiB`), vaciándose al cerrar sesión (`ViewModelFactory.invalidateSessionCaches()`).

## Alternativas descartadas en esta fase

- **Firebase Cloud Storage (plan Blaze):** requiere activar facturación/plan Blaze y gestionar reglas y borrado sincronizado de ficheros binarios al eliminar caprichos o cuentas.

## Consecuencias y revisión futura

- **Ventajas:** coste **0 €**, despliegue inmediato en Spark, compatibilidad binaria directa entre Android e iOS y eliminación automática de la foto al borrar el documento del capricho.
- **Límites:** cada documento Firestore tiene un máximo de 1 MiB y la lectura del feed descarga las cadenas Base64 embebidas junto al texto.
- **Cómo migrar sin reescribir la app:** gracias al puerto `ImageStorageRepository`, `Base64ImageStorageRepository` puede sustituirse por `FirebaseStorageImageRepository` (ya esbozado en `infrastructure/data/`) tocando únicamente la inyección en `ViewModelFactory` y las tareas de limpieza en servidor.

> Referencias: [caprices.md](../modules/caprices.md) · [firebase-data-contract.md](../firebase-data-contract.md)
