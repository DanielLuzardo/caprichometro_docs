# Estudio de Arquitectura y Mejoras de Sistema — Caprichómetro (26 nov 2026)

Este documento recoge el diagnóstico estructural de `Caprichometro-Android` y la propuesta por fases acordada tras mantener la arquitectura núcleo actual (**Arquitectura Hexagonal + UDF con `StateFlow<UiState>` + Firebase Serverless**) sin romper la compatibilidad con [`caprichometro_ios`](https://github.com/DanielLuzardo/caprichometro_ios).

> [!NOTE]
> **Veredicto ejecutivo:** La sensación de crecimiento desordenado no proviene de que falte CQRS ni otra arquitectura distribuida, sino de una **deriva estructural interna** (archivos «Dios» de 870–1.219 líneas, paquetes que ya no coinciden con [android.md](../agent-guides/android.md), puertos desbalanceados e inyección manual centralizada) junto a **deuda de seguridad y operación en Firebase** (`firestore.rules` y *App Check Enforcement*).

---

## 1. Radiografía verificada del código en Android

El cliente `Caprichometro-Android` cuenta actualmente con **115 archivos Kotlin en `main`**, **30 archivos en `test`** (`40` suites / `188` casos unitarios JUnit), **5 archivos en `androidTest`**, **1 en `debug`** y **1 en `release`**.

### 1.1 Concentración en archivos «Dios» (> 400 líneas)

Diecisiete archivos concentran el grueso de la complejidad; los 7 primeros superan las 850 líneas:

| Archivo (`app/src/main/java/com/example/caprichometro/...`) | Líneas | Responsabilidades mezcladas detectadas |
| --- | ---: | --- |
| `infrastructure/ui/home/HomeFeedComponents.kt` | 1219 | Tarjetas de feed, formateo de tiempo/distancia, previews de muestra y componentes visuales auxiliares |
| `infrastructure/ui/MainActivity.kt` | 1110 | `ComponentActivity`, `SessionNavigationViewModel`, `CapriceApp`, `AuthStateListener`, startup gate, sync al reconectar, `BackHandler`, deep links, `GeneralAuthorProfileSheet`, `CameraNavIcon` |
| `infrastructure/ui/profile/ProfileScreen.kt` | 1079 | Cabecera, edición de bio/avatar, tabs, diálogos de cuenta/sesión y estados de error/carga |
| `infrastructure/ui/CapriceViewModel.kt` | 1049 | Creación de caprichos + feed Amigos + feed General/Para ti + resultados cerrados del feed + caché de imágenes + sync de `locationCell` |
| `infrastructure/ui/friendship/AddFriendScreen.kt` | 993 | Búsqueda de usuarios, solicitudes entrantes, amigos, bloqueados, tarjeta VIP e extracción al pegar enlaces |
| `infrastructure/ui/CapriceScreen.kt` | 946 | Formulario completo de creación, foto, precio, visibilidad/audiencia, ubicación aproximada y validaciones UI |
| `infrastructure/ui/ActivePollScreen.kt` | 871 | Detalle de encuesta activa, cuenta atrás, votación en vivo, rectificación de voto y hoja de votantes |
| `application/usecase/GetFriendsCapricesUseCase.kt` | 695 | Lectura cache-first, batching en grupos de 30 UID, límites por autor/global, fallback local, secciones `< 50 km` / `> 50 km` y caché |
| `infrastructure/ui/ResultScreen.kt` | 694 | Veredicto automático, gráfica/desglose, lista de votantes y confirmación de decisión final del autor |
| `infrastructure/ui/profile/ProfileViewModel.kt` | 643 | Perfil propio, estadísticas, recuerdos, categorías, foto, bio, idioma y borrado/cierre de cuenta |
| `infrastructure/ui/HomeScreen.kt` | 629 | Contenedor de Home, pestañas Amigos/General, banner offline, scroll/paginación y cabeceras |
| `infrastructure/data/FirestoreFriendshipRepository.kt` | 556 | Consultas, autocompletado, solicitudes, bloqueos, caché local y listener en tiempo real |
| `infrastructure/ui/profile/ProfileSettingsSheet.kt` | 542 | Ajustes de cuenta, idioma en caliente, privacidad y confirmación de borrado |
| `infrastructure/ui/auth/AuthScreen.kt` | 527 | Login, registro, Google Sign-In y selector de fecha de nacimiento (`birthday`) |
| `infrastructure/ui/ActivePollViewModel.kt` | 525 | Escucha en vivo de votos, temporizador, rectificación de voto y cálculo de veredicto |
| `infrastructure/ui/friendship/FriendshipViewModel.kt` | 518 | Estado de amigos, solicitudes, búsqueda por prefijo, bloqueos e invitación VIP |
| `application/usecase/GetNearbyCapricesUseCase.kt` | 423 | Paginación por cursor, celdas vecinas (`NearbyCellGrid`), límites globales (`MAX_GLOBAL_DISCOVERABLE_DOCS = 80`) y filtrado |

### 1.2 Asimetrías de paquetes y deriva frente a `android.md`

1. **`ui/theme/` fuera de `infrastructure/ui/`**: `Theme.kt` (58), `Type.kt` (34) y `Color.kt` (11) viven en `com.example.caprichometro.ui.theme`, aunque [android.md](../agent-guides/android.md) ya los documenta bajo `infrastructure/ui/theme/`.
2. **Puertos repartidos en tres carpetas distintas**:
   - En `domain/model/` hay interfaces de repositorio mezcladas con entidades: `CapriceRepository.kt`, `UserProfileRepository.kt`, `CapriceCacheControl.kt` y `ProfileCacheControl.kt`.
   - En `domain/friendship/` conviven modelos y puerto: `Friendship.kt`, `FriendshipStatus.kt` y `FriendshipRepository.kt`.
   - En `domain/repository/` viven los otros 10 puertos (`AuthRepository`, `VoteRepository`, `NearbyCapriceRepository`, `CapriceObservationRepository`, `CapriceDetailsRepository`, `CapriceMediaRepository`, `CapriceNotificationHistoryRepository`, `DeviceLocationRepository`, `ApproximatePlaceNameRepository`, `ImageStorageRepository`).
3. **Subpaquetes a medio hacer en `application/usecase/` e `infrastructure/ui/`**:
   - `application/usecase/` tiene `auth/`, `friendship/`, `profile/`, `voting/`, pero deja **11 casos de uso sueltos** en la raíz (`SaveCapriceUseCase`, `GetCapricesUseCase`, `GetFriendsCapricesUseCase`, `GetNearbyCapricesUseCase`, `GetNotificationCapriceUseCase`, `GetApproximatePlaceNameUseCase`, `GetFeedPollResultUseCase`, `NotifyFriendCapriceUseCase`, `ObserveFriendCapricesUseCase`, `UpdateFinalDecisionUseCase`, `UploadCapriceImageUseCase`).
   - `infrastructure/ui/` tiene `auth/`, `caprice/`, `components/`, `friendship/`, `home/`, `profile/`, pero deja **7 pantallas y ViewModels críticos sueltos en la raíz** (`MainActivity`, `HomeScreen`, `CapriceScreen`, `ActivePollScreen`, `ResultScreen`, `CapriceViewModel`, `ActivePollViewModel`).
4. **Puertos «gordos» vs puertos granulares**:
   - `FriendshipRepository` concentra **15 métodos** (búsqueda, autocompletado, mutaciones de amistad, bloqueos, lecturas en caché, limpieza por borrado de cuenta y `Flow` en tiempo real).
   - `UserProfileRepository` mezcla **8 métodos** (lecturas, caché, actualizaciones parciales de `bio`/`photoUrl`/`locationCell` y borrado).
   - En contraste, el módulo de caprichos ya aplica segregación de interfaces (`CapriceMediaRepository`, `CapriceDetailsRepository`, `CursorPagedNearbyCapriceRepository`).
5. **Inyección manual centralizada**: `infrastructure/factory/ViewModelFactory.kt` (217 líneas) instancia manualmente todo el grafo de la aplicación. No existe Hilt, Koin, Navigation Compose ni Kotlin Serialization en el proyecto.

---

## 2. Arquitectura objetivo tras reorganizar

```mermaid
flowchart TB
  subgraph UI["infrastructure/ui (Compose + UDF)"]
    AppShell["app (MainActivity ligera, CapriceApp, AppRoute, AppStartupCoordinator)"]
    AuthUI["auth (AuthScreen, AuthViewModel)"]
    HomeUI["home (HomeScreen, HomeFeedViewModel, FeedCards, Formatters)"]
    CapriceUI["caprice (CapriceScreen, CreateCapriceViewModel, CreationSheets)"]
    VotingUI["voting (ActivePollScreen, ResultScreen, ActivePollViewModel)"]
    FriendsUI["friendship (AddFriendScreen, FriendshipViewModel, VipInviteCard)"]
    ProfileUI["profile (ProfileScreen, ProfileViewModel, Tabs, SettingsSheet)"]
    ThemeUI["theme (Color, Type, Theme) y components (Avatars, Viewer, Banner)"]
  end

  subgraph App["application/usecase (Casos de uso cohesivos)"]
    UCAuth["auth"]
    UCCaprice["caprice (creacion, feed, nearby, media)"]
    UCVoting["voting (voto, veredicto, decision final)"]
    UCFriends["friendship"]
    UCProfile["profile"]
    UCNotif["notification (observe, poll check, open)"]
  end

  subgraph Domain["domain (Kotlin puro sin Android ni Firebase)"]
    Models["model (entidades, value objects, cache controls)"]
    Validation["validation (Chain of Responsibility)"]
    Ports["repository (puertos segregados Query/Command/Observer)"]
  end

  subgraph InfraAdapters["infrastructure (Adaptadores y DI)"]
    DI["di / factory (ViewModelFactory o modulos Hilt/Koin)"]
    Data["data, auth, location, notification, security, util"]
  end

  UI --> App
  App --> Domain
  InfraAdapters --> Domain
  DI --> App
  DI --> Data
  UI --> DI
```

---

## 3. Plan de Reorganización Interna (por Fases, sin romper iOS)

Ninguna de estas tres fases altera colecciones de Firestore ni contratos con `caprichometro_ios`. Pueden ejecutarse mediante commits atómicos compilando y pasando los tests en cada paso.

### Fase 1 — Orden estructural y extracción pura (Riesgo muy bajo · Alto orden)

1. **Mover `ui/theme/` ➔ `infrastructure/ui/theme/`** (`Color.kt`, `Type.kt`, `Theme.kt`) para alinear código y [android.md](../agent-guides/android.md).
2. **Consolidar todos los puertos en `domain/repository/`**:
   - Mover `CapriceRepository.kt` y `UserProfileRepository.kt` desde `domain/model/` a `domain/repository/`.
   - Mover `FriendshipRepository.kt` desde `domain/friendship/` a `domain/repository/` y reubicar `Friendship.kt` + `FriendshipStatus.kt` en `domain/model/`.
3. **Agrupar todos los casos de uso sueltos en `application/usecase/`**:
   - `caprice/`: `SaveCapriceUseCase`, `GetCapricesUseCase`, `GetFriendsCapricesUseCase`, `GetNearbyCapricesUseCase`, `GetApproximatePlaceNameUseCase`, `UploadCapriceImageUseCase`, `UpdateFinalDecisionUseCase`.
   - `notification/`: `NotifyFriendCapriceUseCase`, `ObserveFriendCapricesUseCase`, `GetNotificationCapriceUseCase`.
   - `voting/`: añadir `GetFeedPollResultUseCase` junto a `CastVoteUseCase`, `ObserveVotesUseCase`, `CalculateVerdictUseCase`.
4. **Agrupar la UI suelta de `infrastructure/ui/`**:
   - `app/`: `MainActivity`, navegación y coordinación de sesión.
   - `home/`: `HomeScreen` junto a los componentes del feed.
   - `caprice/`: `CapriceScreen` junto a `CapriceCreationSheets`.
   - `voting/`: `ActivePollScreen`, `ActivePollViewModel`, `ResultScreen`.
5. **Trocear `HomeFeedComponents.kt` (1219 líneas)** sin alterar comportamiento:
   - `HomeFeedFormatting.kt` (formateo puro de fechas/distancias).
   - `CapriceFeedCard.kt` (tarjeta principal del feed).
   - `HomeFeedHeaderAndBanners.kt` (cabeceras y estados vacíos).
   - `HomeFeedPreviews.kt` (datos/previews Compose separados del código productivo).
6. **Guardrail automático en tests**: añadir un test unitario (`HexagonalBoundariesTest`) que valide que `domain.*` no importa `android.*`, `androidx.*` ni `com.google.firebase.*`, y que `application.*` no depende de `infrastructure.*`.

### Fase 2 — Partición de archivos «Dios» y Navegación tipada (Riesgo bajo-medio · Mayor impacto)

1. **Dividir `CapriceViewModel.kt` (1049 líneas) en dos ViewModels cohesivos**:
   - **`CreateCapriceViewModel`**: borrador del formulario, validadores en cadena, subida de foto, lugar aproximado, guardado y notificación.
   - **`HomeFeedViewModel`**: feeds Amigos y General/Para ti, paginación por cursor, resultados cerrados en feed, caché acotada de imágenes y sync de `locationCell`.
2. **Adelgazar `MainActivity.kt` (1110 ➔ ~180–220 líneas)**:
   - Extraer **`AppRoute`** (`sealed interface AppRoute`: `Auth`, `Home`, `CreateCaprice`, `ActivePoll(capriceId, fromNotification)`, `PollResult(capriceId)`, `AddFriend`, `Profile`) + `SessionNavigationViewModel.kt` a `infrastructure/ui/app/`.
   - Extraer **`AppStartupOrchestrator.kt`** (auth listener, startup gate, sync al reconectar y deep link).
   - Extraer **`GeneralAuthorProfileSheet.kt`** fuera de `MainActivity.kt`.
3. **Subdividir pantallas > 650 líneas** (`ProfileScreen.kt`, `AddFriendScreen.kt`, `CapriceScreen.kt`, `ActivePollScreen.kt`, `ResultScreen.kt`) en subcomponentes de `~150–300` líneas.
4. **Trocear `GetFriendsCapricesUseCase.kt` (695 líneas)** en colaboradores de paquete (`FriendFeedBatchFetcher`, `FriendFeedSectionPartitioner`, `FriendFeedMemoryCache`).

### Fase 3 — Inyección de Dependencias (Hilt o Koin) y Segregación de Puertos (Coste medio · Opcional)

1. **Segregar `FriendshipRepository` (15 métodos) y `UserProfileRepository` (8 métodos)** en puertos enfocados (`FriendshipReadRepository`, `FriendshipMutationRepository`, `UserBlockRepository`, etc.).
2. **Reemplazar `ViewModelFactory.kt` (217 líneas) por DI real (solo tras Fase 1 y 2)**:
   - **Koin**: cero KSP, fricción mínima con `AGP 9.4.1` + `Kotlin 2.2.10` + tests con MockK, validable en JUnit con `checkModules()`.
   - **Hilt**: estándar Android con verificación en compilación (`SingletonComponent` / `ViewModelComponent`), a cambio de añadir KSP y adaptaciones de runner en tests instrumentados.

---

## 4. Mejoras de Sistema (Serverless Firebase + Paridad con iOS)

Separación entre mejoras viables **hoy gratis en Plan Spark** y mejoras que solo aplican si en el futuro se pasa a **Plan Blaze**.

### 4.1 Nivel 1 — Aplicables HOY en Plan Spark (0 € de infraestructura)

| Área | Diagnóstico actual | Mejora concreta recomendada | Coordinación con iOS |
| --- | --- | --- | --- |
| **1. Reglas de Firestore (`firestore.rules`)** | Según [ROADMAP.md](../roadmaps/ROADMAP.md) y [ADR-003](decisions/003-operacion-sin-backend-cache-y-seguridad.md), el comodín global `match /{collection}/{document=**}` sigue abierto (anulando restricciones como `allow list: if false` en `usernames`), y `visibleToUserIds` se filtra en cliente. | **1)** Eliminar el comodín global y definir reglas explícitas por colección (`users`, `usernames`, `friendships`, `userBlocks`, `caprices`, `votes`, `media`). **2)** Bloquear escritura de `votes/{voterId}` si `request.auth.uid != voterId` u `option` inválido. **3)** Exigir `userId == request.auth.uid` en `finalDecision` y `getAfter` en `media/image`. **4)** Endurecer `visibleToUserIds` con queries compatibles (ver advertencia abajo). | **Obligatoria**: probar con Emulator Suite junto a queries compatibles en iOS. |
| **2. App Check Enforcement** | Android integra `AppCheckInstaller` (`Debug` en `debug`, `Play Integrity` en `release`); falta completarlo en iOS y activar enforcement en consola. | Activar primero **Monitorización** en Firebase Console (Auth y Firestore) hasta confirmar el 100 % de tráfico válido en Android e iOS, y solo entonces pasar a **Enforcement**. | **Obligatoria**: evitaría bloquear clientes iOS antes de tiempo. |
| **3. Campo `birthday` en Auth** | Existe selector en `AuthScreen.kt` y tarea abierta en [ROADMAP.md](../roadmaps/ROADMAP.md), pero no figura persistido en [firebase-data-contract.md](firebase-data-contract.md). | Cerrar acuerdo Android/iOS: persistirlo como campo opcional en `users/{uid}` (o validar solo edad mínima) **o** retirarlo del alta si no aporta valor real. | **Obligatoria** si se persiste en Firestore. |
| **4. Contrato compartido automatizable** | Hoy la paridad de esquema entre Android e iOS se verifica revisando documentación y mappers por separado. | Añadir en `shared-docs/contracts/` **fixtures JSON canónicos** (`caprice_private.json`, `caprice_nearby.json`, `caprice_legacy_image.json`, `user_profile.json`, `friendship_pending.json`) consumidos por tests unitarios en Android e iOS. | **Cero coste de runtime**, previene regresiones entre plataformas. |
| **5. Observabilidad ligera y presupuesto Spark** | Con listeners en vivo + feeds batch + avatares es difícil ver cuántas lecturas consume una sesión frente al límite diario de Spark (50k lecturas/día). | Integrar **Firebase Crashlytics** (gratis en Spark, con mapping R8) y un contador de lecturas/latencias en builds `debug` para medir antes de optimizar. | Independiente por plataforma. |

