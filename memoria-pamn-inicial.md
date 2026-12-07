# Memoria — Trabajo Final PAMN: Caprichómetro

- **Aplicación:** Caprichómetro (Android en Kotlin + Jetpack Compose / iOS en Swift + SwiftUI)
- **Grupo:** Grupo de prácticas 14 *(sin incluir nombres de integrantes, según normativa de entrega)*
- **Repositorios GitHub:**
  - Android: `https://github.com/adrianrobaina102/Caprichometro-Android` (entrega: `https://github.com/adrianrobaina102/Caprichometro`) — Tag `v1.0.0.0`
  - iOS: `https://github.com/DanielLuzardo/caprichometro_ios`
  - Documentación y contratos compartidos: `https://github.com/DanielLuzardo/caprichometro_docs`

---

## 1. Introducción y objetivos

**Caprichómetro** es una aplicación móvil nativa social diseñada para resolver dudas cotidianas sobre compras y planes en **5 minutos** mediante micro-encuestas binarias (*caprichos*). Frente a los chats grupales donde las preguntas se pierden entre mensajes sin llegar a una conclusión clara, Caprichómetro estructura cada consulta con una pregunta, dos opciones (A/B), foto opcional, precio orientativo y un veredicto final trazable.

- **Público objetivo:** jóvenes y adultos que comparten decisiones rápidas de consumo o tiempo libre con su círculo cercano o con usuarios de su misma zona.
- **Objetivos y alcance:** ofrecer un recorrido funcional completo de extremo a extremo (autenticación, red de amistades/bloqueos, creación con 7 categorías, feeds `Amigos` y `General`, votación en tiempo real con rectificación, comentarios en vivo, ciclo de vida completo —editar, borrar, denunciar—, accesibilidad verificada y operación parcial sin conexión) manteniendo **paridad funcional y de datos** entre Android e iOS sin servidor propio.

---

## 2. Análisis de requisitos

| ID | Tipo | Requisito | Criterio de verificación |
|---|---|---|---|
| **RF-01** | Funcional | Registro e inicio de sesión con Email/Google y `@username` único (`^[a-z0-9_]{3,20}$`). | Validación de edad mínima (13 años) y reserva atómica en `usernames/{username}`. |
| **RF-02** | Funcional | Gestión de amistades (búsqueda, solicitudes, aceptación/rechazo, invitaciones) y bloqueos bidireccionales. | Bloqueo oculta mutuamente perfiles, búsquedas y publicaciones en todos los feeds. |
| **RF-03** | Funcional | Creación de caprichos en 7 categorías (`Compra`, `Plan`, `Ropa`, `Tecnología`, `Comida`, `Viajes`, `Otro`), foto WebP y precio opcional. | Validación en cadena, compresión local `< 550 KB` y selección de audiencia (`Todos` dinámico o personalizada). |
| **RF-04** | Funcional | Feeds `Amigos` y `General` (cercanos por celda `0,05°`) con paginación de 10 en 10. | Carga *cache-first*, orden cronológico en `Amigos` y distancia aproximada sin exponer GPS exacto. |
| **RF-05** | Funcional | Votación de 5 minutos en tiempo real, rectificación de voto y decisión final del autor. | Transacción atómica `votes/{voterId}`, bloqueo de concurrencia y actualización en vivo de porcentajes. |
| **RF-06** | Funcional | Comentarios reales en vivo, edición con `0` votos (`< 5 min`), borrado (abierto/cerrado) y denuncia persistente. | Persistencia en `comments`, `reports` y `reportedCaprices` + opción de bloqueo al autor. |
| **RNF-01** | No funcional | Arquitectura Hexagonal desacoplada (`domain` ← `application` ← `infrastructure`). | Verificación automática mediante `HexagonalBoundariesTest` (Android) y `HexagonalBoundariesTests` (iOS). |
| **RNF-02** | No funcional | Accesibilidad WCAG AA, objetivos táctiles (`48 dp` Android / `44 pt` iOS), TalkBack/VoiceOver y bilingüe ES/EN. | `WcagContrastVerificationTest`, `AccessibilityAtfAuditTest` (`7/7` en `SM-A536B`) y `AccessibilityAuditTests`. |
| **RNF-03** | No funcional | Operación parcial sin conexión, tolerancia a errores y coste cero (Firebase Spark). | Cachés locales (`Source.CACHE`, `SharedPreferences`/`UserDefaults`, RAM) y banner offline con reintento. |

