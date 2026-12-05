# Plan de Pruebas, Validación y Guía de Demostración — Caprichómetro

> Documento base alineado con el apartado **7 (Pruebas y validación)** y las **instrucciones para la demostración y pruebas** de la memoria PAMN.

---

## 1. Estrategia de verificación automatizada y manual

### 1.1 Android (`Caprichometro-Android`)
- **Tests unitarios (JUnit 5 + MockK + Coroutines Test + AssertJ):** `44` ficheros XML / `213` casos ejecutados con **`0` fallos, `0` errores y `0` omitidos** mediante `./gradlew testDebugUnitTest`.
  - **Reglas de arquitectura:** [`HexagonalBoundariesTest`](../../app/src/test/java/com/example/caprichometro/HexagonalBoundariesTest.kt) (6 comprobaciones de aislamiento `domain` / `application` / `infrastructure`).
  - **Contrato compartido y mapeo:** `FirebaseDataContractTest`, `FirestoreCapriceMapperTest`, `CapriceAudienceVisibilityTest`, `NearbyCellGridTest`.
  - **Casos de uso y ViewModels:** `AuthUseCasesTest`, `AuthSessionUseCasesTest`, `AuthViewModelTest`, `FriendshipUseCasesTest`, `FriendshipViewModelTest`, `SaveCapriceUseCaseTest`, `UploadCapriceImageUseCaseTest`, `CapriceViewModelNearbyTest`, `VotingUseCasesTest`, `ActivePollViewModelTest`, `UpdateFinalDecisionUseCaseTest`, `ProfileViewModelTest`, `FriendNotificationsUseCasesTest`.
  - **Accesibilidad matemática:** `WcagContrastVerificationTest` (luminancia relativa sRGB `>= 4,5:1` en texto/badges y `>= 3,0:1` en controles UI).
- **Tests instrumentados Compose (`androidTest`):** 4 suites compiladas con `compileDebugAndroidTestKotlin` (`CapriceUiSmokeTest`, `ProfileAndAuthUiSmokeTest` con aserciones de `Semantics`, `FirestoreIntegrationTest`, `ExampleInstrumentedTest`).
- **Análisis estático:** `lintDebug` finalizado con **`0` errores** (`49` advertencias informativas/dependencias).

### 1.2 iOS (`caprichometro_ios`)
- **Pruebas unitarias XCTest:** `HexagonalBoundariesTests.swift` (7 comprobaciones equivalentes de capas), `FirestoreCapriceDecoderTests` (5 tests sobre los JSON de `contracts/`).
- `[COMPLETAR POR EL EQUIPO: añadir resultado total de la última ejecución completa de xcodebuild test y estado de compilación final en iOS]`.

---

## 2. Dispositivos y entornos probados

| Plataforma | Dispositivo / Emulador | Versión OS | Estado |
|---|---|---|---|
| **Android** | `[COMPLETAR: ej. Emulador Pixel / Dispositivo físico]` | `[COMPLETAR: ej. Android 14 / 15 (API 34/35)]` | `[COMPLETAR]` |
| **iOS** | `[COMPLETAR: ej. iPhone 12 físico / Simulador Xcode]` | `[COMPLETAR: ej. iOS 18 / 27.2]` | `[COMPLETAR]` |

---

## 3. Casos de prueba funcionales y de error (Evidencias)

