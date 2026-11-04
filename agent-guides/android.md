# android.md — Caprichómetro para Android

Instrucciones específicas de Kotlin, Jetpack Compose, Gradle y Android Studio. Se utilizan junto con [common.md](common.md), donde se recogen los acuerdos compartidos, y con la [Hoja de Ruta Compartida](../roadmaps/ROADMAP.md).

## 1. Descripción y objetivo del proyecto

La aplicación Android utiliza Kotlin nativo, Jetpack Compose (Material 3), el SDK de Firebase para Android (Firebase Authentication y Cloud Firestore) y Google Credential Manager para el inicio de sesión con Google. Su punto de entrada es `MainActivity` con `ComponentActivity` y ciclo de vida de Jetpack Compose.

La base cuenta con selección de fotos con Photo Picker, compresión WebP en memoria (`ImageCompressor`), almacenamiento Base64 a coste cero (`Base64ImageStorageRepository`), renderizado anti-parpadeo con Coil (`ImageModelHelper` con `LruCache`), pantalla de perfil con recuerdos y estadísticas, y feed social de inicio (`HomeScreen` + `GetFriendsCapricesUseCase`).

## 2. Reglas generales para modificar el código

- Conserva el ciclo de vida de Jetpack Compose y la inicialización de dependencias delegada en `ViewModelFactory`.
- Mantén las versiones de Gradle (`build.gradle.kts`, `settings.gradle.kts`, `gradle/libs.versions.toml`). Al añadir una dependencia, comprueba que se agregue en el catálogo de versiones y en el bloque `dependencies` correspondiente.
- Respeta los niveles de API de Android: `compileSdk = 34`, `minSdk = 26`, `targetSdk = 34`.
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
│   │   │   │   ├── model/ (Caprice con Builder, CapriceFeedItem, User, UserProfile, UsernameRules, IncomingFriendRequest)
│   │   │   │   ├── validation/ (Validator, BaseValidator, ValidationResult, CapriceValidators - Chain of Responsibility)
│   │   │   │   ├── repository/ (AuthRepository, CapriceRepository, UserProfileRepository, ImageStorageRepository)
│   │   │   │   └── friendship/ (Friendship, FriendshipStatus, FriendshipRepository)
│   │   │   ├── application/usecase/
│   │   │   │   ├── auth/ (SignInUseCase, RegisterUseCase, SignInWithGoogleUseCase, SignOutUseCase, DeleteAccountUseCase, GetCurrentUserUseCase)
│   │   │   │   ├── friendship/ (SearchUserByUsernameUseCase, SendFriendRequestUseCase, GetIncomingFriendRequestsUseCase, RespondToFriendRequestUseCase, GetAcceptedFriendsUseCase, RemoveFriendUseCase, BlockUserUseCase, UnblockUserUseCase, GetBlockedUsersUseCase)
│   │   │   │   └── (SaveCapriceUseCase, GetCapricesUseCase, GetFriendsCapricesUseCase, UploadCapriceImageUseCase)
│   │   │   └── infrastructure/
│   │   │       ├── auth/ (FirebaseAuthRepository)
│   │   │       ├── data/ (FirestoreCapriceRepository, FirestoreFriendshipRepository, FirestoreUserProfileRepository, Base64ImageStorageRepository, FirebaseStorageImageRepository)
│   │   │       ├── factory/ (ViewModelFactory - Patrón Creacional Factory)
│   │   │       ├── util/ (ImageCompressor, ImageModelHelper)
│   │   │       ├── notification/ (PollNotificationHelper, PollNotificationScheduler, PollExpiredReceiver)
│   │   │       └── ui/
│   │   │           ├── auth/ (AuthScreen, AuthViewModel)
│   │   │           ├── friendship/ (AddFriendScreen, FriendshipViewModel)
│   │   │           ├── profile/ (ProfileScreen, ProfileViewModel)
│   │   │           ├── (HomeScreen, CapriceScreen, ActivePollScreen, ResultScreen, CapriceViewModel)
│   │   │           └── theme/ (Color, Theme, Type)
│   │   └── res/ (drawables, values, xml)
│   └── test/java/com/example/caprichometro/
│       ├── auth/ (AuthViewModelTest, AuthUseCasesTest)
│       ├── friendship/ (FriendshipUseCasesTest)
│       ├── profile/ (ProfileViewModelTest)
│       ├── caprice/ (SaveCapriceUseCaseTest, CapricePatternsTest)
│       ├── notification/ (PollNotificationTest)
│       └── domain/ (UsernameRulesTest)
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
- Respeta estrictamente los nombres persistidos en Firestore acordados con iOS (`userId`, `memberIDs`, `requestedBy`, `status`, `createdAt`, `updatedAt`).
- **Patrones de Diseño Implementados (PAMN):**
  - **Factory (`ViewModelFactory`)** en `infrastructure/factory/`: Centraliza la creación e inyección de casos de uso y repositorios hacia los ViewModels.
  - **Builder (`Caprice.Builder`)** en `domain/model/Caprice.kt`: Construcción fluida de caprichos validando obligatoriedad antes de emitir la instancia inmutable.
  - **Chain of Responsibility (`Validator<T>`)** en `domain/validation/`: Eslabones `NotBlankValidator` ➔ `MinLengthValidator` ➔ `DifferentOptionsValidator` para validar formularios de forma desacoplada.
  - **Observer (`StateFlow` / `SharedFlow`)**: Suscripción reactiva de las vistas Compose a los estados de los ViewModels.
  - **Adapter**: Adaptadores concretos en `infrastructure/data/` y `infrastructure/auth/` aislando Firebase de los puertos del dominio.

