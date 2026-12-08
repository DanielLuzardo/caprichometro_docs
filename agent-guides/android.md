# android.md — Caprichómetro para Android

Instrucciones específicas de Kotlin, Jetpack Compose, Gradle y Android Studio. Se utilizan junto con [common.md](common.md), donde se recogen los acuerdos compartidos, y con la [Hoja de Ruta Compartida](../roadmaps/ROADMAP.md).

## 1. Descripción y objetivo del proyecto

Al publicar un capricho, `CreateCapriceViewModel` fija el timestamp numérico en milisegundos Unix justo antes del guardado. Las reglas compartidas versionadas aceptan ±120 segundos frente a la hora del servidor; `CapriceScreen` muestra una indicación sobre hora automática y permisos si Firestore devuelve `PERMISSION_DENIED`. Un reintento genera una fecha nueva. Las reglas se desplegaron en `caprichometro-7b290` el 8 de diciembre de 2026.

La aplicación Android utiliza Kotlin nativo, Jetpack Compose (Material 3), el SDK de Firebase para Android (Firebase Authentication y Cloud Firestore) y Google Credential Manager para el inicio de sesión con Google. Su punto de entrada es `MainActivity` con `ComponentActivity` y ciclo de vida de Jetpack Compose.

La base cuenta con selección de fotos con Photo Picker, compresión WebP en memoria (`ImageCompressor`), almacenamiento Base64 a coste cero (`Base64ImageStorageRepository`), renderizado anti-parpadeo con Coil (`ImageModelHelper` con `BoundedImageByteCache` acotado a `4 MiB` limpiado al cerrar sesión), pantalla de perfil con recuerdos y estadísticas, feed social de inicio (`HomeScreen` + `GetFriendsCapricesUseCase`), y votaciones en tiempo real con veredicto final (`ActivePollScreen`, `ResultScreen`, `ActivePollViewModel`).

## 2. Reglas generales para modificar el código

- Conserva el ciclo de vida de Jetpack Compose, la retención de ViewModels mediante `ViewModelProvider` (`SessionNavigationViewModel` + `rememberSaveable` con `AppRoute.Saver`), navegación atrás con `BackHandler` en `CapriceApp`, y la inicialización de dependencias delegada en `ViewModelFactory.getInstance(applicationContext)`.
- Mantén las versiones de Gradle (`build.gradle.kts`, `settings.gradle.kts`, `gradle/libs.versions.toml`) declarando todas las dependencias en `gradle/libs.versions.toml`. Comprueba también las reglas de `app/proguard-rules.pro` cuando añadas SDKs que usen reflexión en `release` (`isMinifyEnabled = true`, `isShrinkResources = true`).
- Respeta los niveles de API de Android: `compileSdk = 37`, `minSdk = 26`, `targetSdk = 37`.
- Respeta estrictamente la **Arquitectura Hexagonal (Ports & Adapters)**:
  - La capa `domain` **NO** debe importar librerías de Android (`android.*`, `androidx.*`) ni de Firebase (`com.google.firebase.*`).
  - La capa `application` solo coordina casos de uso interactuando con los puertos (interfaces) del dominio.
  - La capa `infrastructure` contiene las implementaciones reales de datos, autenticación, fábricas y la interfaz de usuario en Compose.

## 3. Estructura del proyecto

En el repositorio independiente `Caprichometro-Android`, la organización actual es:

```text
app/
├── src/
│   ├── main/
│   │   ├── AndroidManifest.xml
│   │   ├── java/com/example/caprichometro/
│   │   │   ├── domain/
│   │   │   │   ├── model/ (Caprice con Builder, nearbyCell, locationCell y effectiveDistanceCell, CapriceFeedItem, CapriceFeedSections, ProgressiveFeedBatch, ApproximateLocation, DeviceLocationException, NearbyCellGrid, PollTiming, User, UserProfile con locationCell, UsernameRules, ProfileCacheControl, CapriceCacheControl, LocationCacheControl, Friendship, FriendshipStatus, IncomingFriendRequest, Vote, PollState, VerdictStrategy, VerdictResult, InviteDeepLink, CapricePrice)
│   │   │   │   ├── validation/ (Validator, BaseValidator, ValidationResult, CapriceValidators - Chain of Responsibility)
│   │   │   │   └── repository/ (AuthRepository, CapriceRepository, NearbyCapriceRepository, CapriceDetailsRepository, CapriceMediaRepository, CapriceObservationRepository, CapriceNotificationHistoryRepository, DeviceLocationRepository, ApproximatePlaceNameRepository, UserProfileRepository [Read/Write], FriendshipRepository [Read/Mutation/UserBlock], ImageStorageRepository, VoteRepository)
│   │   │   ├── application/usecase/
│   │   │   │   ├── auth/ (SignInUseCase, RegisterUseCase, SignInWithGoogleUseCase, SignOutUseCase, DeleteAccountUseCase, GetCurrentUserUseCase)
│   │   │   │   ├── caprice/ (SaveCapriceUseCase, GetCapricesUseCase, GetFriendsCapricesUseCase, FriendFeedDataHelper, GetNearbyCapricesUseCase, GetApproximatePlaceNameUseCase, UploadCapriceImageUseCase, UpdateFinalDecisionUseCase)
│   │   │   │   ├── friendship/ (SearchUserByUsernameUseCase, SendFriendRequestUseCase, GetIncomingFriendRequestsUseCase, RespondToFriendRequestUseCase, GetAcceptedFriendsUseCase, RemoveFriendUseCase, BlockUserUseCase, UnblockUserUseCase, GetBlockedUsersUseCase)
│   │   │   │   ├── notification/ (NotifyFriendCapriceUseCase, ObserveFriendCapricesUseCase, GetNotificationCapriceUseCase)
│   │   │   │   ├── profile/ (UpdateBioUseCase, UpdateProfilePhotoUseCase)
│   │   │   │   └── voting/ (CastVoteUseCase, ObserveVotesUseCase, CalculateVerdictUseCase, GetFeedPollResultUseCase)
│   │   │   └── infrastructure/
│   │   │       ├── auth/ (FirebaseAuthRepository)
│   │   │       ├── data/ (FirestoreCapriceMapper, FirestoreCapriceRepository, FirestoreNearbyCapriceRepository, FirestoreFriendshipRepository, FirestoreUserProfileRepository, FirestoreVoteRepository, Base64ImageStorageRepository, FirestoreCapriceMediaRepository, FirestoreCapriceDetailsRepository, FirestoreCapriceObservationRepository, SharedPreferencesCapriceNotificationHistoryRepository)
│   │   │       ├── factory/ (ViewModelFactory - ViewModelProvider.Factory y singleton de dependencias con applicationContext)
│   │   │       ├── location/ (AndroidLocationRepository, AndroidApproximatePlaceNameRepository, UserLocationCellSyncHelper)
│   │   │       ├── security/ (AppCheckInstaller - Debug en debug / Play Integrity en release)
│   │   │       ├── util/ (ImageCompressor, ImageModelHelper con BoundedImageByteCache, AppLocaleManager, NetworkConnectivityMonitor)
│   │   │       ├── notification/ (PollNotificationHelper, PollNotificationScheduler, PollExpiredReceiver)
│   │   │       └── ui/
│   │   │           ├── app/ (MainActivity, CapriceApp, AppRoute, SessionNavigationViewModel, AppStartupAndDeepLinkCoordinator)
│   │   │           ├── auth/ (AuthScreen, AuthViewModel)
│   │   │           ├── caprice/ (CapriceScreen, CreateCapriceViewModel, CapriceCreationSheets)
│   │   │           ├── components/ (UserAvatar, FullScreenImageViewer, AppIcons, OfflineStatusBanner, PollVotersSection)
│   │   │           ├── friendship/ (AddFriendScreen, FriendshipViewModel, InviteFriendBottomSheet)
│   │   │           ├── home/ (HomeScreen, HomeFeedViewModel, HomeFeedHeaderAndBanners, HomeFeedList, CapriceFeedCard, HomeFeedFormatting, HomeFeedCommentsPreview, GeneralAuthorProfileSheet)
│   │   │           ├── profile/ (ProfileScreen, ProfileComponents, ProfileMemoriesTab, ProfileStatsTab, ProfileCategoriesSheet, ProfileCategory, ProfileSettingsSheet, ProfileViewModel)
│   │   │           ├── voting/ (ActivePollScreen, ActivePollComponents, ActivePollViewModel, ResultScreen, ResultComponents)
│   │   │           └── theme/ (Color, Theme, Type)
│   │   └── res/ (drawables, mipmap-anydpi, values, values-en, xml)
│   ├── androidTest/java/com/example/caprichometro/ (ExampleInstrumentedTest, UiSmokeTestFixtures, CapriceUiSmokeTest, ProfileAndAuthUiSmokeTest, FirestoreIntegrationTest)
│   └── test/java/com/example/caprichometro/
│       ├── architecture/ (HexagonalBoundariesTest)
│       ├── auth/ (AuthSessionUseCasesTest, AuthUseCasesTest, AuthViewModelTest)
│       ├── caprice/ (SaveCapriceUseCaseTest, CapricePatternsTest, CapriceAudienceVisibilityTest, NearbyCellGridTest, GetNearbyCapricesUseCaseTest, GetApproximatePlaceNameUseCaseTest, CapriceNearbyTest, CapriceViewModelNearbyTest, ActivePollViewModelTest, FeedTimeFormattingTest, GetFeedPollResultUseCaseTest, UpdateFinalDecisionUseCaseTest, UploadCapriceImageUseCaseTest)
│       ├── data/ (FirestoreCapriceMapperTest, FirebaseDataContractTest)
│       ├── domain/ (UsernameRulesTest, CapricePriceTest)
│       ├── friendship/ (FriendshipUseCasesTest, FriendshipViewModelTest)
│       ├── notification/ (FriendNotificationsUseCasesTest, PollNotificationTest)
│       ├── profile/ (ProfileViewModelTest, ProfileCategoryTest, UpdateProfilePhotoUseCaseTest)
│       ├── util/ (ImageModelHelperTest, AppLocaleManagerTest)
│       └── voting/ (VotingUseCasesTest)
├── proguard-rules.pro
├── benchmark/ (módulo Android Test de Jetpack Macrobenchmark: StartupBenchmark, FeedFrameTimingBenchmark)
.github/workflows/android-ci.yml (CI manual bajo demanda via workflow_dispatch)
shared-docs/ (submódulo git a caprichometro_docs)
```