> [!WARNING]
> **Matiz técnico sobre `visibleToUserIds` en Firestore Security Rules:**
> Firestore Security Rules no actúan como filtro automático (*"rules are not filters"*). Si una regla prohíbe leer documentos donde el usuario no esté en `visibleToUserIds`, pero la consulta del feed de Amigos solo filtra por `where("userId", "in", amigos)` sin restringir por `visibleToUserIds`, Firestore devolverá `PERMISSION_DENIED` a toda la consulta si existe un documento privado entre esos resultados.
> Para aplicarlo en servidor sin romper feeds existentes hay que coordinar en ambos clientes un campo/consulta explícita (por ejemplo separar lectura de publicaciones públicas de amigos vs `whereArrayContains("visibleToUserIds", currentUid)` y `nearbyCell != null` para General).

### 4.2 Nivel 2 — Opcionales si pasáis a Plan Blaze (cuando haya usuarios reales)

1. **Cloud Functions + FCM Push remoto**: activar avisos push reales con la app cerrada (`notifications` en background).
2. **Borrado de cuenta atómico en servidor (`deleteAccount` Callable)**: evitar borrados parciales desde cliente si cae la red a mitad entre `caprices`, `votes`, `friendships`, `usernames` y `users`.
3. **Migración de WebP Base64 a Firebase Storage / CDN**: pasar fotos de perfil y caprichos de `data:image/webp;base64,...` a URLs acotadas cuando el tamaño del feed o las lecturas lo justifiquen.
4. **Criterio para backend propio o CQRS**: únicamente recomendable si en el futuro superaseis decenas de miles de usuarios activos con feeds algorítmicos, búsqueda full-text o pipeline analítico dedicado.

