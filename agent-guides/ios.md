# ios.md — Caprichómetro para iOS

Instrucciones específicas de Swift, SwiftUI y Xcode. Se utilizan junto con [common.md](common.md), donde se recogen los acuerdos compartidos.

## 1. Descripción y objetivo del proyecto

Al publicar un capricho, `SaveCapriceUseCase` crea el timestamp numérico en milisegundos Unix. Las reglas compartidas versionadas aceptan ±120 segundos frente a la hora del servidor; `CreateCapriceViewModel` muestra una indicación sobre hora automática y permisos si Firestore devuelve `permissionDenied`. Un reintento genera una fecha nueva. Las reglas se desplegaron en `caprichometro-7b290` el 8 de diciembre de 2026.

La aplicación iOS utiliza Swift, SwiftUI, el SDK Firebase para Apple y Google Sign-In. Su entrada es `CaprichometroApp`, con `AppDelegate` adaptado al ciclo de vida SwiftUI.

El selector de **Idioma** ofrece «Seguir idioma del sistema», «Español» e «English». `AppLanguage` persiste la selección con `@AppStorage` y aplica el `Locale` a toda la jerarquía SwiftUI; los catálogos `es.lproj`/`en.lproj` contienen los textos estáticos de interfaz, errores habituales y avisos locales. Los textos de permisos de cámara y ubicación también están localizados. El formato del precio sigue el idioma seleccionado.

La base revisada incluye autenticación, usuarios y amistades, creación de caprichos, feed de amigos y cuenta atrás de cinco minutos. `LoggedInView` ofrece las pestañas Inicio, Crear y Perfil. El perfil propio carga el `@username` real, muestra los recuerdos en una cuadrícula paginada de 18 elementos por página y abre una hoja de ajustes con Amigos, Notificaciones, Privacidad, Idioma y Cerrar sesión. Privacidad permite listar y desbloquear usuarios y eliminar la cuenta con confirmación; el borrado exige que el último inicio de sesión sea reciente. La lista de amigos y el `@nickname` del feed o del detalle del capricho permiten abrir perfiles en modo visitante, con sus recuerdos y ajustes privados ocultos. `CapriceFeedViewModel` carga el feed y `CreateCapriceViewModel` abre `ActivePollView` tras el guardado y coordina las notificaciones locales. El selector de creación ofrece Compra, Plan, Ropa, Tecnología, Comida, Viajes y Otro; guarda la etiqueta elegida en el campo type existente. El perfil clasifica estas siete categorías en Estadísticas y en el filtro «Ver todas» (en paridad con Android). La creación acepta un precio opcional en euros, guardado como `price` en Firestore y mostrado en el feed, la votación y el veredicto. Las solicitudes y los amigos mantienen su escucha durante la sesión y el contador de solicitudes. Ya permite fotos desde cámara o galería y las muestra en el feed y el poll. Avisa de caprichos nuevos de amigos con la app abierta, recupera solo el último no notificado de cada amigo al volver y abre el capricho al pulsar un aviso propio o de un amigo. `ActivePollView` ya guarda el voto propio y lo recupera al abrir; el detalle muestra recuentos/porcentajes en tiempo real; al cerrar abre «El veredicto», también directamente al entrar en un capricho cerrado. Estadísticas lee votos existentes de dudas cerradas. `NetworkConnectivityMonitor` usa `NWPathMonitor` para mostrar el estado sin conexión; Crear conserva la audiencia y ofrece reintentar una publicación fallida. Los feeds mantienen sus acciones de reintento existentes.

En `feature/voting`, `ActivePollView` permite rectificar el voto propio mientras el contador siga abierto. Si una petición falla justo cuando vence el plazo, o queda pendiente al recuperar conexión después del cierre, `ActivePollViewModel` elimina el reintento imposible, cancela el modo de rectificación y muestra un aviso específico; un voto confirmado por la respuesta o por la escucha no se presenta como fallido. En «El veredicto», el autor confirma o cambia su decisión final (`finalDecision` y `finalDecisionAt`); los envíos simultáneos se bloquean mientras guarda y un fallo deja disponible volver a intentarlo. La actualización activa el aviso local a amigos mediante los observadores existentes.