## 4. Convenciones de código

- Usa `UpperCamelCase` para clases, interfaces y objetos en Kotlin, y `lowerCamelCase` para propiedades, funciones y parámetros.
- Prefiere `data class` para modelos inmutables del dominio, `enum class` para estados cerrados (`FriendshipStatus`), y `interface` para los puertos del dominio.
- Aplica el patrón **UDF (Unidirectional Data Flow)** en la capa de presentación:
  - Los `ViewModel` exponen un único `StateFlow<UiState>` inmutable hacia la vista.
  - Las actualizaciones de estado se realizan de forma atómica con `_state.update { it.copy(...) }`.
- Maneja operaciones asíncronas con Corrutinas de Kotlin (`suspend`, `viewModelScope`, `Flow`).
- Devuelve `Result<T>` en las operaciones de repositorio y casos de uso que puedan fallar, permitiendo un manejo de errores funcional con `.fold(onSuccess, onFailure)`.
- Respeta estrictamente los nombres persistidos en Firestore acordados con iOS (`userId`, `memberIDs`, `requestedBy`, `status`, `createdAt`, `updatedAt`, subcolección `votes`).
- **Patrones de Diseño Implementados (PAMN):**
  - **Factory (`ViewModelFactory`)** en `infrastructure/factory/`: Centraliza la creación e inyección de casos de uso y repositorios hacia los ViewModels.
  - **Builder (`Caprice.Builder`)** en `domain/model/Caprice.kt`: Construcción fluida de caprichos validando obligatoriedad antes de emitir la instancia inmutable.
  - **Chain of Responsibility (`Validator<T>`)** en `domain/validation/`: Eslabones `NotBlankValidator` ➔ `MinLengthValidator` ➔ `DifferentOptionsValidator` para validar formularios de forma desacoplada.
  - **State Pattern (`PollState`)** en `domain/model/PollState.kt`: Modela los estados del ciclo de vida de la votación (`Active`, `Voted`, `Author`, `Expired`).
  - **Strategy Pattern (`VerdictStrategy`)** en `domain/model/VerdictStrategy.kt`: Algoritmo de cálculo del resultado final (`Majority`, `Tie`, `NoQuorum`) desacoplado de las vistas.
  - **Observer (`StateFlow` / `SharedFlow`)**: Suscripción reactiva de las vistas Compose a los estados de los ViewModels.
  - **Adapter**: Adaptadores concretos en `infrastructure/data/` y `infrastructure/auth/` aislando Firebase de los puertos del dominio.

