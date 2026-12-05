# Memoria — Trabajo Final PAMN: Caprichómetro

- **Aplicación:** Caprichómetro (Android en Kotlin + Jetpack Compose / iOS en Swift + SwiftUI)
- **Grupo:** `<Número de grupo>` *(sin incluir nombres de integrantes, según normativa de entrega)*
- **Repositorio GitHub:** `<URL del repositorio>`

---

## 1. Introducción y objetivos
Caprichómetro es una aplicación móvil nativa social orientada a ayudar a los usuarios a tomar decisiones rápidas sobre compras y planes cotidianos mediante encuestas de 5 minutos ("caprichos") con dos opciones (A/B), foto opcional, precio opcional, comentarios en tiempo real y veredicto final.

*(Ampliar con público objetivo y alcance final.)*

## 2. Análisis de requisitos
- **Requisitos funcionales:** registro/inicio de sesión (Email/Google, edad mínima 13 años), gestión de amistades y bloqueos bidireccionales, creación de caprichos en 7 categorías (`Compra`, `Plan`, `Ropa`, `Tecnología`, `Comida`, `Viajes`, `Otro`), feed `Amigos` y `General` (cercanos por celda aproximada), votación en vivo con rectificación dentro de los 5 minutos, comentarios en tiempo real, edición con 0 votos, eliminación y denuncia persistente.
- **Requisitos no funcionales:** arquitectura hexagonal desacoplada, funcionamiento offline parcial con cachés locales, accesibilidad con criterios de contraste WCAG AA, áreas táctiles y compatibilidad con el lector de pantalla y soporte bilingüe ES/EN.

*(Ver detalle completo en `product/requirements.md`.)*

## 3. Diseño de la interfaz y experiencia de usuario

**En común.** La navegación tiene tres pestañas (Inicio, Crear y Perfil). Inicio ofrece los feeds Amigos y General. El feed y la pantalla de votación reaccionan a los cambios de sus modelos de estado. Ambas apps comprueban contraste, etiquetas y áreas táctiles de los controles principales.

- **Android:** usa Jetpack Compose, TalkBack y áreas táctiles de referencia de 48 dp. Ajusta la barra inferior con `navigationBarsPadding()`. El feed ofrece «Cargar más» en tramos de hasta 20 tarjetas.
- **iOS:** usa SwiftUI, una pila de navegación por pestaña, VoiceOver y áreas táctiles de referencia de 44 puntos. El feed amplía el tramo en 10 tarjetas al acercarse al final durante el scroll.

Véase la [auditoría de accesibilidad](architecture/accessibility-audit-2026-11-29.md). Queda añadir capturas de prototipos y pantallas finales de ambas apps.

## 4. Arquitectura de la aplicación

Ambas apps siguen una **arquitectura hexagonal** con tres capas:

- **Dominio:** modelos, validadores, reglas de negocio y puertos de repositorio.
- **Aplicación:** casos de uso que reciben los repositorios por inyección, como guardar un capricho, emitir un voto o editar una publicación.
- **Infraestructura:** adaptadores de Firebase, composición de dependencias, ViewModels, vistas y servicios del sistema.

**Android** implementa las capas en Kotlin y concentra el arranque y los enlaces en `AppStartupAndDeepLinkCoordinator`. **iOS** las implementa en Swift, ensambla dependencias en fábricas como `CapriceComposition` y usa `SessionCoordinator` para coordinar el arranque y la recuperación de sesión. Cada plataforma automatiza la comprobación de los límites entre capas.

Véase el [diagrama de arquitectura](architecture/modules/hexagonal-architecture.md).

## 5. Gestión y persistencia de datos

**En común.** Cloud Firestore guarda perfiles, nombres de usuario, amistades, bloqueos y caprichos con sus votos, imágenes, comentarios y denuncias. Ambas apps usan el mismo contrato de datos y reutilizan datos en caché para reducir lecturas y permitir acceso parcial sin conexión. El repositorio de documentación versiona las reglas y los índices.

- **Android:** usa `SharedPreferences` para el historial de notificaciones y las denuncias, además de cachés en memoria con tiempo de caducidad.
- **iOS:** usa `UserDefaults` para persistir los identificadores de denuncias por usuario y `NSCache` para reutilizar imágenes en memoria.

Véanse el [contrato de Firebase](architecture/firebase-data-contract.md), las [reglas](firebase/firestore.rules), los [índices](firebase/firestore.indexes.json) y las [decisiones de arquitectura](architecture/decisions/README.md).

## 6. Desarrollo e implementación
**En común.** Firebase Auth gestiona las sesiones y Cloud Firestore las operaciones y escuchas en tiempo real. Los adaptadores trasladan las actualizaciones de Firestore al estado de pantalla. Ambas plataformas usan ubicación aproximada para el feed y avisos locales para eventos como el cierre de una votación.

| Área | Android | iOS |
| --- | --- | --- |
| Asincronía y estado | Corrutinas Kotlin, `StateFlow` y `callbackFlow`. | Swift `async/await`, `AsyncThrowingStream` y `@Observable`. |
| Interfaz e imágenes | Jetpack Compose, Material 3 y Coil. | SwiftUI y procesamiento de imágenes nativo. |
| Servicios del sistema | Google Credential Manager, `LocationManager` y `AlarmManager`. La rama de caprichos incorpora WorkManager para consultar publicaciones nuevas de amigos en segundo plano. | Core Location y UserNotifications. La detección de publicaciones nuevas de amigos se realiza con la app activa o al volver a ella. |