| ID | Caso / Escenario | Condición previa | Acción | Resultado esperado | Resultado obtenido |
|---|---|---|---|---|---|
| `CP-01` | Registro con validación de `@username` y edad | Pantalla `AuthScreen` en pestaña Registro | Introducir `@username` válido, fecha `>= 13` años, email y contraseña | Creación atómica en Auth + `users` + `usernames`; acceso a `HomeScreen` | Pasa (`AuthViewModelTest` + flujo live) |
| `CP-02` | Solicitud de amistad por búsqueda o enlace VIP | Dos cuentas activas sin amistad previa | Buscar `@username` o pegar enlace `invite/?u=...` y pulsar «Añadir» | Solicitud en estado `pending`; el receptor ve el contador y puede aceptar | Pasa (`FriendshipUseCasesTest` + live) |
| `CP-03` | Publicación de capricho con foto WebP y audiencia | Usuario autenticado con ≥ 1 amigo | Rellenar pregunta, opciones A/B, adjuntar foto, elegir amigos y publicar | Foto comprimida `<= 550 KB`, guardado atómico y apertura en `ActivePollScreen` | Pasa (`SaveCapriceUseCaseTest`, `CapriceUiSmokeTest`) |
| `CP-04` | Voto concurrente y rectificación antes de 5 min | Encuesta activa (`remainingMillis > 0`) | Votar A, pulsar «Rectificar mi voto» y cambiar a B | Mismo documento `votes/{uid}` actualizado en transacción; porcentajes actualizados | Pasa (`ActivePollViewModelTest`, `CapriceUiSmokeTest`) |
| `CP-05` | **Error:** Cierre de encuesta justo al rectificar o reenviar | Encuesta a segundos de expirar | Intentar rectificar o reintentar voto pendiente tras vencer los 5 min | Se cancela el modo rectificación, se descarta `pendingVoteRetry` y se muestra aviso de cierre | Pasa (`ActivePollViewModelTest`) |
| `CP-06` | Confirmación y cambio de decisión final del autor | Encuesta cerrada con ≥ 1 voto | Elegir A en `FinalDecisionCard` y luego pulsar «Rectificar decisión» a B | Se persiste `finalDecision` y llega aviso local a amigos | Pasa (`UpdateFinalDecisionUseCaseTest`, `CapriceUiSmokeTest`) |
| `CP-07` | **Error:** Modo sin conexión (*offline*) | Datos cacheados en sesión y red desactivada | Navegar por `HomeScreen` y `ProfileScreen` («Cargar más recuerdos») | Muestra `OfflineStatusBanner`, conserva tarjetas en caché y avisa sin borrar la lista | Pasa (`ProfileViewModelTest` + live) |
| `CP-08` | **Error:** GPS desactivado o permiso denegado en General | Pestaña `General` seleccionada sin permiso/GPS | Pulsar pestaña General y usar botón «Reintentar» / «Ajustes» | Muestra estado claro de acción (sin bloqueo) y permite reintentar tras conceder permiso | Pasa (`CapriceViewModelNearbyTest`, `ProfileAndAuthUiSmokeTest`) |
| `CP-09` | Bloqueo bidireccional de usuario | Dos amigos con publicaciones previas | Bloquear usuario desde `AddFriendScreen` o `ProfileScreen` | Purga inmediata del feed Amigos/General y bloqueo de nuevas solicitudes | Pasa (`FriendshipUseCasesTest`, `GetNearbyCapricesUseCaseTest`) |
| `CP-10` | Cambio de idioma en caliente y accesibilidad | Perfil → Ajustes → Idioma | Cambiar entre Español / English / Sistema y navegar con TalkBack | Textos, fechas, errores y distancias cambian al momento; controles con foco y rol correcto | Pasa (`AppLocaleManagerTest`, `LocalizedUiMessagesTest`) |

---

## 4. Instrucciones para la demostración (12 minutos)

1. **Preparación previa:**
   - Tener **2 cuentas de prueba** creadas y aceptadas como amigas (Cuenta A en dispositivo/emulador 1 y Cuenta B en dispositivo 2 o segundo terminal).
   - Activar ubicación en el emulador/dispositivo para mostrar distancias `< 50 km` y el feed **General**.
2. **Recorrido principal sugerido (8–9 min):**
   - Inicio de sesión / registro y verificación de perfil (`ProfileScreen`, recuerdos y donut de estadísticas).
   - Búsqueda de usuario / tarjeta VIP en `AddFriendScreen` y aceptación de solicitud.
   - Creación de capricho con foto en Cuenta A (`CapriceScreen`) → recepción de aviso/feed en Cuenta B → voto en vivo + rectificación antes del cierre.
   - Cierre de los 5 minutos → pantalla de veredicto (`ResultScreen`) → confirmación de decisión final del autor.
3. **Casos de error y resiliencia en directo (3 min):**
   - Desactivar Wi-Fi/datos para mostrar `OfflineStatusBanner` y conservación de caché.
   - Intentar votar/rectificar cuando el temporizador acaba de cerrar (aviso de cierre controlado) o probar cambio de idioma ES/EN en caliente.

## 5. Ejecución en dispositivo físico real (2 de diciembre de 2026)

- **Dispositivo:** Samsung Galaxy A53 5G (`SM-A536B`, Android 16, serial `RZCTB1H5X1W`).
- **Comando:** `.\gradlew.bat connectedDebugAndroidTest --console=plain` (`ANDROID_SERIAL=RZCTB1H5X1W`).
- **Resultados observados (`21` tests instrumentados):**
  - `ProfileAndAuthUiSmokeTest`: **8/8 en verde** (estadísticas «Hice caso», categorías, historial de recuerdos, edición de bio, solicitudes, búsqueda de amigos, bloqueos y registro/validación de edad).
  - `ExampleInstrumentedTest`: **1/1 en verde**.
  - `CapriceUiSmokeTest`: **8/9 en verde** (publicación con celda cercana, badge de solicitudes, vista previa de comentarios, cabecera de distancia lejana y paginación, confirmación/rectificación de decisión final, avatar activo/perfil, pantalla de resultados y encuesta activa). `capriceScreen_selectsTypeFiltersAudienceAndSubmitsCaprice` falló al buscar el placeholder tras cambiar a `Plan` en el nuevo selector horizontal de 7 categorías.
  - `FirestoreIntegrationTest`: **3/3 omitidos por `AssumptionViolatedException`** (esperado en dispositivo físico sin acceso a `10.0.2.2:8080` del Firestore Emulator local).