## 5. Interfaz y experiencia de usuario

- Utiliza Jetpack Compose nativo con tema oscuro y acento lima:
  - `DarkBackground = Color(0xFF0D0D0D)` / `Color(0xFF121212)`
  - `DarkSurface = Color(0xFF1E1E1E)`
  - `LimeGreen = Color(0xFFB8E636)` / `Color(0xFFD4FF00)` con texto en `Color.Black`.
- En `CapriceApp` (lanzado desde `MainActivity`), la barra de navegación inferior (`Bottom Bar`) muestra 3 pestañas tipadas vía `AppRoute`: Inicio/Home (`HomeScreen`), Cámara (`CapriceScreen`) y Perfil (`ProfileScreen`).
- En `HomeScreen` (Feed de Amigos y Feed público opcional «General», antes «Para ti»):
  - Incorpora el selector superior **Amigos** | **General** manteniendo estados, errores, refresco, paginación y caché totalmente separados.
  - **Amigos:** realiza carga *cache-first* (`Source.CACHE` en Firestore para amistades, bloqueos, perfiles y caprichos) liberando el arranque de `AppStartupAndDeepLinkCoordinator` prácticamente al instante y manteniendo una lectura progresiva por páginas visibles de **10 ítems** (`GetFriendsCapricesUseCase.observeProgressiveFeed` emite primero hasta `5` elementos y completa hasta `10` de `5` en `5`, separando caché de perfiles resueltos en servidor; `HomeFeedViewModel` revela `5 → 10` con `60 ms` de paso y un discreto `LinearProgressIndicator` superior mientras sincroniza). `HomeFeedList` usa `LazyListState` + `snapshotFlow` para pedir automáticamente el siguiente bloque al acercarse a las últimas cinco tarjetas: no hay pie ni botón «Cargar más». Amigos conserva un máximo de 200 dudas y pagina sin reconsultar las ya cargadas. Al entrar en Inicio solicita `ACCESS_COARSE_LOCATION` una sola vez por sesión sin bloquear el feed ni entrar en bucles si el proveedor devuelve timeout; sincroniza `users/{uid}.locationCell` una sola vez por sesión/cambio cuando hay permiso (`UserLocationCellSyncHelper` / `FirestoreUserProfileRepository.updateLocationCell`); si falta el permiso, muestra el banner compacto y descartable `FriendsLocationPermissionBanner` («Activa ubicación para ver distancias en Amigos · Activar/Ajustes») y recalcula en memoria (`GetFriendsCapricesUseCase.refreshCachedDistances` con **0 lecturas extras** de Firestore) en `ON_RESUME`, al conceder permiso (incluido a mitad de carga) o al obtener ubicación desde `General`/`CapriceScreen`. Calcula la distancia aproximada mediante `Caprice.effectiveDistanceCell(authorLocationCell)` (`caprice.distanceCell()` con respaldo a `users/{uid}.locationCell`) y muestra `📍 En tu zona` / `📍 Aprox. X km` en cada tarjeta, ordenando Amigos siempre por fecha descendente (con el ID como desempate), sin agrupar por distancia. La escucha en vivo sigue unificada en 1 listener por amigo (`observeFriendUpdates` / `ObserveFriendCapricesUseCase.observeAllUpdates`).
  - **General:** sincroniza `ACCESS_COARSE_LOCATION` al abrir la pestaña (o desde Ajustes al reanudar). Obtiene la ubicación aproximada (`AndroidLocationRepository` con caché en memoria `memoryCachedLocation` de 10 minutos, sonda paralela entre proveedores habilitados, coalescencia `Mutex` y timeout acotado de 2 500 ms) y consulta con paginación por cursor bajo demanda (`CursorPagedNearbyCapriceRepository.streamFirstDiscoverableCapricePage`: hasta `50` docs locales en caché de las `25` celdas cercanas, primeros `5` cercanos y primeros `5` globales en servidor, avanzando en páginas reales de `10` vía `loadNextDiscoverableCapricePage` cuando el scroll se acerca a las últimas cinco tarjetas y `HomeFeedList` llama a `GetNearbyCapricesUseCase.observeNextPage`), en paralelo con `getBlockedUserIds` y sin radio máximo. En General ordena primero la sección `< 50 km` (sin cabecera ni texto alguno) y debajo **«Caprichos más lejanos > 50 km»** (distancia ascendente → `timestamp` descendente → `id` ascendente). En Amigos conserva el orden por fecha descendente, sin secciones por distancia. Muestra la distancia con icono de pin en ambos feeds y avanza automáticamente de **10 en 10** al acercarse al final del scroll.
  - Recalcula cada 60 segundos la antigüedad relativa (`Ahora`, `Xm`, `Xh`, `Xd`) y la insignia `Activa` / `Cerrada` sin volver a consultar Firestore.
  - Muestra cada tarjeta con `@username`, tipo (*Compra/Plan*), fila de distancia con pin tanto en **General** como en **Amigos** cuando hay ubicación y celda aproximada, pregunta, foto opcional (`ImageModelHelper` con caché acotada en bytes) y opciones A/B.
  - Muestra en la cabecera (`HomeScreen`) un diseño limpio centrado: `OwnHomeAvatarButton` a la izquierda con foto propia en vivo y anillo circular en lima de 5 minutos mientras exista un capricho propio activo (toque corto abre ese poll con retorno limpio vía `previousScreenBeforeActive`; pulsación larga abre el perfil propio), **`Caprichómetro`** centrado y el botón directo de Amigos (`HomeFriendsHeaderButton`) con contador rojo de solicitudes pendientes a la derecha, junto al gesto *pull-to-refresh* (`PullToRefreshBox`) sobre ambos feeds. Además, cada tarjeta del feed incorpora `FeedCommentPreviewButton` + `FeedCommentsPreviewSheet` (comentarios de muestra localizados ES/EN y borrador temporal solo en UI sin tocar Firestore).
  - En `MainActivity`, `ON_RESUME` refresca `NetworkConnectivityMonitor` y reintenta automáticamente votos pendientes (`activePollViewModel.retryPendingVoteIfAny()`) si recuperó conexión en segundo plano; `ActivePollViewModel.refreshFinalDecision()` consulta `CapriceDetailsRepository` al abrir `ResultScreen` para mostrar decisiones finales confirmadas en servidor tras cargar el feed.
  - Al pulsar una tarjeta, abre `ActivePollScreen` con `authorUsername` (y `canOpenAuthorProfileOverride = false` si proviene de «General») preservando `approximateDistanceMeters` para ver la cuenta atrás y la píldora de ubicación real sin programar notificaciones locales de autor. Tanto en `HomeScreen` como en `ActivePollScreen` y `ResultScreen` (cabecera, avatar superior y chip `@autor`), pulsar el perfil del autor usa `resolveAuthorTapAction` e `openProfile`: abre el perfil propio o el del amigo cuando aplica (`canOpenAuthorProfile == true`), y en «General» abre la hoja `GeneralAuthorProfileSheet` con avatar, `@username`, bio y acceso directo a buscar/añadir en «Tu gente».