---

## 5. Matriz de Decisión: Coste vs Valor

| Bloque | Impacto en orden y calidad | Esfuerzo | Riesgo | Rompe iOS | Prioridad |
| --- | --- | --- | --- | --- | --- |
| **Reorg Fase 1** (paquetes + `HomeFeedComponents` + test de fronteras) | Alto | Bajo | Muy bajo | No | **1.ª** |
| **Reorg Fase 2** (partir `CapriceViewModel`, `MainActivity`, rutas tipadas) | Muy alto | Medio | Bajo-Medio | No | **2.ª** |
| **Sistema Spark #4** (`shared-docs/contracts/` JSON tests) | Alto | Bajo | Nulo | Mejora paridad | **En paralelo a Fase 1** |
| **Sistema Spark #1 y #2** (`firestore.rules` + App Check monitor) | Crítico | Medio | Medio | Requiere iOS | **Antes de release público** |
| **Sistema Spark #5** (Crashlytics + telemetría debug) | Medio-Alto | Bajo | Muy bajo | No | **3.ª** |
| **Reorg Fase 3** (Koin/Hilt + segregar `Friendship`/`Profile`) | Medio | Medio-Alto | Medio | No | **Opcional tras Fase 2** |
| **Sistema Blaze** (Functions FCM, `deleteAccount` server, Storage) | Alto solo a escala | Alto + € | Medio | Requiere iOS | **Aparcar hasta crecer** |
