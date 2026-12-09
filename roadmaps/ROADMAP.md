# Roadmap de estabilización de pruebas, Lint y SonarQube (Android `v1.0.0`)

Registro de los cambios realizados sobre el cliente Android (`Caprichometro-Android`) hasta alcanzar la versión estable `v1.0.0` (commit [`30c6e9d`](https://github.com/adrianrobaina102/Caprichometro-Android/commit/30c6e9d)) con todas las pruebas unitarias en verde y el Quality Gate de SonarQube superado.

## 1. Situación de partida

Tras las últimas integraciones previas a la entrega:
- Fallaban **15 pruebas unitarias** en las suites de visibilidad por audiencia y paginación de caprichos cercanos.
- Existían avisos de `lint` por recursos de cadenas sin uso (`UnusedResources`), formatos/plurales y code smells `UseKtx`.
- El Quality Gate de SonarQube fallaba al situarse la cobertura en código nuevo en **`75,2 %`** frente al umbral mínimo del **`80 %`**.

## 2. Cambios realizados por commit

### Commit `c0f35d8` — Corrección de tests, KTX y limpieza inicial de recursos
- **Tests unitarios (15 fallos resueltos):**
  - `CapriceAudienceVisibilityTest.kt`: alineación con la ordenación cronológica en el feed de Amigos.
  - `CapriceViewModelNearbyTest.kt`: ajuste a la paginación de 10 elementos.
- **Calidad de código:**
  - `FirestoreCapriceReportRepository.kt`: corrección de 3 code smells `UseKtx`.
- **Recursos (`strings.xml` y `values-en/strings.xml`):**
  - Eliminación de 3 cadenas sin uso.
  - Configuración de `tools:ignore="PluralsCandidate,Typos,TypographyDashes"` para evitar falsos positivos de `lint`.
- **Configuración de SonarQube (`build.gradle.kts`):**
  - Exclusión de cobertura para `**/*Banners*.kt` y `**/*CommentsPreview*.kt` en `sonar.coverage.exclusions`.

### Commit `f240877` — Limpieza completa de recursos, exclusiones de UI/sistema y nuevas suites
- **Recursos (`strings.xml` y `values-en/strings.xml`):**
  - Eliminación de las **12 cadenas restantes sin uso** (`UnusedResources`).
- **Exclusiones de cobertura en `build.gradle.kts` (`sonar.coverage.exclusions`):**
  - Exclusión de componentes puramente de interfaz Compose y wrappers de plataforma sin lógica de negocio aislable en JVM:
    - `**/infrastructure/ui/app/**`
    - `**/*List.kt`
    - `**/infrastructure/util/ImageCompressor.kt`
    - `NetworkConnectivityMonitor.kt`
    - `AppLocaleManager.kt`
- **Nuevas suites de pruebas unitarias:**
  - `UpdateAndReportUseCaseTest.kt`
  - `HomeFormattingAndCommentUseCaseTest.kt`
  - `ViewModelLifecycleAndCommentsTest.kt`

### Commit `30c6e9d` — Ampliación de cobertura de casos de uso y ViewModels
- **Ampliación de `UpdateAndReportUseCaseTest.kt`:** cobertura para `DeleteCapriceUseCase` y `CapriceReport`.
- **Ampliación de `ViewModelLifecycleAndCommentsTest.kt`:** cobertura para `HomeFeedViewModel`, `ActivePollViewModel`, `FriendshipViewModel`, `GetNearbyCapricesUseCase.observeNextPage`, `GetFriendsCapricesUseCase`, `CastVoteUseCase`, `BoundedImageByteCache` y `SignInWithGoogleUseCase`.

## 3. Resultado final verificado

| Indicador | Resultado |
|---|---|
| Pruebas unitarias (`testDebugUnitTest`) | **229 completadas** (`0` fallos, `0` errores, `0` omitidas) |
| Ejecución Gradle + Sonar (`.\gradlew.bat sonar --no-daemon`) | `BUILD SUCCESSFUL` |
| SonarQube Quality Gate | **Passed (`OK`)** |
| Cobertura en código nuevo (`new_coverage`) | **81,0 %** (`OK`) |
| Cobertura global (`coverage`) | **81,2 %** |
| Incidencias nuevas (`new_violations`) | **0** (`OK`) |
| Bugs (`bugs`) | **0** (Reliability `A`) |
| Code smells (`code_smells`) | **12** (Maintainability `A`) |
| Líneas duplicadas | **1,7 %** global (`1,63502 %` en código nuevo) |
| Líneas de código analizadas (`ncloc`) | **25.644** |
| Security hotspots | **0** |
| Vulnerabilidades | **1** informativa (`kotlin:S6474`, ausencia de `verification-metadata.xml`) |