- En `CapriceScreen`, añade el interruptor optativo **«Mostrar también en General»** (apagado por defecto) que prepara `nearbyCell` mediante `NearbyCellGrid` (`0.05°`) al activarlo y explica que será visible para cualquier usuario autenticado de la app manteniendo intacta la audiencia de `visibleToUserIds` en Amigos (botón **«Publicar en General»** al activarlo); cuando la publicación es privada pero `ACCESS_COARSE_LOCATION` está concedido, adjunta `locationCell` (`0.05°`) —con resolución acotada de respaldo (`800 ms`) al pulsar guardar si aún no estaba lista— sin habilitar descubrimiento público en `General`.
- El selector de audiencia pasa null en modo «Todos», que guarda visibleToUserIds vacío/ausente y permite que amistades aceptadas después vean esas publicaciones. La selección personalizada pasa UID explícitos, se guarda como lista fija y no se amplía con amigos nuevos.
- En `AuthScreen` / `AuthViewModel`, representa de forma reactiva las propiedades de `AuthState`: `isSubmitting`, `errorMessage` e `isAuthSuccessful`, e incluye `BirthdayPickerDialog` con tema oscuro adaptado (`ZoneOffset.UTC`), restricción de fechas futuras y validación de edad mínima en cliente (`MIN_REGISTRATION_AGE_YEARS = 13`) sin persistir `birthday` en Firestore.
- En `ProfileScreen` ("Perfil · Recuerdos", "Perfil · Estadísticas" y "Perfil · Ajustes"):
  - Carga los datos reales de Firestore mediante `ProfileViewModel` (`GetCapricesUseCase`, `GetAcceptedFriendsUseCase`, `UserProfileRepository`).
  - Muestra el avatar con la inicial pastel del `@username` (en el perfil de un amigo, pulsar su avatar grande abre la foto ampliada en `FullScreenImageViewer` o informa si aún no tiene foto), la bio editable, y métricas reales calculadas: **dudas** (`state.caprices.size`), **resueltas** (`count`) y **hice caso** (`hiceCasoPercent%`).
  - **Pestaña Recuerdos**: renderiza la cuadrícula de tarjetas de los caprichos reales publicados con sus preguntas, opciones, fotos, distintivos de estado (reloj activo, tick verde, aspa roja o sello verde `Icons.Filled.Verified` cuando hay decisión en empate), etiqueta «Pendiente» y pie de página *"Ver mis recuerdos"*.
  - **Pestaña Estadísticas**: incluye tarjeta con gráfico circular en Canvas (`DecisionDonutChart`) con porcentaje central y desglose *"Hice caso de mis amigos en X de Y dudas"*, y tarjeta *"Mis categorías"* con desglose circular en 4 tipos (*Compras*, *Planes*, *Ropa* y *Otros*) y acceso interactivo desde «Ver todas» o cualquier categoría hacia `ProfileCategoriesSheet` (chips filtrables y salto directo al capricho).
  - Permite visualizar tanto el perfil propio como el perfil de un amigo (al seleccionarlo desde "Tu gente" o desde la cabecera/avatar de una duda o veredicto), mostrando en el perfil de amigo un botón `<` de vuelta y ocultando los ajustes de cuenta privados.
  - Hoja inferior `ModalBottomSheet` de Ajustes (`⚙`): acceso a *Editar perfil*, *Amigos* (contador reactivo), *Notificaciones* (abre la pantalla nativa de ajustes de notificaciones del sistema de la app con `Settings.ACTION_APP_NOTIFICATION_SETTINGS`), *Privacidad* (lista de usuarios bloqueados con filas interactivas, botón *Desbloquear* y eliminación permanente de cuenta), *Idioma* (subhoja real `LanguagePickerSubSheet` con *Seguir idioma del sistema*, *Español* y *English* vía `AppLocaleManager`) y *Cerrar sesión*.
