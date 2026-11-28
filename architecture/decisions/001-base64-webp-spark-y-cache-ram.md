# ADR-001: Imágenes WebP en Base64 (plan Spark 0 €) y caché RAM acotada

- **Estado:** Vigente (diseñada como decisión reversible mediante Arquitectura Hexagonal)
- **Fecha:** 2026-11-15

## Contexto

Caprichómetro admite fotos opcionales en los caprichos y foto de perfil (`photoUrl`). El proyecto se desarrolla sin presupuesto de infraestructura ni backend dedicado, sobre el plan gratuito **Firebase Spark** compatible de forma idéntica entre los clientes Android e iOS.

## Decisión

1. **Compresión previa en cliente a WebP:**
   - Fotos de capricho: se parte de un máximo de `800 px`; iOS intenta calidades `75/55/40/25` hasta llegar a `550 KB` y, si no basta, reintenta con `400 px`/calidad `40`. Si sigue superando el límite, no guarda la imagen. Android aplica su compresión adaptativa con el mismo objetivo de tamaño.
   - Foto de perfil: redimensionado a `300 px` y calidad `75`.
2. **Persistencia como Data URI (`data:image/webp;base64,...`) dentro de Firestore:**
   - La foto de perfil se guarda en `users/{uid}.photoUrl`. La foto nueva de capricho se guarda en el documento `caprices/{id}/media/image` (`imageUrl`, `userId`, `createdAt`); el documento padre solo recibe `hasImage: true`. El Data URI es el formato del valor de imagen, no una cadena añadida al padre para las publicaciones nuevas. iOS además rechaza un Data URI de capricho de más de `900.000` caracteres.
3. **Caché RAM controlada en UI (Android):**
   - `ImageModelHelper` decodifica una vez por entrada usando `BoundedImageByteCache`, acotada estrictamente a **`4 MiB`** totales (y excluyendo entradas sueltas `> 1 MiB`), vaciándose al cerrar sesión (`ViewModelFactory.invalidateSessionCaches()`).

## Alternativas descartadas en esta fase

- **Firebase Cloud Storage (plan Blaze):** requiere activar facturación/plan Blaze y gestionar reglas y borrado sincronizado de ficheros binarios al eliminar caprichos o cuentas.

## Consecuencias y revisión futura

- **Ventajas:** coste **0 €**, despliegue inmediato en Spark, compatibilidad binaria directa entre Android e iOS y eliminación automática de la foto al borrar el documento del capricho.
- **Límites:** cada documento Firestore tiene un máximo de 1 MiB. Las imágenes de capricho viven en el documento de la subcolección `media/image` y se cargan bajo demanda; los clientes siguen leyendo el antiguo `caprices/{id}.imageUrl` como compatibilidad. Borrar un capricho no elimina automáticamente sus subcolecciones: el flujo de borrado de cuenta debe borrar también `media/image`.
- **Cómo migrar sin reescribir la app:** gracias al puerto `ImageStorageRepository`, `Base64ImageStorageRepository` puede sustituirse por `FirebaseStorageImageRepository` (ya esbozado en `infrastructure/data/`) tocando únicamente la inyección en `ViewModelFactory` y las tareas de limpieza en servidor.

> Referencias: [caprices.md](../modules/caprices.md) · [firebase-data-contract.md](../firebase-data-contract.md)
