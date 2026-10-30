# android.md — Caprichómetro para Android

Instrucciones específicas de Kotlin, Jetpack Compose, Gradle y Android Studio. Se utilizan junto con [common.md](common.md), donde se recogen los acuerdos compartidos.

## 1. Descripción y objetivo del proyecto

La aplicación Android utiliza Kotlin nativo, Jetpack Compose (Material 3), el SDK de Firebase para Android (Firebase Authentication y Cloud Firestore) y Google Credential Manager para el inicio de sesión con Google. Su punto de entrada es `MainActivity` con `ComponentActivity` y ciclo de vida de Jetpack Compose.

La base revisada incluye `AuthViewModel`, `FriendshipViewModel` y `CapriceViewModel`, junto con sus respectivos casos de uso y repositorios bajo Arquitectura Hexagonal. El siguiente trabajo asignado a Android es incorporar fotos reales, la cuenta atrás real con sincronización de votos entre amigos y el veredicto en tiempo real; actualmente esas funciones de votación utilizan temporizadores y datos locales simulados (mock).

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
│   │   │   │   ├── model/ (Caprice con Builder, User, UserProfile, UsernameRules, IncomingFriendRequest)
│   │   │   │   ├── validation/ (Validator, BaseValidator, ValidationResult, CapriceValidators - Chain of Responsibility)
│   │   │   │   ├── repository/ (AuthRepository, CapriceRepository, UserProfileRepository)
│   │   │   │   └── friendship/ (Friendship, FriendshipStatus, FriendshipRepository)
│   │   │   ├── application/usecase/
│   │   │   │   ├── auth/ (SignInUseCase, RegisterUseCase, SignInWithGoogleUseCase, SignOutUseCase, DeleteAccountUseCase, GetCurrentUserUseCase)
│   │   │   │   ├── friendship/ (SearchUserByUsernameUseCase, SendFriendRequestUseCase, GetIncomingFriendRequestsUseCase, RespondToFriendRequestUseCase, GetAcceptedFriendsUseCase)
│   │   │   │   └── (SaveCapriceUseCase, GetCapricesUseCase)
│   │   │   └── infrastructure/
│   │   │       ├── auth/ (FirebaseAuthRepository)
│   │   │       ├── data/ (FirestoreCapriceRepository, FirestoreFriendshipRepository, FirestoreUserProfileRepository)
│   │   │       ├── factory/ (ViewModelFactory - Patrón Creacional Factory)
│   │   │       └── ui/
│   │   │           ├── auth/ (AuthScreen, AuthViewModel)
│   │   │           ├── friendship/ (AddFriendScreen, FriendshipViewModel)
│   │   │           ├── (CapriceScreen, ActivePollScreen, ResultScreen, CapriceViewModel)
│   │   │           └── theme/ (Color, Theme, Type)
│   │   └── res/ (drawables, values, xml)
│   └── test/java/com/example/caprichometro/
│       ├── auth/ (AuthViewModelTest, AuthUseCasesTest)
│       ├── friendship/ (FriendshipUseCasesTest)
│       ├── caprice/ (SaveCapriceUseCaseTest, CapricePatternsTest)
│       └── domain/ (UsernameRulesTest)
shared-docs/ (submódulo git a caprichometro_docs)
```

## 4. Patrones de Diseño Implementados (PAMN)

El proyecto incorpora patrones de diseño clásicos (GoF) en consonancia con la asignatura:

1. **Patrón Creacional - Factory (`ViewModelFactory`)**:
   - Ubicación: `infrastructure/factory/ViewModelFactory.kt`.
   - Propósito: Centraliza la creación e inyección de casos de uso y repositorios hacia los ViewModels, limpiando `MainActivity` y desacoplando la UI de los detalles de infraestructura.
2. **Patrón Creacional - Builder (`Caprice.Builder`)**:
   - Ubicación: `domain/model/Caprice.kt`.
   - Propósito: Construcción fluida y desacoplada de caprichos con validación de obligatoriedad antes de emitir la instancia inmutable.
3. **Patrón de Comportamiento - Chain of Responsibility (`Validator<T>`)**:
   - Ubicación: `domain/validation/`.
   - Eslabones: `NotBlankValidator` ➔ `MinLengthValidator` ➔ `DifferentOptionsValidator`.
   - Propósito: Desacopla la lógica de validación de los formularios de la interfaz gráfica y de los casos de uso.
4. **Patrón de Comportamiento - Observer (`StateFlow` / `SharedFlow`)**:
   - Ubicación: Capa `presentation` (`AuthViewModel`, `CapriceViewModel`, `FriendshipViewModel`).
   - Propósito: Notificación reactiva de cambios de estado hacia los Composables de Jetpack Compose.
5. **Patrón Estructural - Adapter (Arquitectura Hexagonal)**:
   - Ubicación: `infrastructure/data/` y `infrastructure/auth/`.
   - Propósito: Adaptadores tecnológicos concretos que implementan los puertos de dominio aislando Firebase.

## 5. Convenciones de código

- Usa `UpperCamelCase` para clases, interfaces y objetos en Kotlin, y `lowerCamelCase` para propiedades, funciones y parámetros.
- Prefiere `data class` para modelos inmutables del dominio, `enum class` para estados cerrados (`FriendshipStatus`), y `interface` para los puertos del dominio.
- Aplica el patrón **UDF (Unidirectional Data Flow)** en la capa de presentación:
  - Los `ViewModel` exponen un único `StateFlow<UiState>` inmutable hacia la vista.
  - Las actualizaciones de estado se realizan de forma atómica con `_state.update { it.copy(...) }`.
- Maneja operaciones asíncronas con Corrutinas de Kotlin (`suspend`, `viewModelScope`, `Flow`).
- Devuelve `Result<T>` en las operaciones de repositorio y casos de uso que puedan fallar, permitiendo un manejo de errores funcional con `.fold(onSuccess, onFailure)`.
- Evita llamadas bloqueantes en el hilo principal (`Dispatchers.Main`); delega operaciones de E/S pesadas a `Dispatchers.IO` o a las tareas asíncronas de Firebase (`await()`).
- Respeta estrictamente los nombres persistidos en Firestore acordados con iOS (`userId`, `memberIDs`, `requestedBy`, `status`, `createdAt`, `updatedAt`).

## 6. Interfaz y experiencia de usuario

- Utiliza Jetpack Compose nativo con tema oscuro y acento lima:
  - `DarkBackground = Color(0xFF121212)`
  - `DarkSurface = Color(0xFF1E1E1E)`
  - `LimeGreen = Color(0xFFD4FF00)` con texto en `Color.Black`.
- En `AuthScreen`, representa de forma reactiva las propiedades de `AuthState`: `isSubmitting`, `errorMessage` e `isAuthSuccessful`.
- En `AddFriendScreen`, gestiona la búsqueda en tiempo real, el listado de solicitudes pendientes y la lista de amigos aceptados.
- Las vistas Compose hijas deben ser *stateless* respecto a la navegación: delegan eventos mediante funciones lambda / callbacks (`onNavigateBack`, `onTimerFinished`, etc.).
- Las vistas previas (`@Preview`) de Compose deben instanciar composables con datos ficticios o estados fijos sin depender de conexiones activas a Firebase.

## 7. Validación, pruebas y ejecución

La base Android contiene estas validaciones clave:

- `UsernameRules.normalize` elimina espacios exteriores, retira `@` inicial y convierte a minúsculas.
- `UsernameRules.isValid` valida de 3 a 15 caracteres alfanuméricos y guiones bajos (`^[a-zA-Z0-9_]{3,15}$`).
- Validación de email, longitud mínima de contraseña y fecha de nacimiento válida.
- Validación de formulario con **Chain of Responsibility** (`domain/validation`).
- Construcción de modelos con **Builder** (`Caprice.Builder`).
- Creación de dependencias con **Factory** (`ViewModelFactory`).

La suite de pruebas unitarias se ubica en `app/src/test/` y utiliza **JUnit 5**, **MockK** y **AssertJ**:
- `AuthUseCasesTest`: Valida flujos de autenticación.
- `AuthViewModelTest`: Valida ViewModels y auto-login.
- `FriendshipUseCasesTest`: Valida solicitudes y amigos.
- `SaveCapriceUseCaseTest`: Valida guardado de caprichos con el Builder.
- `CapricePatternsTest`: Valida unitariamente el patrón **Builder** y la cadena **Chain of Responsibility**.
- `UsernameRulesTest`: Valida normalización y regex.

## 8. Seguridad y tratamiento de datos

- El archivo `app/google-services.json` y `local.properties` contienen credenciales y configuración local sensibles. Deben permanecer **estrictamente ignorados por Git** en `.gitignore`.
- La autenticación de Google se gestiona mediante Google Credential Manager.
- En `AuthViewModel`, `signOut()` y `deleteAccount()` cancelan activamente los escuchadores (`friendshipViewModel.stopListening()`) antes de revocar el token en Firebase para evitar errores `PERMISSION_DENIED`.
- En `FirestoreUserProfileRepository`, la reserva de nombre de usuario y el perfil de usuario se guardan atómicamente en un batch de Firestore.

## 9. Verificación de cambios (obligatorio)

Antes de dar por finalizada cualquier tarea en Android, debe verificarse:

1. Que las capas respeten la regla de dependencia de la Arquitectura Hexagonal.
2. Que no se rompa la compatibilidad con iOS en Firestore.
3. Que la suite de pruebas unitarias compile y pase limpiamente (`./gradlew testDebugUnitTest`).
4. Que no se incluyan archivos generados en Git.
