# ADR-002: Privacidad de ubicación mediante celdas de `0,05°` (`nearbyCell` / `locationCell`)

- **Estado:** Vigente
- **Fecha:** 2026-11-15

## Contexto

Los usuarios necesitan ver la distancia aproximada en el feed público (**General** / **Para ti**) y también entre conocidos en **Amigos**, además de mostrar una zona orientativa en el detalle (`CapriceLocationPill`), sin exponer coordenadas GPS exactas en la base de datos ni abrir caprichos privados a desconocidos.

## Decisión

1. **Cuadrícula compartida interoperable (`NearbyCellGrid`):**
   - Nunca se guardan ni consultan `latitude`/`longitude` exactas. La ubicación se discretiza en celdas aproximadas de `0,05°` con formato `v1_<latIdx>_<lonIdx>`.
2. **Separación estricta entre visibilidad pública y distancia privada:**
   - **`nearbyCell` (`caprices/{id}`):** solo se escribe si el usuario activa expresamente el interruptor optativo **«Mostrar también en General»**. Habilita descubrimiento y voto público.
   - **`locationCell` (`caprices/{id}` y `users/{uid}`):** permite calcular distancias dentro de **Amigos** (incluido respaldo para caprichos históricos sin `locationCell` propio) **sin** hacer público el capricho ni aparecer en la consulta `whereNotEqualTo("nearbyCell", "")`.
3. **Permiso mínimo en dispositivo:**
   - Android declara únicamente `ACCESS_COARSE_LOCATION` (`AndroidManifest.xml`) y solicita el permiso de forma no bloqueante, reutilizando una caché de 10 minutos (`AndroidLocationRepository`) y mostrando zona aproximada por `Geocoder` (`GetApproximatePlaceNameUseCase`).
   - Ambos feeds dividen en UI un bloque inicial `< 50 km` (sin cabecera) y otro bloque `Caprichos más lejanos > 50 km` (`CapriceFeedSections`).

## Alternativas descartadas en esta fase

- **Guardar coordenadas GPS exactas (`GeoPoint`):** riesgo de privacidad innecesario para una app social sin requisitos de navegación giro a giro.
- **Consultas geoespaciales externas / Geohashes con backend propio:** añaden dependencias o infraestructura innecesaria frente al tamaño actual del proyecto.

## Consecuencias y revisión futura

- **Ventajas:** protección efectiva de la localización exacta, compatibilidad total de distancia Haversine entre Android e iOS usando el centro de celda, y aislamiento claro entre dudas privadas y públicas.
- **Límites:** la precisión de distancia es orientativa (escala de unos kilómetros) y obtener `General` recorre publicaciones con `nearbyCell` ordenando en memoria.

> Referencias: [caprices.md](../modules/caprices.md#11-feed-público-opcional-para-ti-por-cercanía--15-de-noviembre-de-2026) · [firebase-data-contract.md](../firebase-data-contract.md)