## 5. Interfaz y experiencia de usuario

- Utiliza Jetpack Compose nativo con tema oscuro y acento lima:
  - `DarkBackground = Color(0xFF0D0D0D)` / `Color(0xFF121212)`
  - `DarkSurface = Color(0xFF1E1E1E)`
  - `LimeGreen = Color(0xFFB8E636)` / `Color(0xFFD4FF00)` con texto en `Color.Black`.
- En `MainActivity`, la barra de navegación inferior (`Bottom Bar`) muestra 3 pestañas: Inicio/Home (`HomeScreen`), Cámara (`CapriceScreen`) y Perfil (`ProfileScreen`).
- En `HomeScreen` (Feed de Amigos):
  - Consulta al entrar las 20 dudas más recientes de los amigos aceptados mediante `GetFriendsCapricesUseCase` y `CapriceViewModel.loadFriendsFeed()`.
  - Recalcula cada 60 segundos la antigüedad relativa (`Ahora`, `Xm`, `Xh`, `Xd`) y la insignia `Activa` / `Cerrada` sin volver a consultar Firestore.
  - Muestra cada tarjeta con `@username`, tipo (*Compra/Plan*), pregunta, foto opcional (`ImageModelHelper` con `LruCache`) y opciones A/B.
  - Al pulsar una tarjeta, abre `ActivePollScreen` con `authorUsername` para ver la cuenta atrás real del amigo sin programar notificaciones locales de autor.
- En `AuthScreen`, representa de forma reactiva las propiedades de `AuthState`: `isSubmitting`, `errorMessage` e `isAuthSuccessful`.
- En `ProfileScreen` ("Perfil · Recuerdos", "Perfil · Estadísticas" y "Perfil · Ajustes"):
  - Carga los datos reales de Firestore mediante `ProfileViewModel` (`GetCapricesUseCase`, `GetAcceptedFriendsUseCase`, `UserProfileRepository`).
  - Muestra el avatar con la inicial pastel del `@username`, la bio editable, y métricas reales calculadas: **dudas** (`state.caprices.size`), **resueltas** (`count`) y **hice caso** (`hiceCasoPercent%`).
  - **Pestaña Recuerdos**: renderiza la cuadrícula de tarjetas de los caprichos reales publicados con sus preguntas, opciones, fotos, distintivos de estado (tick verde / aspa roja), badge `+2` y pie de página *"Ver mis recuerdos"*.
  - **Pestaña Estadísticas**: incluye tarjeta con gráfico circular en Canvas (`DecisionDonutChart`) con porcentaje central y desglose *"Hice caso de mis amigos en X de Y dudas"*, y tarjeta *"Mis categorías"* con desglose circular en 4 tipos (*Compras*, *Planes*, *Ropa* y *Otros*).
  - Permite visualizar tanto el perfil propio como el perfil de un amigo (al seleccionarlo desde "Tu gente"), mostrando en el perfil de amigo un botón `<` de vuelta y ocultando los ajustes de cuenta privados.
  - Hoja inferior `ModalBottomSheet` de Ajustes (`⚙`): acceso a *Editar perfil*, *Amigos* (contador reactivo), *Notificaciones* (abre la pantalla nativa de ajustes de notificaciones del sistema de la app con `Settings.ACTION_APP_NOTIFICATION_SETTINGS`), *Privacidad* (lista de usuarios bloqueados con botón *Desbloquear* y eliminación permanente de cuenta), *Idioma* y *Cerrar sesión*.