La navegación inferior usa `SessionNavigationCoordinator`: al cambiar de pestaña vuelve a la raíz de esa pestaña y permite regresar al feed de amigos desde una votación o notificación. `ActivePollView` admite el gesto de volver desde el borde izquierdo. La votación y el veredicto muestran una fila con hasta cuatro avatares recientes y el total de votos; al tocarla se abre una hoja agrupada por A y B. La hoja usa los votos ya cargados y resuelve los perfiles que faltan con `GetUserProfileUseCase`, sin añadir campos o colecciones de Firestore. El perfil propio muestra amigos (el contador abre la lista de amistades) y publicaciones, hasta las 50 cargadas. Las tarjetas del feed muestran el resultado de las votaciones cerradas: ganador, porcentajes de ambas opciones y hasta tres avatares de los primeros votantes de cada opción, con `+N` para el resto. Visualmente, la foto del feed mide 230 puntos y se abre al tocarla, sin lupa; las fotos del detalle activo y del veredicto miden 260 puntos. En `CreateCapriceView`, tocar fuera de los campos cierra el teclado sin quitar el foco al tocar otro campo y el botón fijo respeta el espacio de la barra inferior.

La pestaña **General** (antes «Para ti») carga publicaciones públicas opcionales con ubicación aproximada, orden distancia → fecha → ID y caché de 60 segundos. `FirestoreNearbyCapriceRepository` intenta primero hasta 50 documentos de la caché local en las 25 celdas cercanas y cinco resultados de servidor en esas celdas, junto con la primera página global del servidor de cinco; conserva un cursor Firestore para continuar con páginas globales de 20 solo cuando el usuario se acerca a los últimos cinco elementos visibles. El feed empieza mostrando hasta diez elementos y revela/hidrata perfiles en tramos de cinco; al desplazarse pide más documentos y vuelve a ordenar los candidatos ya descargados por distancia, fecha e ID. Se mantienen todos los kilómetros, sin radio máximo; el orden global exacto solo se conoce al recorrer todas las páginas y ese recorrido completo puede acabar leyendo toda la colección. Si falla la consulta optimizada de celdas, continúa con la consulta global. `GetNearbyCapricesUseCase` excluye publicaciones propias y bloqueos salientes en los candidatos, y comprueba bloqueos en ambos sentidos al hidratar autores (hasta 8 consultas concurrentes por lote). Un fallo de ubicación o de la lectura inicial de bloqueos interrumpe esa carga; un fallo al leer el bloqueo o perfil de un autor omite solo sus publicaciones. Las publicaciones públicas de amigos aceptados pueden aparecer en General; en Amigos, `isVisibleInFriendsFeed(to:)` aplica `visibleToUserIDs` aunque el capricho también sea público. El feed marca «Caprichos lejos de ti» para elementos a más de 50 km. Al tocar el avatar o `@username` de un autor, un amigo aceptado abre `FriendProfileView`; si no es amigo, abre `GeneralAuthorProfileSheet` con su usuario, biografía y botón para enviar la solicitud directamente desde esa hoja. Reutiliza el `UserProfile` ya hidratado para la tarjeta y `SearchUserViewModel.prepareResult(for:)`, sin volver a leer el perfil ni exponer recuerdos privados. La interacción exacta de Android está pendiente de revisión para decidir si unificamos ambos flujos.

En **Amigos**, iOS solicita ubicación aproximada al mostrarse Inicio y vuelve a comprobar el permiso cada vez que se selecciona Amigos; no depende de abrir General. Si Core Location devuelve temporalmente `locationUnavailable` o `requestInProgress`, se reintenta una vez. Si se deniega, muestra un aviso descartable con acceso a Ajustes. Con permiso, sincroniza únicamente la celda `locationCell` (`0,05°`) de `users/{uid}` y calcula distancias en memoria; las tarjetas conservan su orden cronológico. Para que el feed no espere a Core Location en cada arranque, usa primero la última celda aproximada guardada localmente (vigencia de 10 minutos) y la refresca en segundo plano. El primer lote del feed debe mostrarse desde `allItems` después de aplicar `addingDistances(to:)`, no desde la lista cruda recibida; así conserva la distancia en el primer render (`1f2c95e`). El detalle activo/veredicto muestra distancia aproximada y localidad si se resuelve. Para cada capricho se prioriza `caprices.locationCell`, luego `nearbyCell` y finalmente `users/{authorUid}.locationCell`. `locationCell` no publica el capricho en General: esa visibilidad sigue dependiendo de `nearbyCell`. Amigos conserva el orden cronológico; las secciones por distancia se usan en General.

