# Arquitectura — Caprichómetro

Este directorio reúne las especificaciones técnicas, contratos y diseños modulares de la aplicación para Android e iOS.

---

## Contenido

* [**Contrato de Firebase**](firebase-data-contract.md): Estructura de colecciones Firestore, esquemas de documentos, diferencias entre clientes y estados.
* [**Módulos de Arquitectura**](modules/):
  * [**Arquitectura Hexagonal (Ports & Adapters)**](modules/hexagonal-architecture.md): Diagrama de capas, regla de dependencia, catálogo de patrones, DI manual y verificación.
  * [**Gestión de Usuarios, Amigos y Perfil**](modules/users-and-profile.md): Autenticación (email/Google + App Check), `@username` único, solicitudes/bloqueos, tarjeta VIP e interfaz de perfil.
  * [**Creación, Fotos WebP y Feeds de Caprichos**](modules/caprices.md): Validaciones (`Chain of Responsibility`), `Builder`, compresión WebP, audiencia selectiva y feeds *Amigos* / *General* (`< 50 km` / `> 50 km`, carga *cache-first* 5 en 5 y paginación 20 en 20).
  * [**Votaciones en Tiempo Real y Veredicto (`voting`)**](modules/voting.md): Transacciones idempotentes, `PollState`, `StandardVerdictStrategy`, votos públicos, `CapriceLocationPill` y decisión final con rectificación.
  * [**Temporizador y Notificaciones**](modules/notifications.md): Reglas `PollTiming` (5 min), `AlarmManager` / `UserNotifications`, escucha unificada en vivo por amigo y deep-link por `capriceId`.
* [**Mediciones de Rendimiento en iOS (10 nov 2026)**](ios-performance-measurements-2026-11-10.md): Tiempos de referencia medidos en iPhone físico antes de las optimizaciones de carga.
* [**Estudio de Arquitectura y Mejoras de Sistema Android (26 nov 2026)**](android-reorganization-and-system-study-2026-11-26.md): Radiografía actual, plan por fases de reorganización interna sin romper iOS y mejoras de sistema en Spark/Blaze.
* [**Decisiones Técnicas (ADRs)**](decisions/README.md): Registro inicial de decisiones arquitectónicas (*Base64/Spark*, *celdas de privacidad 0,05°*, *cache-first y seguridad sin backend*).
