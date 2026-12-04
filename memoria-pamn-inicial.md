# Memoria — Trabajo Final PAMN: Caprichómetro

- **Aplicación:** Caprichómetro (Android en Kotlin + Jetpack Compose / iOS en Swift + SwiftUI)
- **Grupo:** `<Número de grupo>` *(sin incluir nombres de integrantes, según normativa de entrega)*
- **Repositorio GitHub:** `<URL del repositorio>`

---

## 1. Introducción y objetivos
Caprichómetro es una aplicación móvil nativa social orientada a ayudar a los usuarios a tomar decisiones rápidas sobre compras y planes cotidianos mediante encuestas de 5 minutos ("caprichos") con dos opciones (A/B), foto opcional, precio opcional, comentarios en tiempo real y veredicto final.

*(Ampliar con público objetivo y alcance final.)*

## 2. Análisis de requisitos
- **Requisitos funcionales:** registro/inicio de sesión (Email/Google, edad mínima 13 años), gestión de amistades y bloqueos bidireccionales, creación de caprichos en 7 categorías (`Compra`, `Plan`, `Ropa`, `Tecnología`, `Comida`, `Viajes`, `Otro`), feed `Amigos` y `General` (cercanos por celda aproximada), votación en vivo con rectificación dentro de los 5 minutos, comentarios en tiempo real, edición con 0 votos, eliminación y denuncia persistente.
- **Requisitos no funcionales:** arquitectura hexagonal desacoplada, funcionamiento offline parcial con cachés locales, accesibilidad WCAG AA (objetivos táctiles `≥ 48 dp`, TalkBack, contraste sRGB) y soporte bilingüe ES/EN.

*(Ver detalle completo en `product/requirements.md`.)*

## 3. Diseño de la interfaz y experiencia de usuario
- Navegación principal en 3 pestañas (`Inicio`, `Crear`, `Perfil`) con soporte edge-to-edge (`navigationBarsPadding()`).
- Auditoría de accesibilidad (`architecture/accessibility-audit-2026-11-29.md`) y verificación automática de contraste WCAG (`WcagContrastVerificationTest`).

*(Insertar aquí capturas de prototipos iniciales y pantallas finales de Android e iOS.)*

## 4. Arquitectura de la aplicación
- **Arquitectura Hexagonal (Puertos y Adaptadores):**
  - `domain/`: modelos puros, reglas de tiempo (`PollTiming`), validadores y puertos de repositorio.
  - `application/`: casos de uso puros en Kotlin (`SaveCapriceUseCase`, `CastVoteUseCase`, `UpdateCapriceUseCase`, `DeleteCapriceUseCase`, `ReportCapriceUseCase`, `CommentUseCases`, etc.).
  - `infrastructure/`: adaptadores Firebase (`Firestore*Repository`), `WorkManager`, `AlarmManager`, `LocationManager` y UI Jetpack Compose.
- Verificada automáticamente mediante `HexagonalBoundariesTest`.

*(Insertar diagrama de capas/componentes; ver `architecture/modules/hexagonal-architecture.md`.)*

## 5. Gestión y persistencia de datos
- **Remota:** Cloud Firestore (`users`, `usernames`, `friendships`, `userBlocks`, `caprices`, `votes`, `media`, `comments`, `reports`, `reportedCaprices`) con reglas de seguridad (`firebase/firestore.rules`) e índices compuestos (`firebase/firestore.indexes.json`).
- **Local:** `SharedPreferences` para historial de notificaciones y caché de caprichos denunciados, más caché en memoria con TTL.
- Ver `architecture/firebase-data-contract.md` y ADRs en `architecture/decisions/`.

## 6. Desarrollo e implementación
- **Asincronía:** Corrutinas Kotlin + `StateFlow` / `Flow` (`callbackFlow` para listeners en tiempo real de Firestore) y `WorkManager` (`BackgroundNotificationWorker`) para sincronización periódica en segundo plano.
- **Librerías y servicios:** Jetpack Compose, Material 3, Coil, Firebase Auth, Cloud Firestore, Google Credential Manager, AndroidX WorkManager.

*(Ver `architecture/services-and-libraries.md` e incluir fragmentos de código representativos.)*

## 7. Pruebas y validación
- **Tests unitarios JVM:** suite completa en verde (`HexagonalBoundariesTest`, `WcagContrastVerificationTest`, `CapriceLifecycleAndCommentsTest`, `ProfileCategoryTest`, etc.).
- **Tests instrumentados en dispositivo físico real (`Samsung Galaxy A53 5G — SM-A536B`, Android 16):** `ProfileAndAuthUiSmokeTest` (8/8), `ExampleInstrumentedTest` (1/1), `CapriceUiSmokeTest` (8/9).
- **Análisis estático:** `lintDebug` con `0` errores.

*(Ver `testing/test-plan.md` y añadir capturas de evidencias.)*

## 8. Proceso de desarrollo y gestión del proyecto
- Flujo Git basado en ramas (`feature/*` -> `develop` -> `main`), commits descriptivos y documentación compartida en submódulo `shared-docs`.

*(Ver `development/team-and-process.md` y `development/git-workflow.md`; añadir enlaces representativos.)*

## 9. Uso de herramientas de IA generativa
- Declaración de uso, finalidad, partes afectadas y proceso de revisión y verificación mediante compilación, tests y pruebas en dispositivo real.

*(Ver `development/ai-usage-log.md`; añadir 2–3 ejemplos concretos de prompts y resultados.)*

## 10. Conclusiones y trabajo futuro
- **Logros:** aplicación funcional multiplataforma (Android e iOS) con paridad completa, arquitectura limpia, persistencia en Firestore y pruebas verificadas.
- **Limitaciones y mejoras futuras:** notificaciones push instantáneas con la app cerrada mediante FCM + Cloud Functions (actualmente limitadas por el plan Spark de Firebase a `WorkManager` cada 15 min).

---
*Relación de fuentes consultadas: documentación oficial de Android Developers (Jetpack Compose, WorkManager), Firebase Firestore y guías WCAG 2.1.*
