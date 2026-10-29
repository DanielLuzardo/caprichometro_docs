# android.md — Caprichómetro para Android

Instrucciones específicas de Kotlin, Jetpack Compose, Gradle y Android Studio. Se utilizan junto con [common.md](common.md), donde se recogen los acuerdos compartidos.

## 1. Descripción y objetivo del proyecto

La aplicación Android utiliza Kotlin nativo, Jetpack Compose (Material 3), el SDK de Firebase para Android (Firebase Authentication y Cloud Firestore) y Google Credential Manager para el inicio de sesión con Google. Su punto de entrada es `MainActivity` con `ComponentActivity` y ciclo de vida de Jetpack Compose.

La base revisada incluye `AuthViewModel`, `FriendshipViewModel` y `CapriceViewModel`, junto con sus respectivos casos de uso y repositorios bajo Arquitectura Hexagonal. El siguiente trabajo asignado a Android es incorporar fotos reales, la cuenta atrás real con sincronización de votos entre amigos y el veredicto en tiempo real; actualmente esas funciones de votación utilizan temporizadores y datos locales simulados (mock).

## 2. Reglas generales para modificar el código

- Conserva el ciclo de vida de Jetpack Compose y la inicialización de dependencias en `MainActivity`.
- Mantén las versiones de Gradle (`build.gradle.kts`, `settings.gradle.kts`, `gradle/libs.versions.toml`). Al añadir una dependencia, comprueba que se agregue en el catálogo de versiones y en el bloque `dependencies` correspondiente.
- Respeta los niveles de API de Android: `compileSdk = 34`, `minSdk = 26`, `targetSdk = 34`.
- Respeta estrictamente la **Arquitectura Hexagonal (Ports & Adapters)**:
  - La capa `domain` **NO** debe importar librerías de Android (`android.*`, `androidx.*`) ni de Firebase (`com.google.firebase.*`).
  - La capa `application` solo coordina casos de uso interactuando con los puertos (interfaces) del dominio.
  - La capa `infrastructure` contiene las implementaciones reales de datos, autenticación y la interfaz de usuario en Compose.

## 3. Estructura del proyecto

En el repositorio independiente `Caprichometro-Android`, la organización actual es:

```text
app/
├── src/
│   ├── main/
│   │   ├── AndroidManifest.xml
│   │   ├── java/com/example/caprichometro/
│   │   │   ├── domain/
│   │   │   │   ├── model/ (Caprice, User, UserProfile, UsernameRules, IncomingFriendRequest)
│   │   │   │   ├── repository/ (AuthRepository, CapriceRepository, UserProfileRepository)
│   │   │   │   └── friendship/ (Friendship, FriendshipStatus, FriendshipRepository)
│   │   │   ├── application/usecase/
│   │   │   │   ├── auth/ (SignInUseCase, RegisterUseCase, SignInWithGoogleUseCase, SignOutUseCase, DeleteAccountUseCase, GetCurrentUserUseCase)
│   │   │   │   ├── friendship/ (SearchUserByUsernameUseCase, SendFriendRequestUseCase, GetIncomingFriendRequestsUseCase, RespondToFriendRequestUseCase, GetAcceptedFriendsUseCase)
│   │   │   │   └── (SaveCapriceUseCase, GetCapricesUseCase)
│   │   │   └── infrastructure/
│   │   │       ├── auth/ (FirebaseAuthRepository)
│   │   │       ├── data/ (FirestoreCapriceRepository, FirestoreFriendshipRepository, FirestoreUserProfileRepository)
│   │   │       └── ui/
│   │   │           ├── auth/ (AuthScreen, AuthViewModel)
│   │   │           ├── friendship/ (AddFriendScreen, FriendshipViewModel)
│   │   │           ├── (CapriceScreen, ActivePollScreen, ResultScreen, CapriceViewModel)
│   │   │           └── theme/ (Color, Theme, Type)
│   │   └── res/ (drawables, values, xml)
│   └── test/java/com/example/caprichometro/
│       ├── auth/ (AuthViewModelTest, AuthUseCasesTest)
│       ├── friendship/ (FriendshipUseCasesTest)
│       ├── caprice/ (SaveCapriceUseCaseTest)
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
- Evita llamadas bloqueantes en el hilo principal (`Dispatchers.Main`); delega operaciones de E/S pesadas a `Dispatchers.IO` o a las tareas asíncronas de Firebase (`await()`).
- Respeta estrictamente los nombres persistidos en Firestore acordados con iOS (`userId`, `memberIDs`, `requestedBy`, `status`, `createdAt`, `updatedAt`).

## 5. Interfaz y experiencia de usuario

- Utiliza Jetpack Compose nativo con tema oscuro y acento lima:
  - `DarkBackground = Color(0xFF121212)`
  - `DarkSurface = Color(0xFF1E1E1E)`
  - `LimeGreen = Color(0xFFD4FF00)` con texto en `Color.Black`.
- En `AuthScreen`, representa de forma reactiva las propiedades de `AuthState`: `isSubmitting`, `errorMessage` e `isAuthSuccessful`.
- En `AddFriendScreen`, gestiona la búsqueda en tiempo real, el listado de solicitudes pendientes y la lista de amigos aceptados.
- Las vistas Compose hijas deben ser *stateless* respecto a la navegación: delegan eventos mediante funciones lambda / callbacks (`onNavigateBack`, `onTimerFinished`, etc.).
- Las vistas previas (`@Preview`) de Compose deben instanciar composables con datos ficticios o estados fijos sin depender de conexiones activas a Firebase.

## 6. Validación, pruebas y ejecución

La base Android contiene estas validaciones clave:

- `UsernameRules.normalize` elimina espacios exteriores, retira `@` inicial y convierte a minúsculas.
- `UsernameRules.isValid` valida de 3 a 15 caracteres alfanuméricos y guiones bajos (`^[a-zA-Z0-9_]{3,15}$`).
- Validación de email con `android.util.Patterns.EMAIL_ADDRESS`, contraseña mínima de 6 caracteres y comprobación de que la fecha de nacimiento no sea futura.
- Prevención de duplicados de amistad y validación de disponibilidad de username en Firestore antes de registrar.

La suite de pruebas unitarias se ubica en `app/src/test/` y utiliza **JUnit 5 / JUnit 4**, **MockK** y **kotlinx-coroutines-test**:
- `AuthUseCasesTest`: Valida flujos de registro, colisiones de nombre, inicio con Google y borrado de cuenta.
- `AuthViewModelTest`: Valida el comportamiento del ViewModel, auto-login y cierre de sesión.
- `FriendshipUseCasesTest`: Valida el filtrado de solicitudes entrantes, respuestas (aceptar/rechazar) y listado de amigos.
- `SaveCapriceUseCaseTest`: Valida el guardado de caprichos en el repositorio.
- `UsernameRulesTest`: Valida la normalización y expresiones regulares del nombre de usuario.

Para compilar y ejecutar pruebas unitarias con Gradle (no se requiere emulador):
```bash
./gradlew testDebugUnitTest
```

## 7. Seguridad y tratamiento de datos

- El archivo `app/google-services.json` y `local.properties` contienen credenciales y configuración local sensibles. Deben permanecer **estrictamente ignorados por Git** en `.gitignore`.
- La autenticación de Google se gestiona mediante Google Credential Manager y `GoogleIdTokenCredential` usando el `WEB_CLIENT_ID` inyectado por BuildConfig.
- En `AuthViewModel`, el método `signOut()` y `deleteAccount()` cancelan activamente los escuchadores en tiempo real (`friendshipViewModel.stopListening()`) antes de revocar el token en Firebase, evitando excepciones de tipo `PERMISSION_DENIED`.
- En `FirestoreUserProfileRepository`, la reserva de nombre de usuario y el perfil de usuario se guardan atómicamente en un `batch` de Firestore (`users/{uid}` y `usernames/{username}`).
- El inicio de sesión con Google verifica si el usuario ya existe en Firestore; si es nuevo, deriva un `@username` válido sin colisiones y crea su documento automáticamente.

## 8. Documentación y entrega de cambios

- Mantén sincronizado este repositorio con el flujo de trabajo de Git acordado en [git-workflow.md](../development/git-workflow.md):
  - `main`: Versiones estables.
  - `develop`: Rama de integración principal.
  - Cinco ramas funcionales acordadas: `feature/authentication`, `feature/friendships`, `feature/caprices`, `feature/voting`, `feature/profile`.
- Los mensajes de commit se escriben en **inglés** usando **Conventional Commits** (`feat:`, `fix:`, `test:`, `docs:`, `chore:`, `refactor:`).
- Las modificaciones en contratos de datos compartidos deben actualizarse en `shared-docs/architecture/firebase-data-contract.md` antes de aplicarse en código.

## 9. Verificación de cambios (obligatorio)

Antes de dar por finalizada cualquier tarea en Android, debe verificarse:

1. Que las capas respeten la regla de dependencia de la Arquitectura Hexagonal.
2. Que no se rompa la compatibilidad con iOS en Firestore (fechas con `Date` / `Timestamp`, arrays con `memberIDs`, estados en minúsculas).
3. Que la suite de pruebas unitarias compile y pase limpiamente (`./gradlew testDebugUnitTest`).
4. Que no se incluyan archivos generados (`build/`, `.gradle/`, `local.properties`, `google-services.json`).