- En `AddFriendScreen` ("Tu gente"), gestiona la búsqueda en tiempo real integrada, el listado de solicitudes pendientes con contador, la lista de amigos aceptados con iniciales en tonos pastel y navegación al perfil del amigo (`onViewProfile`), el menú desplegable para eliminar amigos o bloquear usuarios, el botón "Invitar a un amigo" para compartir la invitación con el `@username` del usuario, y el pie de privacidad ("Sin seguidores públicos. Sin desconocidos.").
- En `ActivePollScreen`, la cuenta atrás está configurada a **5 minutos** (`5 * 60 * 1000L`) sincronizados con `caprice.timestamp`. El ciclo de notificaciones gestiona dos alertas locales cuando la duda es propia: inicio inmediato al publicar la duda ("¡Duda en marcha! ⏳") y cierre a los 5 minutos exactos ("¡Votación cerrada!"), disparada en primer plano o en segundo plano con `AlarmManager`, solicitando el permiso en tiempo de ejecución en Android 13+ (`POST_NOTIFICATIONS`).
- Las vistas Compose hijas deben ser *stateless* respecto a la navegación: delegan eventos mediante funciones lambda / callbacks (`onNavigateBack`, `onTimerFinished`, `onGoHome`, `onNavigateToFriends`, `onViewProfile`).

## 6. Validación, pruebas y ejecución

La base Android contiene estas validaciones clave:

- `UsernameRules.normalize` elimina espacios exteriores, retira `@` inicial y convierte a minúsculas.
- `UsernameRules.isValid` normaliza el texto y valida de 3 a 20 caracteres alfanuméricos en minúscula y guiones bajos (`^[a-z0-9_]{3,20}$`), unificado con iOS.
- `AuthViewModel` comprueba formato de correo electrónico, contraseña mínima de 6 caracteres y que la fecha de nacimiento no sea futura.
- `CapriceScreen` valida el formulario con la cadena **Chain of Responsibility** (`domain/validation`) y construye el modelo mediante `Caprice.Builder`.

Para compilar y ejecutar las pruebas unitarias localmente con Gradle (sin necesidad de emulador):
```bash
./gradlew testDebugUnitTest
```

## 7. Seguridad y tratamiento de datos

- El archivo `app/google-services.json` y `local.properties` contienen credenciales y configuración local sensibles. Deben permanecer **estrictamente ignorados por Git** en `.gitignore`.
- La autenticación de Google se gestiona mediante Google Credential Manager.
- En `AuthViewModel` y `ProfileViewModel`, `signOut()` y `deleteAccount()` cancelan activamente los escuchadores (`friendshipViewModel.stopListening()`) antes de revocar el token en Firebase para evitar excepciones `PERMISSION_DENIED`.
- `FriendshipViewModel.listenToIncomingRequests` conserva el `listeningUserId` activo durante la sesión para evitar duplicar escuchadores al navegar entre pantallas.
- En `FirestoreUserProfileRepository.saveProfile`, la reserva del username y la escritura del perfil se ejecutan atómicamente mediante una **transacción de Firestore (`db.runTransaction`)**, verificando que `usernames/{username}` no esté ocupado por otro UID.
- `FirestoreFriendshipRepository` omite documentos mal formados al escuchar amistades, ejecuta `sendFriendRequest`, `updateFriendshipStatus`, `removeFriendship` y `blockUser` dentro de transacciones de Firestore comprobando bloqueos en ambos sentidos (`userBlocks/{blockerId}/blockedUsers/{blockedUserId}`), y permite consultar y desbloquear usuarios mediante `getBlockedUserIds` y `unblockUser`.
- `GetIncomingFriendRequestsUseCase` y `GetAcceptedFriendsUseCase` omiten las relaciones bloqueadas o cuyo perfil asociado no exista en `users/{uid}`, y propagan errores reales de consulta, red o permisos mediante `.getOrThrow()`.
- `FirestoreCapriceRepository.getCaprices` prioriza la lectura desde el servidor (`Source.SERVER`) y dispone de fallback automático sin índice compuesto (consulta simple por `userId` y ordenación en memoria por `timestamp` descendente) para evitar errores `FAILED_PRECONDITION`.