**Ejemplo de código en iOS.** El fragmento de `UpdateCapriceUseCase` muestra cómo se guarda una edición y luego se renueva el aviso de cierre con la pregunta actualizada.

```swift
try await repository.updateCaprice(updatedCaprice)
if let notificationRepository {
    do {
        try await notificationRepository.schedulePollExpiration(for: updatedCaprice)
    } catch {
        print("[CapriceNotifications] Could not refresh the edited caprice reminder: \(error.localizedDescription)")
    }
}
return updatedCaprice
```

Antes de este fragmento, el caso de uso verifica el autor, el plazo y la ausencia de votos. El adaptador de notificaciones conserva el vencimiento original. Si falla al programar el aviso, registra el error y devuelve igualmente la edición ya guardada.

Véase el [inventario de servicios y librerías](architecture/services-and-libraries.md).

## 7. Pruebas y validación
**En común.** Las dos aplicaciones tienen pruebas unitarias de lógica, límites de capas, contraste y lectura del contrato Firestore. GitHub Actions permite lanzar la CI manualmente desde `develop`.

- **Android:** pruebas JVM, análisis estático con `lintDebug` (0 errores en la ejecución citada) y pruebas instrumentadas. En el Samsung Galaxy A53 5G (SM-A536B, Android 16), `ProfileAndAuthUiSmokeTest` pasó 8/8, `ExampleInstrumentedTest` 1/1 y `CapriceUiSmokeTest` 8/9.
- **iOS:** XCTest en el target `CaprichometroTests`. La CI ejecuta `xcodebuild test` en simulador y publica el informe `.xcresult`.

| Suite XCTest | Qué comprueba |
| --- | --- |
| `AuthUseCasesTests` y `RegisterUserUseCaseTests` | Lógica de autenticación y registro con dobles de repositorio. |
| `ActivePollViewModelTests` | Restauración del voto propio, doble pulsación durante el guardado, actualización de porcentajes y reintento tras un fallo. |
| `GetFriendsCapricesUseCaseTests` | Consultas por bloques de 30 autores, hasta ocho peticiones simultáneas, orden de resultados, errores y cancelación. |
| `FirestoreCapriceDecoderTests` | Lectura de los JSON compartidos de capricho privado, cercano y con foto heredada, además de formatos de fecha y datos inválidos. |
| `HexagonalBoundariesTests`, `SessionCoordinatorTests` y `AccessibilityAuditTests` | Límites de capas, transiciones de sesión, contraste y comprobaciones de accesibilidad en controles principales. |

En iOS, el número de pruebas superadas y su duración deben acompañarse del informe de la ejecución que se cite en la entrega.

Véase el [plan de pruebas](testing/test-plan.md). Queda adjuntar las capturas y los informes de las ejecuciones seleccionadas.

## 8. Proceso de desarrollo y gestión del proyecto
- Flujo Git basado en ramas (`feature/*` -> `develop` -> `main`), commits descriptivos y documentación compartida en submódulo `shared-docs`.

*(Ver `development/team-and-process.md` y `development/git-workflow.md`; añadir enlaces representativos.)*

## 9. Uso de herramientas de IA generativa
**En común.** Se usaron asistentes de IA como apoyo para revisar código, proponer correcciones y preparar pruebas. Los casos documentados indican cómo se contrastó cada propuesta con el código, el contrato de datos o la salida de compilación y pruebas.

**Android.** Se usó IA para revisar la denuncia contra las reglas de Firestore y diagnosticar el fallo de la escucha de comentarios. Se contrastaron los errores con `logcat` y se validaron las correcciones en el Samsung SM-A536B.

**iOS.** Se usó Codex en dos casos:

- **Carga del feed de Amigos.** Se pidió adaptar los tests tras pasar de una consulta por amigo a consultas por lotes. Se revisó que los dobles de repositorio comprobaran bloques de 30 autores, el máximo de ocho peticiones simultáneas y la cancelación, en lugar de exigir llamadas individuales (`49b87f9`).
- **Aviso de cierre con un título antiguo.** Se pidió investigar por qué el aviso seguía mostrando la pregunta anterior tras editar. Se identificó la solicitud local pendiente y se conectó su renovación al guardado de la edición, conservando el vencimiento. Se comprobó que la app compilaba para el simulador con el arreglo (`d89513b`).

Véase el [registro de uso de IA](development/ai-usage-log.md).

## 10. Conclusiones y trabajo futuro
- **Logros:** aplicación funcional multiplataforma (Android e iOS) con las funciones principales compartidas, arquitectura hexagonal, persistencia en Firestore y suites de pruebas por plataforma.
- **Limitaciones y mejoras futuras:** queda pendiente un emisor compartido de notificaciones push remotas para avisar de actividad nueva con la app cerrada. Los mecanismos actuales de cada plataforma se describen en el apartado 6.

---
*Relación de fuentes consultadas: documentación oficial de Android Developers (Jetpack Compose, WorkManager), Firebase Firestore y guías WCAG 2.1.*