## 6. Auditoría automatizada con Accessibility Test Framework (ATF) en dispositivo real (4 de diciembre de 2026)

- **Suite:** `app/src/androidTest/java/com/example/caprichometro/accessibility/AccessibilityAtfAuditTest.kt` (`androidx.compose.ui:ui-test-junit4-accessibility`, `enableAccessibilityChecks()`).
- **Dispositivo:** Samsung Galaxy A53 5G (`SM-A536B`, Android 16, `RZCTB1H5X1W`).
- **Hallazgos reales detectados y corregidos durante el escaneo:**
  1. `EditCapriceSheet` y `CapriceReportModal`: `BottomSheetDefaults.DragHandle` tenía `32 dp` de ancho (`TouchTargetSizeCheck`) -> ampliado a `48 dp` (`#787880`).
  2. `CapriceReportModal`: las filas de motivo medían `44 dp` de alto -> añadido `defaultMinSize(minHeight = 48.dp)`.
- **Resultado final tras correcciones:** **7/7 en verde** (`atf_homeFeedList_passesAccessibilityChecks`, `atf_createCapriceScreen_passesAccessibilityChecks`, `atf_activePollScreen_passesAccessibilityChecks`, `atf_resultScreen_passesAccessibilityChecks`, `atf_profileStatsAndMemories_passesAccessibilityChecks`, `atf_editCapriceSheet_passesAccessibilityChecks`, `atf_reportCapriceModal_passesAccessibilityChecks`).

## 7. Pruebas de rendimiento (Jetpack Macrobenchmark) en dispositivo real (5 de diciembre de 2026)

- **Comando:** `.\gradlew.bat :benchmark:connectedBenchmarkAndroidTest --console=plain` (`ANDROID_SERIAL=RZCTB1H5X1W`).
- **Dispositivo:** Samsung Galaxy A53 5G (`SM-A536B`, Android 16).
- **Resultados observados (`BUILD SUCCESSFUL`):**
  - `StartupBenchmark#startupCold` (`timeToInitialDisplayMs`): min **743,89 ms**, mediana **803,49 ms**, máx **851,92 ms**.
  - `StartupBenchmark#startupWarm` (`timeToInitialDisplayMs`): min **149,63 ms**, mediana **196,42 ms**, máx **215,35 ms**.
  - `FeedFrameTimingBenchmark#scrollMainContainerFrames` (`frameCount`): min **67,0**, mediana **69,0**, máx **69,0**.

## 8. Auditoría automatizada de accesibilidad iOS (5 de diciembre de 2026)

- **Suite:** esquema Xcode compartido `CaprichometroAccessibility`; clase `AccessibilityScreenAuditTests` en `CaprichometroAccessibilityUITests`.
- **Comprobaciones:** auditorías XCTest de contraste, área táctil, descripción suficiente y rol/trait con `performAccessibilityAudit`.
- **Escenarios:** feed, creación, votación activa, veredicto, perfil (recuerdos y estadísticas), edición y denuncia.
- **Entornos:** simulador iOS 27.2 (`Caprichómetro Accessibility Audit`) y iPhone 12 físico con iOS 27.2.1; Xcode 27.2 (`27B52`). Se usan escenarios deterministas en memoria; no se prueba Firestore real.
- **Ejecución física:** `xcodebuild test -project Caprichometro.xcodeproj -scheme CaprichometroAccessibility -destination 'platform=iOS,id=00008101-0015684E2622001E' -destination-timeout 120 -derivedDataPath /private/tmp/capri-accessibility-derived -resultBundlePath /private/tmp/capri-accessibility-iphone12-20261205.xcresult -parallel-testing-enabled NO -only-testing:CaprichometroAccessibilityUITests/AccessibilityScreenAuditTests`.
- **Resultado físico:** **7/7 escenarios pasaron, 0 fallos** (59,3 s en las pruebas; 80,2 s de ejecución total de Xcode). El esquema también pasó 7/7 en el simulador (72,9 s); en la ejecución completa se omitieron correctamente tres pruebas de rendimiento reservadas para `CaprichometroPerformance`.
- Ambas ejecuciones fueron manuales en el checkout local de `develop`; la auditoría no está incluida en la CI. Las comprobaciones automáticas ayudan a detectar regresiones, pero no sustituyen VoiceOver, escalado de texto ni una evaluación completa de WCAG.
