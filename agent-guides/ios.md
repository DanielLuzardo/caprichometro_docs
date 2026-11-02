# ios.md — Caprichómetro para iOS

Instrucciones específicas de Swift, SwiftUI y Xcode. Se utilizan junto con [common.md](common.md), donde se recogen los acuerdos compartidos.

## 1. Descripción y objetivo del proyecto

La aplicación iOS utiliza Swift, SwiftUI, el SDK Firebase para Apple y Google Sign-In. Su entrada es `CaprichometroApp`, con `AppDelegate` adaptado al ciclo de vida SwiftUI.

La base revisada incluye `AuthViewModel`, `SearchUserViewModel`, `FriendRequestsViewModel` y `CapriceViewModel`, junto con sus casos de uso y composición. Las solicitudes y los amigos se actualizan durante la sesión, y el icono de amigos muestra el número de solicitudes pendientes. Las fotos y la cuenta atrás de los caprichos todavía no están implementadas en esta base.

## 2. Reglas generales para modificar el código

- Conserva el ciclo de vida SwiftUI y la conexión existente entre `CaprichometroApp` y `AppDelegate`.
- Mantén las versiones del proyecto Xcode y `Package.resolved`. Al añadir un producto de un paquete, comprueba que está enlazado al target que lo utiliza; descargar el paquete no añade por sí solo todos sus productos.
- Respeta la firma, el equipo de desarrollo, el deployment target y los ajustes personales de Xcode existentes.
- Al crear archivos Swift, verifica que pertenecen al target de aplicación o de pruebas correspondiente.

## 3. Estructura del proyecto

En el repositorio iOS separado, `Caprichometro.xcodeproj` está en la raíz. La organización actual es:

```text
Caprichometro.xcodeproj
Caprichometro/
├── Domain/
│   ├── Authentication/
│   ├── UserProfile/
│   ├── Friendship/
│   └── Caprice/
├── Application/
│   ├── Authentication/
│   ├── UserProfile/
│   ├── Friendship/
│   └── Caprice/
└── Infrastructure/
    ├── App/
    │   ├── Bootstrap/
    │   └── Composition/
    ├── Authentication/
    ├── UserProfile/
    ├── Caprice/
    └── Presentation/
        ├── Authentication/
        ├── Session/
        ├── Friendship/
        └── Caprice/
CaprichometroTests/
```

- `Infrastructure/App/Composition` contiene `AuthComposition`, `UserProfileComposition` y `CapriceComposition`.
- `Application/Friendship/ObserveFriendshipsUseCase.swift` expone la observación de relaciones mediante el puerto `FriendshipRepository`.
- `Infrastructure/App/Bootstrap` contiene `CaprichometroApp` y `AppDelegate`.
- `SearchUserView` y `SearchUserViewModel` están en `Infrastructure/UserProfile`.
- `FirestoreFriendshipRepository` está en `Infrastructure/Presentation/Friendship`.
- `LoadIncomingFriendRequestsUseCase` está en `Domain/Friendship`, aunque corresponde por responsabilidad a `Application`.
- `CaprichometroTests/TestDoubles.swift` contiene los dobles usados por las pruebas.

## 4. Convenciones de código

- Usa `UpperCamelCase` para tipos y archivos Swift, y `lowerCamelCase` para propiedades y métodos.
- Prefiere `struct` para modelos de valor, `enum` para estados y errores, y `protocol` para los puertos del dominio. Las declaraciones de requisitos de protocolo no llevan un cuerpo de implementación.
- Actualiza el estado observable de interfaz en `@MainActor` y usa `async/await` para las operaciones asíncronas.
- La base utiliza `@Observable` y estado SwiftUI. Mantén ese patrón en los flujos existentes, sin mezclarlo innecesariamente con `ObservableObject` o Combine.
- Usa `defer` para restablecer propiedades como `isSubmitting` al terminar una operación.
- Respeta las etiquetas Swift actuales, especialmente `username:` y `createdAt:`; corrige el uso de `cretedAt` si aparece en una llamada o declaración.
- Los `switch` sobre enums propios deben ser exhaustivos. Al ampliar un enum de error, revisa su conversión a mensajes.
- Evita `as!` y desempaquetados con `!` en la lectura de datos y la composición de dependencias.

## 5. Interfaz y experiencia de usuario