## 8. Documentación y entrega de cambios

- Mantén sincronizado este repositorio con el flujo de trabajo de Git acordado en [git-workflow.md](../development/git-workflow.md):
  - `main`: Versiones estables.
  - `develop`: Rama de integración principal.
  - Cinco ramas funcionales acordadas: `feature/authentication`, `feature/friendships`, `feature/caprices`, `feature/voting`, `feature/profile`.
- **Actualización obligatoria del Roadmap y Documentación Compartida:**
  - La única hoja de ruta oficial del proyecto es [shared-docs/roadmaps/ROADMAP.md](../roadmaps/ROADMAP.md) (no crear un `ROADMAP.md` duplicado en la raíz del repositorio Android).
  - Al finalizar cualquier tarea de desarrollo o al sincronizar avances con `caprichometro_ios`, el agente **DEBE OBLIGATORIAMENTE**:
    1. Verificar el estado real de ambos repositorios (`Caprichometro-Android` y `caprichometro_ios`) y actualizar `shared-docs/roadmaps/ROADMAP.md` tachando lo completado y manteniendo al día las tareas pendientes de cada plataforma.
    2. Actualizar esta guía (`android.md`) y los esquemas de flujo en `shared-docs/architecture/modules/` (añadiendo siempre junto al nombre de cada clase una breve descripción de su función).
- **Tareas pendientes actuales en Android para cerrar la Fase 3 (`feature/caprices`):**
  1. **Cámara nativa (`TakePicture` + `FileProvider`):** Selector dual Cámara / Galería en `CapriceScreen.kt`.
  2. **Aviso local en directo de caprichos de amigos (`ObserveFriendCapricesUseCase`):** Detectar nuevas dudas de amigos aceptados mientras la app está abierta y lanzar la notificación *"¡@usuario ha subido un capricho!"*.
  3. **Recuperación al abrir la app del último capricho pendiente por amigo + Historial local (`CapriceNotificationHistoryRepository`):** Consultar el último capricho (`limit = 1`) de cada amigo al volver a la app y avisar una vez si no estaba en el historial local de `SharedPreferences`.
  4. **Apertura exacta por `capriceId` al pulsar cualquier notificación (`GetNotificationCapriceUseCase` + `CapriceDetailsRepository`):** Pasar `EXTRA_CAPRICE_ID` y `EXTRA_RECIPIENT_USER_ID` en los `PendingIntent` y cargar el documento exacto desde Firestore en `onCreate` / `onNewIntent`.
  5. **Etiquetas de tiempo restante y cierre en Feed y Detalle:** Mostrar `Quedan X min` / `Cerró hace X min` en `HomeScreen.kt` y la hora de cierre en `ActivePollScreen.kt`.
- **Commits atómicos y regla estricta de prefijos (Conventional Commits en inglés):**
  - Haz commits pequeños y atómicos: un único cambio lógico por commit, sin mezclar distintas funcionalidades ni incluir la actualización del submódulo dentro de un commit de código.
  - En el repositorio de documentación (`caprichometro_docs` / submódulo `shared-docs/`), **TODOS los commits deben llevar siempre el prefijo `docs:`** (por ejemplo, `docs: update shared roadmap and Android guide`), **nunca `feat:`, `fix:` ni `refactor:`**.
  - En el repositorio de la aplicación (`Caprichometro-Android`), si un commit solo actualiza la referencia del submódulo o archivos Markdown, debe usar `docs:` (o `chore:` para ajustes de configuración). Reserva `feat:`, `fix:`, `refactor:` y `test:` exclusivamente para cambios de código y pruebas de la aplicación.

## 9. Verificación de cambios (obligatorio)

Antes de dar por finalizada cualquier tarea en Android, debe verificarse:

1. Que las capas respeten la regla de dependencia de la Arquitectura Hexagonal.
2. Que no se rompa la compatibilidad con iOS en Firestore.
3. Que la suite de pruebas unitarias compile y pase limpiamente (`./gradlew testDebugUnitTest`).
4. Que se hayan actualizado `shared-docs/roadmaps/ROADMAP.md`, `shared-docs/agent-guides/android.md` y los esquemas de `shared-docs/architecture/modules/` afectados.
5. Que no se incluyan archivos generados en Git y que los commits sean atómicos y usen `docs:` para documentación.