## 2. Reglas generales para modificar el código

- Conserva el ciclo de vida SwiftUI y la conexión existente entre `CaprichometroApp` y `AppDelegate`.
- Cuando se implemente una pantalla iOS, utiliza la interfaz Android actual como referencia visual: composición, colores, medidas, tipografía y estados. Limita los cambios a la pantalla solicitada. El parecido visual no autoriza añadir funciones pendientes ni cifras ficticias.
- En tareas de iOS, `android.md` se consulta como referencia y no se modifica. Las actualizaciones propias van en esta guía; los acuerdos compartidos, en `common.md` o en el contrato de Firebase según corresponda.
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
│   ├── Caprice/
│   └── Notification/
├── Application/
│   ├── Authentication/
│   ├── UserProfile/
│   ├── Friendship/
│   ├── Caprice/
│   └── Notification/
└── Infrastructure/
    ├── App/
    │   ├── Bootstrap/
    │   └── Composition/
    ├── Authentication/
    ├── UserProfile/
    ├── Caprice/
    ├── Notification/
    └── Presentation/
        ├── Authentication/
        ├── Session/
        ├── Friendship/
        ├── Caprice/
        ├── Profile/
        └── Notification/
CaprichometroTests/
```

- `Infrastructure/App/Composition` contiene `AuthComposition`, `UserProfileComposition` y `CapriceComposition`.
- `Application/UserProfile/GetUserProfileUseCase.swift` obtiene el perfil por UID usando el puerto existente. `Infrastructure/Presentation/Profile` contiene `ProfileViewModel`, `ProfileView`, `ProfileMemoryCard`, `ProfileStyle`, `FriendProfileView`, `ProfileSettingsView` y `ProfileSettingsViewModel`; `UserProfileComposition.makeProfileViewModel()` conecta sus dependencias.
- `Application/Friendship/ObserveFriendshipsUseCase.swift` expone la observación mediante `FriendshipReadRepository`. `FriendshipRepository` compone los puertos `FriendshipReadRepository`, `FriendshipMutationRepository` y `UserBlockRepository`; cada caso de uso depende solo del puerto que necesita y `FirestoreFriendshipRepository` implementa el agregado.
- `Infrastructure/App/Bootstrap` contiene `CaprichometroApp` y `AppDelegate`.
- `SearchUserView` y `SearchUserViewModel` están en `Infrastructure/UserProfile`.
- `FirestoreFriendshipRepository` está en `Infrastructure/Presentation/Friendship`. `FirestoreCapriceDecoder` centraliza la conversión de documentos Firestore en `Caprice`; `FirestoreCapriceMediaRepository` lee `media/image` bajo demanda y `CapriceMediaStore` ofrece el estado observable a las vistas.
- `Application/Friendship/LoadIncomingFriendRequestsUseCase.swift` orquesta la carga de solicitudes entrantes y amigos mediante los puertos del dominio.
- `CaprichometroTests/HexagonalBoundariesTests.swift` protege imports, referencias a tipos de `Infrastructure` y organización de capas; `CaprichometroTests/TestDoubles.swift` contiene dobles usados por otras pruebas.
- `Domain/Caprice` incluye `Caprice`, `Caprice.Builder`, `CapriceRepository` y `CapriceFeedItem`; `Application/Caprice` contiene los casos de guardado y lectura. `Domain/Validation` añade `Validator`, `BaseValidator`, `CapriceDraft`, `CapriceValidationError` y los cuatro validadores enlazados de creación.
- Las notificaciones propias usan `CapriceNotificationRepository` y `ScheduleCapriceNotificationsUseCase`. Las de amigos añaden los puertos `FriendCapriceNotificationRepository` y `CapriceNotificationHistoryRepository`, y el caso `NotifyFriendCapriceUseCase`. El adaptador nativo es `Infrastructure/Notification/UserNotificationsCapriceRepository.swift`; el historial local usa `UserDefaultsCapriceNotificationHistoryRepository`.
- La detección de publicaciones usa `CapriceObservationRepository`, `ObserveFriendCapricesUseCase` y `FirestoreCapriceObservationRepository`. La lectura por ID usa `CapriceDetailsRepository`, `GetNotificationCapriceUseCase` y `FirestoreCapriceDetailsRepository`.
- `Infrastructure/Presentation/Notification` contiene `FriendCapriceNotificationsViewModel`, `NotificationCapriceViewModel` y `NotificationCapriceView`. `Infrastructure/Notification/CapriceNotificationRouter.swift` conserva la petición de apertura hasta que la sesión esté preparada.
- Las fotos usan `Domain/Caprice/ImageStorageRepository.swift`, `Application/Caprice/UploadCapriceImageUseCase.swift` y el adaptador `Infrastructure/Caprice/Base64ImageStorageRepository.swift`.
- `CapriceImageProcessor` está en `Infrastructure/Caprice`; `CapriceCameraPicker` y `CapriceImageView`, en `Infrastructure/Presentation/Caprice`. El producto SPM `SDWebImageWebPCoder` está enlazado al target de app.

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

Sigue los acuerdos compartidos de [common.md](common.md). El detalle de cada flujo se mantiene en los documentos de [caprichos](../architecture/modules/caprices.md), [perfil y amistades](../architecture/modules/users-and-profile.md), [votaciones](../architecture/modules/voting.md) y [notificaciones](../architecture/modules/notifications.md).

- Conserva la navegación de `LoggedInView`, sus tres pestañas y las instancias compartidas de ViewModels. Evita crear listeners nuevos al navegar si ya existe uno ligado a la sesión.
- Reutiliza `UserAvatarView` / `UserAvatarStore` para avatares y `CapriceImageView` para imágenes de caprichos; el formato y la persistencia se describen en el contrato de Firebase.
- En `CreateCapriceView`, conserva el comportamiento de respuestas predeterminadas de Compra/Plan y la selección de foto existente; valida cambios con `CreateCapriceViewModel`.
- En `AuthView`, mantén sincronizados el foco de campo y el estado de validación del `AuthViewModel`.
- Conserva etiquetas, roles y áreas táctiles de VoiceOver. Para cambios de interfaz, ejecuta la auditoría de accesibilidad indicada en la sección de pruebas.

## 6. Validación, pruebas y ejecución

Las suites XCTest permanentes están en `CaprichometroTests` y usan dobles para probar lógica sin Firebase real. Los fixtures canónicos se leen desde `shared-docs/contracts/`; no los dupliques en el repo iOS.

Ejecuta la suite principal desde Xcode con el esquema `Caprichometro` y **Product > Test (⌘U)**. Por terminal:

```bash
xcodebuild test \
  -project Caprichometro.xcodeproj \
  -scheme Caprichometro \
  -destination 'platform=iOS Simulator,name=iPhone 18 Pro' \
  CODE_SIGNING_ALLOWED=NO