- En `AuthView`, representa las propiedades actuales de `AuthViewModel`: `isCheckingSession`, `isSubmitting`, `invalidField`, `errorMessage` y `signOutError`.
- Conserva la relación entre `invalidField` y el foco del formulario SwiftUI para señalar el campo que necesita corrección.
- `ContentView` mantiene una instancia de `FriendRequestsViewModel` durante la sesión y la comparte mediante `.environment`. `SearchUserView` y el botón `FriendsToolbarButton` la obtienen con `@Environment`; la pantalla de solicitudes recibe esa misma instancia como parámetro.
- `FriendsToolbarButton`, definido en `LoggedInView.swift`, observa `requests.count` y dibuja el contador rojo sobre el icono. Con cero solicitudes se oculta; el texto de accesibilidad comunica la cantidad. El indicador no abre otra escucha.
- La pantalla de amigos compartirá la opción **Invitar a un amigo** mediante `ShareLink` o `UIActivityViewController`, difundiendo el mensaje de invitación con el `@username` de la sesión activa para que sus amigos puedan localizarlo en la app.
- **Diseño acordado de Perfil, Ajustes y Barra Inferior** (ya implementado en Android, pendiente de alinear en iOS):
  - **Barra de navegación inferior (Bottom Bar)**: 3 pestañas sobre fondo oscuro (`#0D0D0D`): *Inicio/Home* (icono casa), *Crear Capricho* (icono cámara central) y *Perfil* (icono persona en verde lima cuando está seleccionado).
  - **Pantalla de Perfil (`Perfil · Recuerdos` y `Perfil · Estadísticas`)**:
    - Conecta con Firestore mediante `GetCapricesUseCase` (colección `caprices` filtrada por `userId`), `ObserveFriendshipsUseCase` (para amigos aceptados) y `UserProfileRepository`.
    - Muestra métricas reales calculadas: **dudas** (`caprices.count`), **resueltas** y **hice caso** (`%`).
    - Cuadrícula de Recuerdos: renderiza las dudas del usuario con sus dos opciones, distintivos de estado (tick verde / aspa roja), badge `+2` y pie de pantalla *"Ver mis recuerdos"*.
    - Pestaña de Estadísticas: reproduce el diseño de la dona porcentual (*"Hice caso de mis amigos en X de Y dudas"*) y el bloque *"Mis categorías"* con desglose circular en 4 categorías (*Compras*, *Planes*, *Ropa* y *Otros*).
    - Soporta ver perfiles de amigos: al pulsar sobre cualquier amigo en la lista de amigos (`FriendsView`), se navega a `ProfileView(targetUserId:)` con botón de regreso `<`. En estadísticas propias se habilita botón `<` para regresar a la cuadrícula y botón de menú (`⋮`).
    - Icono de engranaje (`⚙`) visible en la cuadrícula del perfil propio para abrir la hoja de Ajustes.
  - **Hoja inferior de Ajustes (`Perfil · Ajustes`)**: `.sheet` oscura desplegada desde el icono `⚙` con las opciones: *Editar perfil*, *Amigos* (navega a la vista "Tu gente"), *Notificaciones*, *Privacidad* (lista de usuarios bloqueados leyendo `userBlocks/{blockerId}/blockedUsers` y botón *Desbloquear* que elimina `userBlocks/{blockerId}/blockedUsers/{blockedUserId}` sin modificar `friendships`), *Idioma* y *Cerrar sesión* (en rojo).
- Las previews deben recibir ViewModels y repositorios ficticios. Abrir una preview no debe iniciar autenticación ni operaciones contra Firebase real.

## 6. Validación, pruebas y ejecución

La base iOS revisada contiene estas validaciones:

- `UsernameRules.normalize` elimina espacios exteriores, retira un `@` inicial y convierte a minúsculas.
- `UsernameRules.isValid` admite de 3 a 20 caracteres: letras ASCII minúsculas, números y `_`.
- `AuthViewModel` comprueba el formato del correo y exige al menos seis caracteres de contraseña durante el registro.
- `CapriceViewModel` valida los campos del formulario y la existencia de una sesión antes de guardar la pregunta y las dos opciones.

Las pruebas de comportamiento actuales utilizan principalmente XCTest: `UsernameRulesTests`, `RegisterUserUseCaseTests`, `AuthUseCasesTests`, `AuthViewModelTests`, `SaveCapriceUseCaseTests`, `LoadIncomingFriendRequestsUseCaseTests`, `FirestoreFriendshipDecodingTests`, `FriendshipActionsTests` y `BlockUserTests`. También hay un archivo inicial con Swift Testing. Conserva las suites existentes y evita migrarlas como parte de un cambio no relacionado.

Última ejecución de tests verificada, el 30 de octubre de 2026: **56 pruebas superadas y 0 fallos** en el simulador iPhone 17 con iOS 27.2. Este resultado es anterior a la incorporación de la escucha en tiempo real y del contador. Los tests de estos cambios están pendientes. Los dobles de repositorio y los constructores de ViewModels de las pruebas todavía deben adaptarse a `observeFriendships` y `observeUseCase`.

Comprobación manual del 31 de octubre de 2026: se recompiló y ejecutó la app en un iPhone con iOS 27.2 y se confirmó que el icono mostraba una solicitud pendiente. Esta comprobación no verifica todos los flujos entre Android e iOS.

