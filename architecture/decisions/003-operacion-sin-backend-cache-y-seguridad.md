# ADR-003: Operación sin servidor propio — carga *cache-first*, listener unificado y App Check

- **Estado:** Vigente (con hoja de ruta definida para escalado y reglas)
- **Fecha:** 2026-11-15

## Contexto

Caprichómetro funciona íntegramente con clientes nativos (Kotlin/Compose y Swift/SwiftUI) contra Firebase Auth y Cloud Firestore, sin Cloud Functions ni backend propio. Esto exige reducir la latencia percibida al arrancar, controlar lecturas Firestore, garantizar integridad básica de votos y asegurar el borrado de cuentas.

## Decisión

1. **Arranque *cache-first* y entrega progresiva (`5 -> 10`) en Android:**
   - `MainActivity` prioriza la carga del feed inicial antes de abrir escuchas secundarias (`startup gate`).
   - `GetFriendsCapricesUseCase` y `GetNearbyCapricesUseCase` emiten primero desde `Source.CACHE` (primeros `5` ítems inmediatos y resto de la página de `10` de `5` en `5`), posponen la hidratación de páginas posteriores a `observeNextPage` y usan caché TTL (`60 s`) con `Mutex` en `FirestoreUserProfileRepository`.
2. **Un único listener en vivo por amigo (`ObserveFriendCapricesUseCase.observeAllUpdates`):**
   - `FirestoreCapriceObservationRepository` observa altas (`ADDED`) y decisiones finales (`MODIFIED`) en una sola escucha por `friendUserId`, reduciendo a la mitad los listeners activos.
3. **Integridad en cliente + App Check + Transacciones:**
   - `AppCheckInstaller` configura los proveedores de Firebase App Check (la exigencia se desactivó durante el desarrollo) (`Debug` en desarrollo / `Play Integrity` en `release`), combinado con `isMinifyEnabled = true` + `isShrinkResources = true` (R8).
   - `FirestoreVoteRepository.castVote` ejecuta `db.runTransaction` (existencia, no-autor, audiencia/General, plazo de 5 min, idempotencia por `votes/{voterId}`, amistad y bloqueos bidireccionales), y `DeleteAccountUseCase` valida sesión reciente antes de borrar colecciones paso a paso.

## Alternativas descartadas en esta fase

- **Índices compuestos por cada consulta combinada + Cloud Functions para notificaciones push (FCM) y borrado en cascada:** obligarían a mantener backend Node/TypeScript y plan Blaze antes de validar el producto.

## Consecuencias y revisión futura (pendientes antes de producción masiva)

- **Ventajas:** arranque rápido desde caché local, menor consumo de lecturas/listeners en Spark y una arquitectura respaldada por suites automatizadas JUnit y XCTest. El recuento de pruebas cambia con el desarrollo y se registra en la memoria de entrega.
- **Límites y deuda conocida:**
  - El filtrado de `visibleToUserIds` y la lectura sin índices compuestos descargan historial por `userId` o publicaciones públicas `nearbyCell` antes de recortar localmente; al crecer el volumen hará falta paginación por cursores/ventanas temporales e índices compuestos.
  - Sigue pendiente endurecer y auditar en Firebase Console las reglas de Firestore para confidencialidad estricta de `visibleToUserIds`, `userBlocks` y votos de no amigos sobre `nearbyCell`, así como valorar FCM/Cloud Functions para push con la app cerrada.

> Referencias: [hexagonal-architecture.md](../modules/hexagonal-architecture.md) · [firebase-data-contract.md](../firebase-data-contract.md)