- En `AddFriendScreen` ("Tu gente"), gestiona la búsqueda en tiempo real integrada (con fila interactiva en resultados: perfil propio, perfil de amigo o aviso guiado para no amigos/bloqueados), el listado de solicitudes pendientes con contador y aviso al pulsar, la lista de amigos aceptados con iniciales en tonos pastel y navegación al perfil del amigo (`onViewProfile`), el menú desplegable para eliminar amigos o bloquear usuarios, el botón "Invitar a un amigo" con tarjeta VIP (avatar interactivo que abre el perfil propio vía `onOpenOwnProfile`) para compartir la invitación con el `@username` del usuario, y el pie de privacidad ("Sin seguidores públicos. Sin desconocidos.").
- En `ActivePollScreen` y `ResultScreen`:
  - Comparten el componente `CapriceLocationPill` alimentado por `ActivePollViewModel` sobre `caprice.effectiveDistanceCell(authorLocationCell)` (`nearbyCell ?: locationCell ?: authorLocationCell`, conservando `approximateDistanceMeters`) para mostrar `📍 En tu zona · <zona>` / `📍 Aprox. X km · <zona>` tanto al abrir caprichos de `Amigos` como de `General`.
  - En `ActivePollScreen`: Muestra la cuenta atrás reactiva ("MM:SS"), hora de cierre ("Cierra a las HH:mm"), opciones interactivas para votar, porcentajes animados y recuento real de amigos. Si la encuesta expira, congela los porcentajes, destaca la opción ganadora con `🏆 GANADOR`, muestra un banner explicativo y redirige al autor a la pantalla de veredicto.
  - En `ResultScreen`: Muestra el titular calculado por la estrategia ("¡Tus amigos han hablado!"), subtítulo detallado, desglose con porcentajes reales, opción ganadora destacada en verde lima, tarjeta de decisión final (`UpdateFinalDecisionUseCase`) con botón para rectificar opinión final del autor y botón para volver al inicio o perfil.