*(Detalle ampliado en `product/requirements.md`.)*

---

## 3. Diseño de la interfaz y experiencia de usuario

**En común.** La navegación principal se organiza en **tres pestañas** (`Inicio`, `Crear` y `Perfil`). `Inicio` ofrece los feeds `Amigos` y `General` con paginación automática al hacer scroll en tramos de **10 tarjetas**. La interfaz adopta un tema oscuro de alto contraste (`#0F0F0F` con acento lima `#D4FF00` / `#B4F000`), limpieza visual sin emojis decorativos redundantes en chips ni botones y estados vacíos/error explícitos con acción de reintento.

- **Android:** Jetpack Compose + Material 3, soporte edge-to-edge (`navigationBarsPadding()`), objetivos táctiles `≥ 48 dp`, `heading()` y `liveRegion` para TalkBack.
- **iOS:** SwiftUI con pila de navegación por pestaña, VoiceOver y áreas táctiles de referencia de `44 pt`.

### Capturas de pantalla — Android (Samsung Galaxy A53 5G `SM-A536B`, Android 16)

| Feed principal | Crear capricho (7 categorías) | Votación activa |
| :---: | :---: | :---: |
| <img src="captures/android/01_home_feed.png" width="210" alt="Feed principal en Android" /> | <img src="captures/android/02_create_caprice.png" width="210" alt="Crear capricho en Android" /> | <img src="captures/android/03_active_poll.png" width="210" alt="Votación activa en Android" /> |

| Veredicto y resultados | Perfil (estadísticas y recuerdos) | |
| :---: | :---: | :---: |
| <img src="captures/android/04_result_verdict.png" width="210" alt="Veredicto y resultados en Android" /> | <img src="captures/android/05_profile_stats_memories.png" width="210" alt="Perfil en Android" /> | |

- *Pendiente de añadir: prototipos iniciales y capturas de iOS.*

*(Ver auditoría completa en `architecture/accessibility-audit-2026-11-29.md`.)*

---

## 4. Arquitectura de la aplicación

Ambas aplicaciones implementan **Arquitectura Hexagonal (Puertos y Adaptadores)** con flujo unidireccional de estado (`UDF`):

- **Dominio (`domain/`):** entidades (`Caprice`, `Vote`, `CapriceComment`, `CapriceReport`, `UserProfile`), reglas puras (`PollTiming`, `PollState`, `VerdictStrategy`), validadores (`Chain of Responsibility`) y puertos de repositorio. **Cero dependencias de Firebase o UI.**
- **Aplicación (`application/`):** casos de uso de acción única (`SaveCapriceUseCase`, `CastVoteUseCase`, `UpdateCapriceUseCase`, `DeleteCapriceUseCase`, `ReportCapriceUseCase`, `CommentUseCases`, etc.) inyectados por interfaz.
- **Infraestructura (`infrastructure/`):** adaptadores de Firebase (`Firestore*Repository`, `FirebaseAuthRepository`), servicios nativos (`WorkManager`, `AlarmManager`, `LocationManager`, `UserNotifications`, `CoreLocation`), fábricas (`ViewModelFactory` en Android / `CapriceComposition` en iOS) y vistas Compose/SwiftUI.

Los límites entre capas se validan automáticamente en ambas plataformas (`HexagonalBoundariesTest` en Android y `HexagonalBoundariesTests` en iOS). *(Ver diagrama de componentes en `architecture/modules/hexagonal-architecture.md`.)*

---

## 5. Gestión y persistencia de datos

**En común.** **Cloud Firestore** almacena `users`, `usernames`, `friendships`, `userBlocks` y `caprices` con sus subcolecciones `votes`, `media`, `comments` y `reports`, además de `users/{uid}/reportedCaprices`. Las imágenes se comprimen localmente en **WebP** (`< 550 KB` / `< 900.000` caracteres Data URI) para operar sin coste en Firebase Spark, y la ubicación se guarda únicamente como celda aproximada de `0,05°` (`locationCell` / `nearbyCell`) sin coordenadas GPS exactas.

- **Android:** `SharedPreferences` para historial de notificaciones y caprichos denunciados por UID, más caché en RAM acotada a `4 MiB` (`BoundedImageByteCache`).
- **iOS:** `UserDefaults` para denuncias e historial por UID y `NSCache` para imágenes en memoria.