Para compilar y ejecutar pruebas, localiza el proyecto y sus esquemas actuales. En Xcode, usa **Product > Build** (`⌘B`) y **Product > Test** (`⌘U`) con el target y destino adecuados. Si utilizas `xcodebuild`, descubre antes el esquema y un destino disponible; no presupongas un UUID de simulador ni el nombre de un dispositivo concreto.

Un fallo al arrancar el simulador o un problema de codesigning puede impedir la ejecución aunque la lógica compile. Identifica el destino y el error de Xcode antes de modificar el código de la aplicación.

## 7. Seguridad y tratamiento de datos

- `AppDelegate` ejecuta `FirebaseApp.configure()` y `CaprichometroApp` lo conecta mediante `@UIApplicationDelegateAdaptor`. Conserva una única inicialización.
- Mantén `GoogleService-Info.plist` asociado al target de app y el tratamiento de `.onOpenURL` mediante `GIDSignIn.sharedInstance.handle(url)`.
- En `AuthViewModel`, limpia `password` al completar la autenticación y al cerrar sesión. Maneja `AuthenticationError.cancelled` sin mostrarlo como un fallo de acceso.
- La reserva del username se implementa en `FirestoreUserProfileRepository.save` mediante una transacción. El acceso social actual no completa automáticamente el perfil Firestore.
- `FirestoreFriendshipRepository` omite documentos mal formados al leer solicitudes y amigos aceptados. `LoadIncomingFriendRequestsUseCase` omite las relaciones cuyo perfil falte o lance `invalidUserProfileData`; conserva el orden de las solicitudes y de los amigos. Los demás errores se propagan al ViewModel y cargar una lista no modifica Firestore.
- `observeFriendships(for:)` devuelve `AsyncThrowingStream<[Friendship], Error>` y usa `query.snapshots` del SDK instalado. Conserva la actualización más reciente y cancela la tarea del adaptador al terminar el flujo. `ObserveFriendshipsUseCase` comprueba el UID y delega en el puerto.
- El ViewModel prepara ambas listas a partir de cada actualización mediante `incomingRequests(from:for:)` y `friends(from:for:)`. Esos métodos reutilizan las relaciones recibidas y consultan los perfiles y bloqueos necesarios. Los métodos de carga puntual siguen disponibles.
- `ContentView` inicia la observación con `.task(id: isLoggedIn)`. `startObserving` evita duplicarla para el mismo usuario; `stopObserving` cancela la tarea y limpia las listas. Se detiene antes de cerrar sesión y se reinicia si ese cierre falla. El ViewModel usa captura débil y cancela la tarea en `deinit`. La actualización manual llama a `restartObserving`.
- `RemoveFriendUseCase` recibe los UID de los dos participantes. El adaptador de Firestore comprueba la relación y la elimina en una transacción; si ya no existe, la operación se considera completada. `FriendRequestsViewModel` actualiza la lista tras el éxito y conserva al amigo si hay un error.
- `BlockUserUseCase` se compone en `UserProfileComposition`. `FriendRequestsViewModel` coordina el bloqueo y el estado `blockingUserID`; `SearchUserViewModel` desactiva el envío con `isFriendRequestBlocked`. La vista ofrece un menú con eliminar y bloquear. Para el desbloqueo en el perfil futuro, el caso de uso elimina únicamente `userBlocks/{blockerId}/blockedUsers/{blockedUserId}`.
- Para diagnosticar solicitudes, revisa el error registrado por `FriendRequestsViewModel`. Los mensajes informativos de Analytics o StoreKit no identifican por sí solos el fallo de ese flujo.

## 8. Documentación y entrega de cambios

- Mantén el README iOS alineado con el código. La creación actual usa pregunta y dos opciones; no la describas como el formulario anterior de nombre y precio.
- El historial iOS anterior procede de `develop-ios` del monorepo. El proyecto actual está en el repositorio separado; consulta el flujo de Git compartido para su integración.
- Evita incluir `UserInterfaceState.xcuserstate`, `xcuserdata`, cambios de firma personal o resultados de Xcode en entregas funcionales.
- Al explicar la incorporación de un archivo Swift, indica también si requiere pertenencia a un target o conexión desde las clases de composición existentes.

## 9. Verificación de cambios (obligatorio)

Además de las comprobaciones comunes, en iOS debe revisarse:

- La pertenencia de los archivos y productos Swift Package Manager al target correspondiente.
- La actualización del estado observable en `@MainActor` y el tratamiento de las tareas asíncronas iniciadas desde SwiftUI.
- La instancia compartida del ViewModel, la ausencia de escuchas duplicadas al navegar y la cancelación al cerrar sesión. El contador debe reflejar las solicitudes visibles y ocultarse con cero.
- Las firmas Swift, los requisitos de los protocolos y los `switch` afectados por cambios en enums.
- La construcción de los ViewModels usados por las previews con dependencias ficticias.
- La conservación de una única inicialización de Firebase y del callback URL de Google Sign-In.
- El esquema y destino de Xcode utilizados para compilar o ejecutar las suites XCTest afectadas.
