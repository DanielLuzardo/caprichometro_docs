# Arquitectura Hexagonal (Ports & Adapters) — Caprichómetro

Este documento describe la estructura en capas adoptada en Caprichómetro para Android e iOS, garantizando que el dominio del negocio permanezca desacoplado de frameworks, interfaces de usuario y SDKs de terceros, junto con el mapa de patrones, módulos y piezas clave para presentar el proyecto.

---

## 1. Regla de Dependencia y Diagrama de Capas

En ambas plataformas las dependencias apuntan siempre **hacia dentro**: ni `Domain` ni `Application` conocen Firebase, Compose, SwiftUI ni APIs del sistema operativo.

```mermaid
flowchart TB
    subgraph UI["1. Infrastructure — UI & Presentación"]
        Screens["Compose Screens / SwiftUI Views<br/>(HomeScreen, CapriceScreen, ActivePollScreen, ResultScreen, ProfileScreen, AuthScreen, AddFriendScreen)"]
        VMs["ViewModels Reactivos (UDF)<br/>(HomeFeedViewModel, CreateCapriceViewModel, ActivePollViewModel, ProfileViewModel, FriendshipViewModel, AuthViewModel)"]
        Screens <-->|"Eventos UI / StateFlow (@Observable)"| VMs
    end

    subgraph App["2. Application — Casos de Uso"]
        UCs["UseCases de acción única<br/>(SaveCaprice, UpdateCaprice, DeleteCaprice, ReportCaprice, CommentUseCases, GetFriendsCaprices, GetNearbyCaprices, CastVote, UpdateFinalDecision, ObserveFriendCaprices, NotifyFriendCaprice, DeleteAccount...)"]
    end

    subgraph Domain["3. Domain — Núcleo Puro (0 imports de SDK/UI)"]
        Models["Entidades & Reglas Puras<br/>(Caprice + Builder, CapriceCategory, CapriceComment, CapriceReport, CapriceFeedSections, ProgressiveFeedBatch, UserProfile, Friendship, Vote, PollTiming, PollState, VerdictStrategy, NearbyCellGrid, InviteDeepLink, UsernameRules, CapriceValidators)"]
        Ports["Puertos / Interfaces (Repository)<br/>(CapriceRepository, CapriceCommentRepository, CapriceReportRepository, NearbyCapriceRepository, UserProfileRepository, AuthRepository, FriendshipRepository, VoteRepository, ImageStorageRepository, CapriceObservationRepository, DeviceLocationRepository...)"]
    end

    subgraph Adapters["4. Infrastructure — Adaptadores Técnicos"]
        FirebaseAdapters["Firestore*Repository & FirebaseAuthRepository<br/>Firebase App Check (Debug / Play Integrity)"]
        DeviceAdapters["ImageCompressor / ImageModelHelper (4 MiB LRU)<br/>Base64ImageStorageRepository / FirebaseStorageImageRepository<br/>AndroidLocationRepository & Geocoder / CoreLocation<br/>PollNotificationScheduler / AlarmManager / WorkManager / UNUserNotificationCenter"]
    end

    VMs -->|"Ejecuta"| UCs
    UCs -->|"Invoca puertos"| Ports
    UCs -->|"Usa reglas puras"| Models
    FirebaseAdapters -.->|"Implementa"| Ports
    DeviceAdapters -.->|"Implementa"| Ports
```