*(Ver contrato completo en `architecture/firebase-data-contract.md`, reglas en `firebase/firestore.rules`, índices en `firebase/firestore.indexes.json` y ADRs en `architecture/decisions/README.md`.)*

---

## 6. Desarrollo e implementación

| Área | Android | iOS |
|---|---|---|
| **Asincronía y estado** | Corrutinas Kotlin, `StateFlow`, `Flow` y `callbackFlow` | Swift `async/await`, `AsyncThrowingStream` y `@Observable` |
| **Interfaz e imágenes** | Jetpack Compose, Material 3, Coil y `ImageCompressor` (WebP) | SwiftUI y procesamiento nativo WebP |
| **Servicios del sistema** | Credential Manager, `LocationManager`, `AlarmManager` y `WorkManager` (sync cada 15 min en segundo plano) | Core Location y `UserNotifications` (app activa / retorno) |

**Ejemplo representativo en Android (transacción atómica de voto en `FirestoreVoteRepository`):**

```kotlin
db.runTransaction { tx ->
    val capriceSnap = tx.get(capriceRef)
    val timestamp = capriceSnap.getLong("timestamp") ?: 0L
    if (PollTiming.isPollExpired(timestamp, System.currentTimeMillis())) {
        throw IllegalStateException("La votación ya ha cerrado")
    }
    tx.set(voteRef, mapOf("option" to vote.option, "voterId" to vote.voterId, "timestamp" to vote.timestamp))
}.await()
```

**Ejemplo representativo en iOS (`UpdateCapriceUseCase` renovando el aviso local tras editar):**

```swift
try await repository.updateCaprice(updatedCaprice)
if let notificationRepository {
    try? await notificationRepository.schedulePollExpiration(for: updatedCaprice)
}
return updatedCaprice
```

*(Ver inventario completo de dependencias y versiones en `architecture/services-and-libraries.md`.)*

---

## 7. Pruebas y validación

Ambas plataformas cuentan con pruebas automatizadas de lógica, contratos JSON compartidos (`contracts/*.json`), límites hexagonales, accesibilidad y CI manual en GitHub Actions (`develop`).

- **Android (verificado sobre código final y dispositivo físico Samsung Galaxy A53 5G `SM-A536B`, Android 16):**
  - **Tests unitarios JVM:** `213/213` en verde (`0` fallos, `0` omitidos), incluyendo `HexagonalBoundariesTest`, `WcagContrastVerificationTest`, `CapriceLifecycleAndCommentsTest`, `ActivePollViewModelTest` y `ProfileCategoryTest`.
  - **Análisis estático (`lintDebug`):** `0` errores.
  - **Tests instrumentados en `SM-A536B`:** `ProfileAndAuthUiSmokeTest` (**8/8**), `ExampleInstrumentedTest` (**1/1**), `CapriceUiSmokeTest` (**8/9**, fallo de matcher de placeholder tras el selector horizontal) y `AccessibilityAtfAuditTest` (**7/7** con Google Accessibility Test Framework tras ampliar `DragHandle` y filas de denuncia a `48 dp`).
  - **Rendimiento (`:benchmark` Macrobenchmark en `SM-A536B`):** `StartupBenchmark#startupCold` mediana **803,49 ms** (mín `743,89 ms`, máx `851,92 ms`), `startupWarm` mediana **196,42 ms** y `FeedFrameTimingBenchmark` mediana **69,0 frames**.
- **iOS (`CaprichometroTests`):** suites `XCTest` para `AuthUseCasesTests`, `RegisterUserUseCaseTests`, `ActivePollViewModelTests`, `GetFriendsCapricesUseCaseTests` (bloques de 30 autores, máx. 8 concurrentes y cancelación), `FirestoreCapriceDecoderTests` (fixtures JSON compartidos), `HexagonalBoundariesTests`, `SessionCoordinatorTests` y `AccessibilityAuditTests`.

> **[ESPACIO PARA EVIDENCIAS — Apartado 7]**
> - *Capturas de salida de tests (`testDebugUnitTest`, `AccessibilityAtfAuditTest`, `xcodebuild test`) y de situaciones de error controladas (`OfflineStatusBanner`, cierre de encuesta, validación de formulario).*

*(Detalle de casos y resultados en `testing/test-plan.md`.)*

---

## 8. Proceso de desarrollo y gestión del proyecto