```

La memoria recoge la evidencia XCTest documentada y su desglose. Vuelve a ejecutar las pruebas antes de afirmar que el estado actual está en verde. Distingue pruebas ejecutadas en simulador de compilaciones y verificaciones temporales en macOS.

La auditoría de accesibilidad usa el esquema `CaprichometroAccessibility` y `AccessibilityScreenAuditTests`. Se ejecuta por separado; no forma parte de la suite principal de CI:

```bash
xcodebuild test \
  -project Caprichometro.xcodeproj \
  -scheme CaprichometroAccessibility \
  -destination 'platform=iOS Simulator,name=iPhone 18 Pro' \
  -only-testing:CaprichometroAccessibilityUITests/AccessibilityScreenAuditTests \
  -parallel-testing-enabled NO \
  CODE_SIGNING_ALLOWED=NO
```

El benchmark de interfaz usa el esquema `CaprichometroPerformance` con `PerformanceBenchmarkTests`, `XCTApplicationLaunchMetric` y `XCTHitchMetric`. Sus mediciones no son directamente equivalentes al benchmark de fotogramas de Android. Consulta la memoria para el resultado documentado y no interpretes una métrica ausente como cero tirones.

La CI y sus disparadores se configuran en el workflow del repositorio iOS. Comprueba ese archivo antes de describir qué suites o análisis ejecuta.

## 7. Seguridad y tratamiento de datos

- Conserva una sola inicialización de Firebase en `AppDelegate` y verifica la pertenencia de `GoogleService-Info.plist` al target. No incluyas credenciales privadas ni datos personales en logs o fixtures.
- Usa el UID de Firebase Auth como identidad de la sesión. Al cerrar sesión o cambiar de cuenta, cancela tareas y listeners y limpia las cachés vinculadas al usuario.
- Antes de modificar Firestore, compara escritores y lectores de ambas apps con el [contrato compartido](../architecture/firebase-data-contract.md), las [reglas versionadas](../firebase/firestore.rules) y los índices. Los filtros de audiencia, amistad y bloqueo del cliente no sustituyen autorización del servidor; las reglas actuales aún permiten lecturas amplias de `caprices`.
- El detalle de medios, compatibilidad con fotos antiguas y el formato actual se documenta en [caprichos y feeds](../architecture/modules/caprices.md) y el contrato. No cambies campos ni rutas persistidas sin revisar ambas plataformas.
- Las notificaciones iOS son locales; consulta [temporizador y notificaciones](../architecture/modules/notifications.md) antes de cambiar programación, recuperación o navegación desde avisos.

## 8. Documentación y entrega de cambios

- Cuando Daniel confirme que continuamos con otra tarea («perfecto», «seguimos» o equivalente), toma el bloque anterior como aceptado funcionalmente por él y no añadas pendientes genéricos de pruebas manuales. Registra los fallos concretos si aparecen. Distingue esa aceptación de los tests automáticos o compilaciones ejecutados por el agente, que solo se atribuyen cuando se han realizado.

- Mantén el README iOS alineado con el código. La creación actual usa pregunta y dos opciones; no la describas como el formulario anterior de nombre y precio.
- El historial iOS anterior procede de `develop-ios` del monorepo. El proyecto actual está en el repositorio separado; consulta el flujo de Git compartido para su integración.
- Evita incluir `UserInterfaceState.xcuserstate`, `xcuserdata`, cambios de firma personal o resultados de Xcode en entregas funcionales.
- Al explicar la incorporación de un archivo Swift, indica también si requiere pertenencia a un target o conexión desde las clases de composición existentes.

## 9. Verificación de cambios (obligatorio)

Antes de cerrar un cambio iOS:

- Comprueba que los archivos y paquetes Swift pertenecen al target correcto y que el esquema/destino de Xcode son los previstos.
- Revisa aislamiento de actores, cancelación de tareas, listeners compartidos y limpieza al cambiar de cuenta o cerrar sesión.
- Comprueba previews con dependencias ficticias, navegación, localización y accesibilidad de los controles afectados.
- Si cambia Firebase, contrasta lectores, escritores, reglas e índices con el [contrato compartido](../architecture/firebase-data-contract.md).
- Ejecuta las suites afectadas y distingue entre compilación, XCTest, auditoría manual y prueba en dispositivo.
- Para comprobaciones específicas por flujo, usa los documentos de módulos enlazados en la sección 5 en vez de copiar aquí su historial.

### Avisos locales por comentarios

Los avisos de comentarios en iOS son locales y dependen de que la app siga activa; no son notificaciones push. El flujo, el destino al tocar el aviso y los requisitos de Firestore están en [notificaciones](../architecture/modules/notifications.md) y en el [contrato de Firebase](../architecture/firebase-data-contract.md).