### Flujo de una petición paso a paso

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              1. INFRASTRUCTURE LAYER (UI)                              │
│                                                                                        │
│  [ 📱 Screen.kt / View.swift — Dibuja la pantalla y reacciona a cambios de estado ]    │
│         │                                                                 ▲            │
│         │ (1. El usuario pulsa un botón o interactúa)                     │ (6. Pinta  │
│         ▼                                                                 │  el nuevo  │
│  [ ⚙️ ViewModel.kt / .swift — Expone StateFlow / @Observable y lanza corrutinas ]      │
└─────────┼─────────────────────────────────────────────────────────────────┼────────────┘
          │ (2. Llama al caso de uso)                                       │ (5. Emite
          ▼                                                                 │  UiState)
┌───────────────────────────────────────────────────────────────────────────┼────────────┐
│                                2. APPLICATION LAYER                       │            │
│                                                                           │            │
│  [ 🧠 UseCase.kt / .swift — Orquesta 1 acción de negocio sin conocer UI ni Firebase ]  │
└─────────┼─────────────────────────────────────────────────────────────────┼────────────┘
          │ (3. Invoca la interfaz sin saber si detrás hay Firestore, caché o mocks)
          ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                  3. DOMAIN LAYER (Núcleo Puro)                         │
│                                                                                        │
│  [ 🔌 Repository.kt / .swift (Puerto) — Contrato que define qué leer o persistir ]     │
│  [ 📦 Entidades y Reglas (Caprice, PollTiming, PollState, VerdictStrategy, Grid...) ]  │
│  [ 🛡️ Validadores (CapriceValidators, UsernameRules) — Reglas puras 100% testables ]   │
└─────────▲──────────────────────────────────────────────────────────────────────────────┘
          │ (4. Implementa la interfaz y traduce hacia/desde SDKs reales)
┌─────────┼──────────────────────────────────────────────────────────────────────────────┐
│                         4. INFRASTRUCTURE LAYER (Datos, Ubicación y Sistema)           │
│                                                                                        │
│  [ ☁️ Firestore*Repository — Cache-first / Transacciones / Listeners en Firestore ]    │
│  [ 🔐 FirebaseAuthRepository + AppCheckInstaller — Auth, Google Sign-In y App Check ]  │
│  [ 📍 AndroidLocationRepository / CoreLocation — Ubicación aproximada por celda 0.05° ]│
│  [ 🔔 PollNotification* / UserNotifications* — Alarma exacta 5 min y avisos locales ]  │
│  [ 🗜️ ImageCompressor / Base64ImageStorage / ImageModelHelper — WebP y caché 4 MiB ]   │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. ¿Cómo se conectan todas las clases al arrancar? (Inyección Manual)

Para mantener cero acoplamiento a frameworks pesados de DI y compilar rápido, ambas plataformas conectan todas las piezas en fábricas de composición al iniciar la app:

```text
[ 🚀 MainActivity.kt + AppCheckInstaller (Android) / CaprichometroApp.swift (iOS) ]
       │
       ├── Inicializa App Check (Debug en debug / Play Integrity en release en Android)
       ├── Retiene navegación y ViewModels sobre rotaciones (ViewModelProvider + SessionNavigationViewModel)
       ▼
[ 🏭 ViewModelFactory.getInstance(applicationContext) (Android) /
     AppComposition + CapriceComposition + UserProfileComposition (iOS) ]
       ├── 1. Instancia los Adaptadores (Firestore*, FirebaseAuth*, Base64ImageStorage, AndroidLocation*, History...)
       ├── 2. Inyecta los Adaptadores en cada Caso de Uso (Application Layer)
       ├── 3. Entrega los Casos de Uso listos a cada ViewModel (AuthViewModel, HomeFeedViewModel, CreateCapriceViewModel, ActivePollViewModel...)
       └── 4. Al cerrar sesión ejecuta invalidateSessionCaches() (limpia caché de perfiles, caprichos y 4 MiB RAM)
```

---

## 3. Responsabilidades por Capa (Regla de Dependencia)

| Capa | ¿Qué hace exactamente? | ¿Qué tiene prohibido importar? | Ejemplos reales en el proyecto |
| --- | --- | --- | --- |
| **Domain** (`domain/`) | Define **qué** es el negocio: entidades inmutables, reglas puras (`PollTiming`, `PollState`, `VerdictStrategy`, `NearbyCellGrid`, `InviteDeepLink`), validadores y puertos (`*Repository`). | Prohibido importar `android.*`, `androidx.*`, `UIKit`, `SwiftUI` o `com.google.firebase.*`. | `Caprice.kt`, `UserProfile.kt`, `PollTiming.kt`, `PollState.kt`, `VerdictStrategy.kt`, `CapriceValidators.kt`, `CapriceRepository.kt` |
| **Application** (`application/`) | Contiene los **Casos de Uso (`UseCase`)** divididos por módulo (`auth/`, `caprice/`, `friendship/`, `notification/`, `profile/`, `voting/`). Coordina puertos del dominio y devuelve `Result<T>` o `Flow`. | Prohibido importar UI (`Compose`/`SwiftUI`), `Context` de Android o SDKs de Firebase/Sistema. | `SaveCapriceUseCase.kt`, `GetFriendsCapricesUseCase.kt`, `GetNearbyCapricesUseCase.kt`, `CastVoteUseCase.kt`, `UpdateFinalDecisionUseCase.kt`, `ObserveFriendCapricesUseCase.kt`, `DeleteAccountUseCase.kt` |
| **Infrastructure** (`infrastructure/`) | Implementa adaptadores tecnológicos y la UI reactiva: pantallas modulares (`ui/app/`, `ui/home/`, `ui/caprice/`, `ui/voting/`, `ui/friendship/`, `ui/profile/`, `ui/components/`, `ui/theme/`), `ViewModels`, Firestore, Auth, `AlarmManager`, ubicación aproximada (`ACCESS_COARSE_LOCATION`) y compresión WebP. | Nada (es la capa exterior que adapta frameworks y SDKs hacia los puertos del dominio). | `FirestoreCapriceRepository.kt`, `FirestoreVoteRepository.kt`, `AndroidLocationRepository.kt`, `CapriceApp.kt`, `HomeScreen.kt`, `ProfileScreen.kt`, `ResultScreen.kt`, `PollNotificationScheduler.kt`, `AppCheckInstaller.kt` |

---

## 4. Patrones de Diseño Aplicados en Caprichómetro

| Patrón | Piezas donde vive | Problema que resuelve |
| --- | --- | --- |
| **Hexagonal (Ports & Adapters)** | Puertos en `domain/` + adaptadores en `infrastructure/data/`, `auth/`, `location/` | Permite intercambiar almacenamiento (p. ej. `Base64ImageStorageRepository` ↔ `FirebaseStorageImageRepository`) y probar casos de uso con dobles en memoria sin Firebase. |
| **Factory** | `ViewModelFactory.kt` (Android) / `*Composition.swift` (iOS) | Centraliza el grafo de dependencias, la retención de ViewModels y la invalidación de cachés al cambiar de cuenta. |
| **Builder** | `Caprice.Builder` (`Caprice.kt` / `Caprice.swift`) | Garantiza construcción inmutable e invariantes (`nearbyCell`, `locationCell`, audiencia `visibleToUserIds`, `timestamp`). |
| **Chain of Responsibility** | `Validator<T>`, `BaseValidator<T>`, `CapriceValidators` | Encadena validaciones desacopladas de pregunta (`NotBlank`, `MinLength >= 6`) y opciones (`NotBlank`, `DifferentOptions`). |
| **State Pattern** | `PollState` (`Active`, `Voted`, `Author`, `Expired`) | Elimina banderas booleanas contradictorias en la UI de votación. |
| **Strategy Pattern** | `VerdictStrategy` ➔ `StandardVerdictStrategy` | Desacopla el cálculo del veredicto (ganador A/B, empate 50/50 o sin votos) de `ActivePollScreen` y `ResultScreen`. |
| **UDF + Observer** | `StateFlow<UiState>` / `@Observable` | Flujo unidireccional de datos desde ViewModels inmutables hacia Compose / SwiftUI. |

---

## 5. Mapa Completo de Módulos y Documentación

La documentación funcional y técnica de Caprichómetro se divide en **5 documentos clave**:

1. [**Usuarios, Amistades y Perfil (`users-and-profile.md`)**](users-and-profile.md):
   - Auth + Google Sign-In (`Credential Manager`) + reserva atómica `@username`, buscador/solicitudes/bloqueos, tarjeta VIP e invitaciones HTTPS, perfil propio/visitante, fotos de perfil WebP, *Recuerdos* con veredictos/empates, *Estadísticas* donut y *Ajustes* (incluyendo borrado seguro en cascada).
2. [**Creación, Fotos WebP y Feeds Social/General (`caprices.md`)**](caprices.md):
   - Formulario con `Chain of Responsibility` + `Builder`, compresión WebP 800 px / Base64, audiencia selectiva (`visibleToUserIds`), pestañas **Amigos** | **General**, carga progresiva *cache-first* (`5 -> 10`), avance automático por scroll de 10 en 10 (umbral de cinco tarjetas; sin botón manual), Amigos ordenado por fecha, secciones `< 50 km` / `> 50 km` solo en General y ubicación aproximada por celda (`0.05°`).
3. [**Votaciones en Tiempo Real, Veredicto y Decisión Final (`voting.md`)**](voting.md):
   - Transacciones idempotentes (`db.runTransaction`), patrón `PollState` y `VerdictStrategy` (`StandardVerdictStrategy`), votos públicos en **General**, píldora compartida `CapriceLocationPill`, confirmación/rectificación de `finalDecision` y sello en empate.
4. [**Temporizador de 5 Minutos y Notificaciones (`notifications.md`)**](notifications.md):
   - Reglas puras en `PollTiming`, alarma exacta de 5 min con `AlarmManager` / `UNTimeIntervalNotificationTrigger`, escucha unificada en vivo por amigo (nuevos caprichos + decisiones finales), recuperación al abrir la app y deep-link directo por `capriceId`.
5. [**Contrato de Datos de Firebase (`../firebase-data-contract.md`)**](../firebase-data-contract.md) y [**Roadmap Compartido (`../../roadmaps/ROADMAP.md`)**](../../roadmaps/ROADMAP.md):
   - Esquema exacto compartido entre Android e iOS (`users`, `usernames`, `friendships`, `userBlocks`, `caprices` + `votes`) y matriz real de paridad e hitos pendientes.

---

## 6. Seguridad, Build de Producción y Calidad (Android)

- **Seguridad y permisos mínimos:** `AndroidManifest.xml` solo declara ubicación aproximada (`ACCESS_COARSE_LOCATION`), las coordenadas exactas nunca se persisten (solo celdas `v1_<latIdx>_<lonIdx>` de `0.05°`), y `AppCheckInstaller` protege los backends con **Debug Provider** en desarrollo y **Play Integrity** en compilaciones `release`.
- **Compilación Release optimizada (`app/build.gradle.kts`):** `isMinifyEnabled = true` + `isShrinkResources = true` + `app/proguard-rules.pro` (R8/ProGuard) y caché de decodificación Base64 acotada estrictamente en RAM (`BoundedImageByteCache`: máx. `4 MiB`).
- **Testing e Integración Continua (`.github/workflows/android-ci.yml`):** la suite automatizada en Android valida el núcleo puro, las 6 reglas de fronteras arquitectónicas (`HexagonalBoundariesTest`), contratos compartidos (`FirebaseDataContractTest`), traductor ES/EN (`LocalizedUiMessagesTest`), mappers, ViewModels y reglas de visibilidad/ubicación mediante **211 tests unitarios (JUnit 5 + MockK + Coroutines Test + AssertJ) distribuidos en 43 suites**, más **tests de humo Compose UI (`CapriceUiSmokeTest`, `ProfileAndAuthUiSmokeTest`)** y verificación continua de **`lintDebug` (`0` errores)**.
- **Tests de límites en iOS (`CaprichometroTests/HexagonalBoundariesTests.swift`):** seis comprobaciones revisan imports y referencias a tipos concretos de `Infrastructure`, mantienen puertos/casos de uso en sus carpetas por funcionalidad y fijan `LoadIncomingFriendRequestsUseCase` en `Application/Friendship`. Al compartir un único target Swift, son guardas de código fuente y organización, no módulos de compilación separados.