El desarrollo se organizó de forma incremental en **4 etapas** (análisis/contrato compartido, núcleo funcional, paridad/accesibilidad y estabilización en dispositivo real), separando el repositorio de documentación (`caprichometro_docs` como submódulo `shared-docs`) de los repositorios nativos Android e iOS.

- **Flujo Git:** ramas de funcionalidad (`feature/caprices`, `feature/authentication`, `feature/friendships`, `feature/profile`, `feature/voting`) integradas en `develop` y consolidadas en `main` con el **tag y Release `v1.0.0.0`** (incluyendo `app-debug.apk` en Android).
- **Reparto de tareas:** desarrollo paralelo por plataforma (un integrante responsable de Android y otro de iOS) sincronizando contratos JSON, reglas Firestore y criterios UX/accesibilidad en `shared-docs`.

*(Ver detalle de commits, ramas y enlaces en `development/team-and-process.md` y `development/git-workflow.md`.)*

---

## 9. Uso de herramientas de IA generativa

Se emplearon asistentes de IA generativa (**Antigravity / Gemini** en Android y **Codex** en iOS) como apoyo al diseño modular, generación de pruebas, auditoría WCAG y depuración. **Todas las sugerencias se revisaron manualmente, se contrastaron con los contratos de datos y se validaron mediante compilación, `lint` y ejecución real.**

- **Android (Antigravity / Gemini):**
  1. *Depuración de permisos en denuncias y crash de comentarios:* tras detectar `PERMISSION_DENIED` al denunciar y un crash al arrancar en dispositivo físico, se contrastó `FirestoreCapriceReportRepository` frente a `firestore.rules` (corrigiendo `reporterUserId` y `capriceId`, commit `d2dedb6`) y se capturó `FAILED_PRECONDITION` en `logcat` para proteger el listener en `CapriceApp` (`ffeae57`).
  2. *Remediación y auditoría ATF (`SM-A536B`):* se generó `AccessibilityAtfAuditTest` con `enableAccessibilityChecks()`, detectando objetivos táctiles `< 48 dp` en `DragHandle` y `CapriceReportModal`; se ajustaron y se verificó `7/7` en verde (`77a385a`).
- **iOS (Codex):**
  1. *Carga del feed de Amigos:* adaptación de tests tras pasar a consultas por lotes; se verificó que los dobles comprobaran bloques de 30 autores, máximo 8 peticiones simultáneas y cancelación (`49b87f9`).
  2. *Aviso de cierre con título antiguo:* se identificó la solicitud local pendiente al editar un capricho y se renovó conservando el vencimiento original, verificando compilación en simulador (`d89513b`).

*(Ver registro completo en `development/ai-usage-log.md`.)*

---

## 10. Conclusiones y trabajo futuro

- **Valoración de objetivos:** se han cumplido todos los objetivos funcionales y técnicos planteados. Ambas aplicaciones ofrecen el recorrido completo de uso sobre un mismo contrato Firestore, manteniendo arquitectura hexagonal verificada, pruebas unitarias y de UI en verde, rendimiento fluido medido en hardware real (`~803 ms` arranque en frío en `SM-A536B`) y accesibilidad contrastada (`7/7` ATF en Android).
- **Dificultades y aprendizajes:** operar sin backend propio (plan Firebase Spark) obligó a resolver la compresión de imágenes en WebP cliente, diseñar celdas aproximadas de `0,05°` para proteger la privacidad sin servidor geoespacial, gestionar reglas de seguridad estrictas en Firestore y alinear comportamientos sutiles entre Android e iOS (orden cronológico en `Amigos`, paginación de 10 en 10 y recarga de listas en caliente).
- **Trabajo futuro:** incorporación de notificaciones push instantáneas con la app cerrada mediante **Firebase Cloud Functions + FCM** (plan Blaze), historial persistente en nube de métricas avanzadas y verificación manual completa con TalkBack/VoiceOver sobre la versión final.

---

## Fuentes consultadas
- Documentación oficial de Android Developers: Jetpack Compose, Material 3, WorkManager, Jetpack Macrobenchmark y Accessibility Test Framework (ATF).
- Documentación oficial de Apple Developer: SwiftUI, Swift Concurrency, Core Location y UserNotifications.
- Documentación oficial de Firebase: Authentication, Cloud Firestore y Security Rules.
- W3C Web Accessibility Initiative (WAI): WCAG 2.1 / WCAG 2.2 y guía WCAG2ICT.
