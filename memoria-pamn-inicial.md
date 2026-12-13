# Memoria — Trabajo Final PAMN: Caprichómetro

- **Aplicación:** Caprichómetro (Android en Kotlin + Jetpack Compose / iOS en Swift + SwiftUI)
- **Grupo:** Grupo de prácticas 14
- **Versiones estables identificadas:**
  - Android `v1.0.0` — commit `d1cbe9a` (11 de diciembre de 2026).
  - iOS `v1.0.0` — commit `2c8125f` (12 de diciembre de 2026).
- **Tablero de seguimiento:** [Caprichómetro en Trello](https://trello.com/b/qGrs7urE/caprichometro)

---

## 1. Introducción y objetivos

**Caprichómetro** es una aplicación móvil nativa social pensada para resolver dudas cotidianas sobre compras, planes u otros en **5 minutos** mediante encuestas rápidas de dos opciones (*caprichos*). Frente a los chats grupales, donde las preguntas se pierden entre mensajes sin llegar a una conclusión clara, la aplicación organiza cada duda con una pregunta, dos respuestas posibles, foto opcional, precio orientativo y un resultado final claro.

- **Público objetivo:** jóvenes y adultos que comparten decisiones rápidas de consumo o tiempo libre con su círculo cercano o con personas de su misma zona.
- **Objetivos y alcance:** ofrecer la experiencia completa dentro de la aplicación (registro e inicio de sesión, red de amistades y bloqueos, creación en 7 categorías, feeds *Amigos* y *General*, votación en tiempo real con cambio de voto, comentarios en vivo, edición, borrado y denuncia, accesibilidad revisada y funcionamiento parcial sin conexión), manteniendo la compatibilidad de datos y las mismas funciones principales en Android e iOS sin servidor propio.

---

## 2. Análisis de requisitos y casos de uso

### Requisitos funcionales y no funcionales

| ID | Tipo | Descripción | Criterio de verificación |
|---|---|---|---|
| **RF-01** | Funcional | Registro e inicio de sesión con correo o Google, eligiendo un `@username` único. | Verificación de credenciales, fecha de nacimiento obligatoria y reserva única del nombre de usuario. |
| **RF-02** | Funcional | Gestión de amistades (búsqueda, solicitudes, aceptación/rechazo, enlaces de invitación) y bloqueos mutuos. | Ocultación mutua de perfiles, búsquedas y publicaciones al bloquear a un usuario. |
| **RF-03** | Funcional | Creación de caprichos en 7 categorías (*Compra*, *Plan*, *Ropa*, *Tecnología*, *Comida*, *Viajes*, *Otro*), foto opcional y precio. | Validación de campos obligatorios, compresión automática de imagen y filtrado por audiencia elegida. |
| **RF-04** | Funcional | Feeds *Amigos* (orden cronológico) y *General* (publicaciones cercanas por zona aproximada) paginados al avanzar por el scroll. | Carga desde caché local primero, orden cronológico en *Amigos* y distancia aproximada en *General*. |
| **RF-05** | Funcional | Votación de 5 minutos en tiempo real, cambio de voto mientras siga abierta y decisión final del autor. | Registro único de voto, cuenta atrás sincronizada y actualización en vivo de porcentajes. |
| **RF-06** | Funcional | Comentarios en vivo, edición antes del primer voto, borrado y denuncia de contenido inapropiado. | Guardado de comentarios y denuncias, con opción directa de bloquear al autor. |
| **RNF-01** | No funcional | Arquitectura Hexagonal desacoplada entre lógica de negocio, casos de uso y servicios externos. | Reglas de dependencia verificadas automáticamente en ambas plataformas. |
| **RNF-02** | No funcional | Accesibilidad (contraste, áreas táctiles, lectores de pantalla) e interfaz bilingüe ES/EN. | Auditorías de accesibilidad y revisión manual en ambos dispositivos; cambio de idioma en Ajustes. |
| **RNF-03** | No funcional | Operación parcial sin conexión, tolerancia a errores y coste cero de infraestructura. | Uso de caché local con avisos claros de falta de red y botón de reintento. |

### Casos de uso por categorías funcionales

Para mayor claridad, la interacción del usuario se divide en tres diagramas según cada bloque funcional:

#### 1. Acceso, perfil y red de amistades

```mermaid
flowchart TB
    U(["Usuario"])

    subgraph Acceso ["Acceso y cuenta"]
        direction TB
        A1["Registro / login (Email o Google)"]
        A2["Elegir @username único y fecha de nacimiento"]
        A3["Idioma (ES/EN), foto o eliminar cuenta"]
    end

    subgraph Red ["Amistades y privacidad"]
        direction TB
        R1["Buscar usuarios y solicitudes"]
        R2["Compartir o abrir invitación VIP"]
        R3["Bloquear o desbloquear usuarios"]
        R4["Ver estadísticas y Recuerdos"]
    end

    U --> Acceso
    U --> Red
```

#### 2. Creación de caprichos y exploración de feeds

```mermaid
flowchart TB
    U(["Usuario autenticado"])

    subgraph Crear ["Crear capricho"]
        direction TB
        C1["Categoría (7 opciones) y pregunta"]
        C2["Opciones A/B y precio opcional"]
        C3["Adjuntar foto (cámara o galería)"]
        C4["Audiencia (Todos o selectiva)"]
    end

    subgraph Feeds ["Inicio: Amigos y General"]
        direction TB
        F1["Alternar entre Amigos y General"]
        F2["Explorar tarjetas (carga progresiva al hacer scroll)"]
        F3["Ver publicaciones cercanas"]
        F4["Enviar amistad desde General"]
    end

    U --> Crear
    U --> Feeds
```

#### 3. Votación, comentarios y moderación

```mermaid
flowchart TB
    U(["Usuario (Autor o Votante)"])

    subgraph Votacion ["Votación en 5 minutos"]
        direction TB
        V1["Votar opción A o B en vivo"]
        V2["Rectificar voto antes del cierre"]
        V3["Ver porcentajes y resultado"]
        V4["Decisión final del autor"]
    end

    subgraph Social ["Comentarios y control"]
        direction TB
        S1["Leer y comentar en vivo"]
        S2["Editar (0 votos) o borrar"]
        S3["Denunciar y bloquear autor"]
    end

    U --> Votacion
    U --> Social
```

---

## 3. Diseño de la interfaz y experiencia de usuario

La navegación principal se organiza en **tres pestañas**: **Inicio**, **Crear** y **Perfil**. La pestaña *Inicio* separa las dudas del círculo cercano (*Amigos*) de las publicaciones públicas cercanas (*General*) y carga más publicaciones al avanzar por el scroll.

La identidad visual usa un fondo oscuro con acento en verde lima. El diseño evolucionó desde pantallas funcionales iniciales hacia tarjetas más compactas: se redujo la repetición de metadatos, se dio prioridad a la foto, el título y el resultado, y se hicieron más visibles la audiencia, el estado de la votación y el acceso a quienes votaron. Las capturas actuales muestran la misma tarea en ambas plataformas con controles nativos de cada sistema.

- **Android:** Jetpack Compose y Material 3, con soporte para TalkBack.
- **iOS:** SwiftUI, navegación por pestañas y etiquetas para VoiceOver.

### Comparación de interfaz: Android e iOS

Android usa Jetpack Compose y Material 3; iOS usa SwiftUI. Las pantallas cubren los mismos flujos principales, adaptados a los controles y patrones nativos de cada sistema.

| Flujo | iOS | Android |
|---|---|---|
| **Inicio — General** | <img src="captures/ios/01_feed_general.png" width="210" alt="Feed General en iOS" /> | <img src="captures/android/01_feed_general.jpg" width="210" alt="Feed General en Android" /> |
| **Tu gente** | <img src="captures/ios/02_friends.png" width="210" alt="Tu gente en iOS" /> | <img src="captures/android/02_friends.jpg" width="210" alt="Tu gente en Android" /> |
| **Recuerdos del perfil** | <img src="captures/ios/03_profile_memories.png" width="210" alt="Recuerdos del perfil en iOS" /> | <img src="captures/android/03_profile_memories.jpg" width="210" alt="Recuerdos del perfil en Android" /> |
| **Estadísticas del perfil** | <img src="captures/ios/04_profile_statistics.png" width="210" alt="Estadísticas del perfil en iOS" /> | <img src="captures/android/04_profile_statistics.jpg" width="210" alt="Estadísticas del perfil en Android" /> |

### Capturas adicionales

Estas pantallas amplían el recorrido de votación con el detalle de una votación activa, el veredicto cerrado y la lista de votantes:

| Votación activa | Veredicto cerrado | Lista de votantes |
|---|---|---|
| <img src="captures/ios/05_active_poll.png" width="150" alt="Detalle de una votación activa" /> | <img src="captures/ios/06_closed_verdict.png" width="150" alt="Veredicto de una votación cerrada" /> | <img src="captures/ios/07_voter_list.png" width="150" alt="Personas agrupadas por opción votada" /> |

### Mejora de la interfaz

El proceso empezó con un prototipo de pantallas en Figma. Después se construyó una primera versión funcional y se fueron refinando la jerarquía visual, las tarjetas y los controles. La lámina recoge el prototipo inicial:

<img src="captures/design/figma-prototype.png" width="420" alt="Lámina del prototipo inicial de Caprichómetro en Figma" />

Estas tres capturas muestran cómo se veía la app al principio, antes de las mejoras de interfaz:

| Inicio | Buscar amigos | Crear un capricho |
|---|---|---|
| <img src="captures/design/initial-feed.png" width="180" alt="Versión inicial del feed" /> | <img src="captures/design/initial-friends.png" width="180" alt="Versión inicial de buscar amigos" /> | <img src="captures/design/initial-create-caprice.png" width="180" alt="Versión inicial de crear un capricho" /> |

Al compararlas con las capturas actuales de Android e iOS se aprecia el paso a tarjetas más claras, menos metadatos repetidos, mayor protagonismo de la foto y acceso visible al estado de la votación y a quienes participaron.

---

## 4. Arquitectura de la aplicación

Las dos aplicaciones siguen una **Arquitectura Hexagonal** separando la interfaz, las acciones de la aplicación y el acceso a los datos. Aunque cada plataforma organiza sus carpetas según sus propias convenciones, ambas comparten las mismas reglas de negocio y contratos.

Elegimos esta arquitectura para mantener el mismo comportamiento en Android e iOS sin depender de un servidor propio: aislar el dominio y los casos de uso nos permitió probar toda la lógica sin Firebase ni emuladores, y ajustar detalles de infraestructura (como cachés o compresión de fotos) sin tocar las pantallas.

```mermaid
flowchart TB
    UI["Presentación (Compose / SwiftUI)"]
    APP["Aplicación (Casos de Uso)"]
    DOM["Dominio (Entidades, Reglas y Puertos)"]
    INF["Infraestructura (Adaptadores)"]

    subgraph EXT ["Servicios externos y del sistema"]
        direction TB
        FB_AUTH["Firebase Auth"]
        FB_DB["Cloud Firestore"]
        SYS_LOC["Ubicación aproximada"]
        SYS_NOTIF["Notificaciones locales"]
    end

    UI --> APP
    APP --> DOM
    INF --> DOM
    INF --> EXT
```

- **Dominio:** contiene los modelos principales (usuario, capricho, voto, comentario, denuncia), las reglas de cierre y empate, y las interfaces (*puertos*) que definen qué necesita la app del exterior. No tiene dependencias externas.
- **Aplicación:** agrupa cada acción del usuario en un caso de uso independiente (publicar, votar, comentar, denunciar, gestionar amistades).
- **Infraestructura:** implementa los puertos conectándose con Firebase, la ubicación del teléfono, el sistema de avisos locales y las cachés.

| Responsabilidad | Android: ubicación en el código | iOS: ubicación en el código |
|---|---|---|
| Reglas, modelos y contratos de repositorio | `app/src/main/java/com/example/caprichometro/domain/` (`model/`, `repository/`, `validation/`) | `Caprichometro/Domain/` |
| Acciones de aplicación | `app/src/main/java/com/example/caprichometro/application/usecase/` | `Caprichometro/Application/` |
| Firebase y servicios del dispositivo | `infrastructure/data/`, `infrastructure/location/`, `infrastructure/notification/` | `Infrastructure/Caprice/`, `Voting/`, `Friendship/`, `Authentication/`, `Location/`, `Notification/` |
| Interfaz y presentación | `infrastructure/ui/`: pantallas Compose y ViewModels | `Infrastructure/Presentation/`: pantallas SwiftUI y ViewModels |
| Construcción de dependencias y ciclo de sesión | `infrastructure/factory/ViewModelFactory.kt` y componentes de `infrastructure/ui/app/` | `Infrastructure/App/Composition/` y `Infrastructure/Presentation/Session/SessionCoordinator.swift` |

En Android, `ViewModelFactory` conecta casos de uso con adaptadores y crea ViewModels. En iOS, los ensambladores de `Composition/` crean las dependencias; `SessionCoordinator` coordina cambios de cuenta, arranque inicial y recuperación de sesión, mientras cada ViewModel conserva la lógica de su pantalla o feed.

### Estructura del proyecto iOS en Xcode

Estas capturas muestran la vista general del proyecto y las capas `Application`, `Domain` e `Infrastructure` desplegadas:

<p align="center">
  <img src="captures/architecture/ios-project-overview.png" width="300" alt="Vista general de las carpetas del proyecto iOS en Xcode" />
  <img src="captures/architecture/ios-layers.png" width="300" alt="Capas Application, Domain e Infrastructure del proyecto iOS en Xcode" />
</p>

### Estructura del proyecto Android

En Android la organización sigue la misma idea: las capturas muestran los módulos del proyecto y las capas `application`, `domain` e `infrastructure` desplegadas:

<p align="center">
  <img src="captures/architecture/android-project-overview.png" width="300" alt="Vista general de módulos y carpetas del proyecto Android" />
  <img src="captures/architecture/android-layers.png" width="300" alt="Capas application, domain e infrastructure del proyecto Android" />
</p>

---

## 5. Gestión de datos y comunicación entre servicios

La aplicación no mantiene un servidor propio: usa **Firebase Authentication** para la identidad y **Cloud Firestore** para los datos. El contrato de campos completo y sus notas de compatibilidad están en [architecture/firebase-data-contract.md](architecture/firebase-data-contract.md).

| Ruta Firestore | Campos principales | Uso |
|---|---|---|
| `users/{uid}` | `username`, `createdAt`, `bio`, `photoUrl`, `locationCell` | Perfil y celda aproximada del usuario. |
| `usernames/{username}` | `uid` | Reserva y búsqueda de nombres únicos. |
| `friendships/{id}` | `memberIDs`, `requestedBy`, `status`, fechas | Solicitudes y amistades aceptadas o rechazadas. |
| `userBlocks/{blocker}/blockedUsers/{blocked}` | `createdAt` | Bloqueos dirigidos. |
| `caprices/{id}` | `userId`, `type`, `question`, `answer1`, `answer2`, `price?`, `timestamp`, `visibleToUserIds?`, `nearbyCell?`, `locationCell?`, `finalDecision?`, `finalDecisionAt?` | Publicación, audiencia, geografía aproximada y decisión final. `timestamp` es Unix en milisegundos; el voto dura cinco minutos. |
| `caprices/{documentID}/votes/{voterId}` | `option` (`1` o `2`), `voterId`, `timestamp` | Un voto por usuario y capricho; puede actualizarse durante el plazo permitido. |
| `caprices/{id}/comments/{commentId}` | `userId`, `username`, `text` (1–200 caracteres), `createdAt` | Comentarios asociados a la publicación. |
| `caprices/{id}/media/image` | `imageUrl`, `userId`, `createdAt` | Foto del capricho; admite imágenes WebP codificadas o enlaces HTTPS, manteniendo compatibilidad con publicaciones anteriores. |
| `caprices/{id}/reports/{reporterId}` | `capriceId`, `capriceOwnerUserId`, `reporterUserId`, `reason`, `details?`, `createdAt` | Denuncia de una publicación, con motivo y detalles opcionales. |
| `users/{uid}/reportedCaprices/{id}` | `capriceId`, `capriceOwnerUserId`, `reason`, `createdAt` | Registro privado que permite ocultar la publicación al denunciante. |

La audiencia de una publicación privada se guarda en `visibleToUserIds`; *General* usa una zona aproximada (`nearbyCell`) y las distancias entre amigos se calculan con `locationCell`, sin guardar nunca el GPS exacto. Los clientes aplican filtros de amistad y bloqueos en pantalla, mientras que las reglas de Firestore validan la identidad, los permisos de cada colección y el cierre temporal de los votos con hora del servidor.

Además, las fotos se comprimen en el propio dispositivo en formato **WebP** antes de guardarse en la subcolección `media/image` para evitar costes de almacenamiento externo y reducir el consumo de datos, manteniendo compatibilidad de lectura con publicaciones anteriores.

### Comunicación entre servicios en los flujos principales

#### Flujo A: Publicación de un capricho y carga del feed cercano

```mermaid
sequenceDiagram
    actor U as Usuario
    participant App as App (Android / iOS)
    participant Loc as Servicio de Ubicación
    participant DB as Cloud Firestore
    participant Notif as Avisos Locales

    U->>App: Pulsa "Publicar capricho"
    App->>Loc: Solicita posición aproximada (si es público)
    Loc-->>App: Zona aproximada (sin GPS exacto)
    App->>App: Valida campos y comprime foto (WebP)
    App->>DB: Guarda capricho, media y audiencia
    DB-->>App: Confirmación de publicación
    App->>Notif: Programa aviso local a los 5 minutos
    Notif-->>U: Notifica al cerrar la encuesta
```

#### Flujo B: Votación en tiempo real, comentarios y veredicto

```mermaid
sequenceDiagram
    actor A as Amigo / Votante
    participant AppA as App Votante
    participant Auth as Firebase Auth
    participant DB as Cloud Firestore
    participant AppO as App Autor

    A->>AppA: Selecciona opción A o B (o comenta)
    AppA->>Auth: Comprueba la sesión activa
    Auth-->>AppA: Usuario autenticado
    AppA->>DB: Escribe el voto (reglas validan UID y plazo)
    DB-->>AppA: Voto confirmado
    DB-->>AppO: Evento en tiempo real (voto o comentario)
    AppO->>AppO: Recalcula porcentajes y actualiza la pantalla
    Note over AppO,DB: Tras el cierre, el autor puede confirmar su decisión final
    AppO->>DB: Guarda la decisión final
```

---

## 6. Desarrollo e implementación

Las aplicaciones son nativas. Comparten el contrato de Firestore y el comportamiento de los flujos principales, con las particularidades propias de Kotlin/Compose en Android y Swift/SwiftUI en iOS.

| Área | Android | iOS |
|---|---|---|
| **Interfaz y estado** | Jetpack Compose con estado reactivo gestionado en los ViewModels de cada pantalla. | SwiftUI con ViewModels observables y navegación independiente por pestaña. |
| **Asincronía** | Corrutinas de Kotlin para consultas, listeners en tiempo real y cancelación automática. | Swift Concurrency (`async/await`) y streams en vivo, cancelando tareas al cambiar de pantalla o sesión. |
| **Composición** | Factoría manual (`ViewModelFactory`) que inyecta repositorios y casos de uso. | Ensambladores propios (`Composition/`) y coordinador de sesión (`SessionCoordinator`). |
| **Datos locales** | Caché en memoria y almacenamiento local para perfiles, publicaciones, fotos y ubicación. | Cachés locales de perfiles e imágenes con limpieza coordinada al cambiar de cuenta. |
| **Servicios** | Firebase Auth/Firestore, ubicación del sistema y notificaciones locales. | Firebase Auth/Firestore, Core Location y UserNotifications. |

### Patrones y librerías principales

- **Patrones empleados:** Puertos y Adaptadores, *Repository* para abstraer Firestore y almacenamiento local, Casos de Uso de acción única, estado reactivo en ViewModels (MVVM), validación encadenada al crear caprichos, estrategia de cálculo de veredicto (`VerdictStrategy`) y construcción manual de dependencias sin frameworks pesados.
- **Librerías principales:** en Android usamos Jetpack Compose (Material 3), Kotlin Coroutines, Firebase Auth/Firestore, Credential Manager (Google Sign-In), Coil y WorkManager; en iOS, SwiftUI, Swift Concurrency, Firebase Apple SDK y Google Sign-In iOS SDK (versiones y licencias completas en [architecture/services-and-libraries.md](architecture/services-and-libraries.md)).

### Ejemplo representativo: validación de un voto en ambas plataformas

Un buen ejemplo de cómo las mismas reglas de negocio viven en la capa de aplicación, desacopladas de Firebase y de la interfaz, es `CastVoteUseCase` (impide votar tu propio capricho, valida la audiencia y comprueba el cierre a los 5 minutos antes de escribir en el repositorio):

```kotlin
// Android — application/usecase/voting/CastVoteUseCase.kt
suspend fun execute(caprice: Caprice, voterId: String, option: Int, allowChange: Boolean = false): Result<Unit> {
    if (caprice.userId == voterId) return Result.failure(IllegalStateException("No puedes votar en tu propio capricho"))
    if (!caprice.isVisibleTo(voterId)) return Result.failure(IllegalStateException("No tienes permiso para votar en este capricho"))
    if (PollTiming.isPollExpired(caprice.timestamp)) return Result.failure(IllegalStateException("La votación ya ha cerrado"))
    if (option != 1 && option != 2) return Result.failure(IllegalArgumentException("Opción inválida"))
    // ... comprobación de voto previo / bloqueo y guardado en voteRepository
}
```

```swift
// iOS — Application/Voting/CastVoteUseCase.swift
func execute(caprice: Caprice, voterID: String, option: Int, allowChange: Bool = false) async throws -> Vote {
    guard voterID != caprice.userID else { throw CastVoteError.ownCaprice }
    guard caprice.isVisible(to: voterID) else { throw CastVoteError.capriceNotVisible }
    guard option == 1 || option == 2 else { throw CastVoteError.invalidOption }
    guard currentTimestamp() < caprice.expirationTimestamp else { throw CastVoteError.pollClosed }
    let vote = Vote(capriceID: caprice.id, voterID: voterID, option: option, timestamp: currentTimestamp())
    return allowChange ? try await repository.updateVote(vote) : try await repository.castVote(vote)
}
```

---

## 7. Pruebas y validación

Para asegurar que ambas aplicaciones se comportan igual y no se rompen con cada cambio, combinamos pruebas automáticas, comprobaciones en nuestros propios teléfonos (**Redmi Note 15 Pro+** en Android y **iPhone 12** en iOS) y controles de calidad y rendimiento:

| Área | Android | iOS |
|---|---|---|
| **Pruebas unitarias** | **229 pruebas** en verde, sin fallos ni omitidas. | **229 pruebas** en simulador (**225** en verde y **4** omitidas que requieren emulador local de Firestore). |
| **Interfaz y accesibilidad** | Pruebas de pantalla en móvil real y auditoría de accesibilidad superada (**7/7**). | Pruebas de paridad entre plataformas y auditoría de accesibilidad superada (**7/7** en iPhone 12 y simulador). |
| **Rendimiento** | Arranque en frío de **803 ms** y en caliente de **196 ms** en una medición previa en móvil físico (Samsung Galaxy A53 5G). La nueva batería de arranque y fluidez de scroll registró **2.785 ms** en frío, **687 ms** en templado y **34,4 ms** por fotograma al ejecutarse en emulador (más lenta por la virtualización gráfica). | Suite específica de rendimiento para medir arranque en frío, vuelta a primer plano y fluidez de scroll en el feed. |
| **Rendimiento** | Arranque en frío de **803 ms** y en caliente de **196 ms** en una medición previa en móvil físico (Samsung Galaxy A53 5G). La nueva batería de arranque y fluidez de scroll registró **2.785 ms** en frío, **687 ms** en templado y **34,4 ms** por fotograma al ejecutarse en emulador (más lenta por la virtualización gráfica). | Batería XCTest **ejecutada: 3/3 pruebas superadas** en simulador iPhone 18 Pro y iPhone 12 físico. En el iPhone 12: arranque en frío de **1,53–1,83 s**; reanudación de **2,11–2,55 s**, con **1–3 tirones** (16,7–133,3 ms); scroll del feed de **5,06 s**. |
| **Calidad y CI** | Análisis estático sin errores, **SonarQube** superado (**81,2 %** de cobertura global, `0` bugs) y **GitHub Actions** en cada cambio. | **GitHub Actions** y análisis en **SonarQube Cloud**. |

### Casos de prueba y errores corregidos

Además de las suites automatizadas, se validaron los recorridos principales y casos de error relevantes en ambas plataformas:

| Caso | Condición y acción | Resultado esperado | Resultado obtenido |
|---|---|---|---|
| **Registro y edad mínima** | Intentar registrarse con `@username` ya existente o fecha menor de 13 años. | El formulario bloquea el alta con aviso claro sin crear cuenta incompleta. | Validado en Android e iOS (pruebas unitarias y móvil real). |
| **Publicación con foto** | Crear un capricho con imagen, categoría y precio en *Amigos* o *General*. | Se comprime a WebP, aparece en el feed y programa el aviso a 5 minutos. | Publicación visible en ambos clientes respetando audiencia. |
| **Voto en vivo y cierre** | Emitir voto, cambiar de opción antes de 5 min e intentar votar tras cerrar. | Porcentajes actualizados en vivo; voto fuera de plazo rechazado por app y Firestore. | Reglas y clientes bloquean votos tras los 5 minutos. |
| **Bloqueo mutuo** | Bloquear a un usuario desde su perfil o desde una denuncia. | Desaparecen recíprocamente de búsquedas, amigos y feeds. | Ocultación inmediata en ambos sentidos. |
| **Denuncia y comentarios** | Publicar comentario en vivo y denunciar un capricho de otro usuario. | El comentario sincroniza en tiempo real y el capricho denunciado se oculta. | Comprobado entre dos cuentas reales en físico. |
| **Sin conexión** | Abrir *Inicio* en modo avión y volver a activar la red. | Muestra contenido en caché con aviso de falta de red y permite reintentar. | Sin cierres; sincroniza al recuperar conexión. |

**Errores detectados y correcciones aplicadas durante las pruebas:**
- **Permisos en denuncias y comentarios:** al probar entre dos cuentas en físico fallaban algunas lecturas/escrituras; se ajustaron las reglas de Firestore y se protegieron los listeners en tiempo real.
- **Accesibilidad en pantalla:** la auditoría inicial detectó controles por debajo del área táctil recomendada (`48 dp`) y contrastes justos; se ampliaron los controles y se revalidó hasta lograr **7/7** en ambas plataformas.
- **Integración continua y tests desfasados:** al activar GitHub Actions en cada subida salieron a la luz tests de interfaz con firmas antiguas (`FeedItemsList` en Android y `AccessibilityAuditHost` en iOS), la falta del submódulo `shared-docs` en el checkout de CI y dos tests de registro en iOS con fecha de nacimiento del día actual; se corrigieron todos hasta dejar ambas CI en verde.

### Evidencias de calidad e integración continua

<table>
  <tr>
    <td align="center" width="50%">
      <img src="captures/quality/sonarqube-quality-gate.png" width="420" alt="Panel de SonarQube de Caprichómetro con Quality Gate Passed y 81,2 % de cobertura" /><br />
      <sub><strong>SonarQube (Android):</strong> Quality Gate superado, 81,2 % de cobertura global y 1,7 % de duplicación.</sub>
    </td>
    <td align="center" width="50%">
      <img src="captures/quality/github-actions-android-ci.png" width="420" alt="Ejecución en verde de Android CI en GitHub Actions" /><br />
      <sub><strong>GitHub Actions (Android):</strong> pruebas unitarias, análisis estático y compilación de tests en verde.</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="captures/quality/github-actions-ios-ci.png" width="460" alt="Ejecución en verde de iOS CI en GitHub Actions" /><br />
      <sub><strong>GitHub Actions (iOS):</strong> compilación, pruebas en simulador, cobertura con Slather y análisis en SonarQube Cloud en verde.</sub>
    </td>
  </tr>
</table>

### Resultado local de las pruebas en iOS

Las pruebas de iOS están organizadas por áreas del proyecto dentro de `CaprichometroTests`:

<p align="center">
  <img src="captures/testing/ios-test-target.png" width="360" alt="Suites XCTest organizadas dentro del target CaprichometroTests en Xcode" />
</p>

En la ejecución local en el simulador pasaron **225 pruebas**, con 4 omitidas (las que requieren emulador local de Firestore) y ningún fallo:

<p align="center">
  <img src="captures/quality/xcode-tests-ios.png" width="900" alt="Resumen gráfico de XCTest en Xcode: 225 aprobados, 4 omitidos y cero fallidos" />
</p>

### Resultado local de las pruebas en Android

En Android las pruebas unitarias se organizan por capas y módulos dentro de la carpeta de tests:

<p align="center">
  <img src="captures/testing/android-test-target.png" width="420" alt="Suites JUnit 5 organizadas dentro de app/src/test en Android" />
</p>

El resumen de la ejecución local confirma las **229 pruebas unitarias en verde**, sin fallos ni pruebas omitidas:

<p align="center">
  <img src="captures/quality/gradle-tests-android.png" width="900" alt="Resumen de pruebas unitarias en Android: 229 tests aprobados, 0 fallidos y 0 omitidos" />
</p>

---

## 8. Proceso de desarrollo y gestión del proyecto

El trabajo se organizó en cuatro etapas: análisis y contrato común, desarrollo de las funciones principales, paridad/accesibilidad y estabilización. Para mantener los mismos criterios, enlazamos `caprichometro_docs` en los repositorios de Android e iOS como el submódulo `shared-docs/`. Ahí reunimos el contrato de Firestore, fixtures JSON, reglas versionadas y decisiones técnicas. Cuando cambiaba un acuerdo compartido, actualizábamos la documentación y la revisión del submódulo para que ambas plataformas trabajaran con la misma referencia.

### Cómo compartíamos el contexto de trabajo

```mermaid
flowchart LR
    DOCS["Documentación compartida<br/>Reglas · ejemplos · acuerdos"]
    ANDROID["App Android"]
    IOS["App iOS"]
    GEMINI["Asistente de Android<br/>Antigravity / Gemini"]
    CODEX["Asistente de iOS<br/>Codex"]
    TEAM["Equipo<br/>revisa los cambios"]

    DOCS -->|"se comparte con"| ANDROID
    DOCS -->|"se comparte con"| IOS
    ANDROID -->|"da contexto"| GEMINI
    IOS -->|"da contexto"| CODEX
    GEMINI -->|"propone cambios"| TEAM
    CODEX -->|"propone cambios"| TEAM
    TEAM -->|"actualiza lo acordado"| DOCS
```

Por ejemplo, el [contrato de Firebase](architecture/firebase-data-contract.md) definía así dónde y cómo guardar cada voto:

```text
caprices/{documentID}/votes/{voterId}
  option: 1 o 2
  voterId: UID del votante
  timestamp: milisegundos desde Unix epoch
```

De este modo, Android e iOS guardaban el voto con el mismo formato. Los equipos y sus asistentes consultaban esa regla, y las pruebas con ejemplos comunes ayudaban a comprobar que se respetara.

- **Gestión visual:** seguimiento de tareas en **[Trello](https://trello.com/b/qGrs7urE/caprichometro)** por columnas (*Backlog / Ideas*, *Listo para empezar*, *En desarrollo*, *Pruebas / QA*, *Listo para integrar* y *Hecho*), diferenciando tareas por plataforma y tareas compartidas.
- **Flujo de trabajo en Git:** ramas independientes por funcionalidad (`feature/authentication`, `feature/friendships`, `feature/caprices`, `feature/voting`, `feature/profile`) integradas en `develop` y consolidadas en `main` para la entrega.
- **Reparto del trabajo:** ambos integrantes participamos en el desarrollo de las dos plataformas, la lógica, Firebase, las pruebas y la documentación; uno puso algo más de foco en optimización y rendimiento y el otro en la interfaz, realizándose el resto de forma compartida.
- **Cambios de planificación:** para mantener la app a coste cero, usamos avisos locales y compresión WebP en Firestore en lugar de Firebase Storage. También retiramos los workflows nocturnos pesados con emulador en GitHub Actions porque resultaban inestables y los sustituimos por una CI rápida y fiable en cada subida.
- **Hitos enlazados:** el tablero Trello recoge las etapas y tareas. Como referencias de integración están las ramas funcionales de Android e iOS y la [PR iOS #4](https://github.com/DanielLuzardo/caprichometro_ios/pull/4), que integra `develop` en `main` para la release. Las versiones finales de entrega figuran al inicio de esta memoria.

| Funcionalidad | Android | iOS |
|---|---|---|
| Autenticación | [feature/authentication](https://github.com/adrianrobaina102/Caprichometro-Android/tree/feature/authentication) | [feature/authentication](https://github.com/DanielLuzardo/caprichometro_ios/tree/feature/authentication) |
| Amistades | [feature/friendships](https://github.com/adrianrobaina102/Caprichometro-Android/tree/feature/friendships) | [feature/friendships](https://github.com/DanielLuzardo/caprichometro_ios/tree/feature/friendships) |
| Caprichos y feeds | [feature/caprices](https://github.com/adrianrobaina102/Caprichometro-Android/tree/feature/caprices) | [feature/caprices](https://github.com/DanielLuzardo/caprichometro_ios/tree/feature/caprices) |
| Votaciones | [feature/voting](https://github.com/adrianrobaina102/Caprichometro-Android/tree/feature/voting) | [feature/voting](https://github.com/DanielLuzardo/caprichometro_ios/tree/feature/voting) |
| Perfil | [feature/profile](https://github.com/adrianrobaina102/Caprichometro-Android/tree/feature/profile) | [feature/profile](https://github.com/DanielLuzardo/caprichometro_ios/tree/feature/profile) |

### Herramientas empleadas

- **Desarrollo y compilación:** Android Studio, Gradle y Macrobenchmark en Android; Xcode, Swift Package Manager e Instruments en iOS.
- **Backend y pruebas locales:** Firebase Authentication, Cloud Firestore y el emulador local de Firestore para probar reglas e integración.
- **Control de versiones e integración continua:** Git, GitHub y **GitHub Actions** para ejecutar las comprobaciones automáticas en cada cambio.
- **Calidad de código y cobertura:** Android Lint y **SonarQube** en local (con Docker) para Android, y **Slather** junto con **SonarQube Cloud** en iOS.
- **Diseño y organización:** **Figma** para los prototipos de pantalla y **Trello** para organizar las tareas del equipo.
- **Asistencia con IA generativa:** Antigravity/Gemini y Codex, detallados en el siguiente apartado.

---

## 9. Uso de herramientas de IA generativa

Se utilizaron asistentes de IA (**Antigravity/Gemini** en Android y **Codex** en iOS) como apoyo técnico durante el desarrollo. `shared-docs` les daba el contexto común: en Android se consultaban `agent-guides/common.md` y `agent-guides/android.md`; en iOS, `common.md` e `ios.md`. Codex consultaba también el contrato de Firebase al trabajar con datos y la guía de Git al integrar ramas o actualizar el submódulo. El equipo mantuvo el control de las decisiones, adaptó las propuestas a la arquitectura del proyecto y validó los cambios mediante compilación, pruebas y revisión en dispositivo real.

### Trabajo en Android (Antigravity / Gemini)

La forma de trabajo en Android siguió siempre un ciclo de **debate, implementación y revisión**: primero se planteaba y acordaba la solución con el asistente antes de modificar código, después se implementaba según lo decidido y, por último, se revisaba el resultado buscando posibles mejoras.

- **Diseño, paridad y rendimiento:** antes de reestructurar módulos u optimizar la carga de los feeds, se contrastaban distintas alternativas hasta acordar la opción más limpia; tras implementarla, se comprobaba con la batería de pruebas unitarias y mediciones de arranque en dispositivo físico.
- **Revisión y mejora continua en dispositivo:** ante errores de permisos en Firestore o detalles visuales detectados al probar en el teléfono, se analizaba la causa conjunta y se ajustaban reglas, vistas y tamaños táctiles hasta superar la auditoría de accesibilidad (`7/7`).

### Trabajo en iOS (Codex)

En iOS la IA se utilizó principalmente para contrastar código existente, simplificar vistas y diagnosticar fallos de compilación o pruebas:

- **Revisión de reglas y flujo de comentarios:** contraste entre las validaciones realizadas en la app y las reglas de Firebase para dejar claras las comprobaciones de servidor y cliente.
- **Simplificación de vistas y accesibilidad:** división de pantallas SwiftUI extensas en componentes más pequeños para resolver errores de compilación y revisión de escenarios de accesibilidad en simulador e iPhone (`7/7`).
- **Mejora de interfaz con la skill `Unslop UI`:** se utilizó como guía para detectar textos repetidos y elementos visuales que recargaban las tarjetas. El equipo aplicó las simplificaciones que mantenían la identidad de Caprichómetro y comprobó el resultado revisando las capturas del feed y del veredicto.

### Ejemplos de consultas y validación

A continuación se muestran ejemplos representativos de cómo se formularon las consultas en cada plataforma, qué decisión tomó el equipo y cómo se verificó el resultado:

#### Ejemplos en Android (Antigravity / Gemini)

| Consulta representativa | Decisión y cambio aplicado | Cómo se comprobó |
|---|---|---|
| «Queremos reducir los tiempos de carga en frío del feed de amigos sin romper la arquitectura actual. ¿Qué opciones tenemos antes de tocar código?» | Se debatieron las alternativas de caché y consultas por lotes; tras acordar el enfoque, se mantuvo la separación por capas y se optimizó la carga de autores y fotos fuera del hilo principal. | Ejecución de la batería de pruebas unitarias (`229/229`) y medición de arranque en dispositivo físico (`803 ms` en frío). |
| «Al denunciar un capricho o abrir comentarios en el móvil físico falla por permisos o se cierra la app. Revísalo frente a las reglas de Firestore y dime qué falla.» | Se contrastó el envío de campos con las reglas de Firebase y se protegieron los listeners en tiempo real antes de aplicar la corrección en la app. | Prueba real entre dos cuentas en dispositivo físico verificando que la denuncia se guarda y los comentarios cargan sin cierres. |
| «Ejecuta la auditoría de accesibilidad en el dispositivo y dime qué controles incumplen tamaño táctil o contraste.» | Se revisaron las incidencias detectadas y se ampliaron los controles de agarre y filas de opciones hasta alcanzar el mínimo recomendado (`48 dp`). | Reejecución de la auditoría automática de accesibilidad en el teléfono logrando **7/7** sin errores. |

#### Ejemplos en iOS (Codex)

| Consulta representativa | Decisión y cambio aplicado | Cómo se comprobó |
|---|---|---|
| «Revisa estas tarjetas de interfaz, quita textos repetidos y mantén la estética de Caprichómetro.» | Con apoyo de la skill `Unslop UI`, se simplificaron metadatos redundantes conservando la información clave de autor, ubicación, opción y estado. | Revisión visual de las capturas finales de feed, votación activa y veredicto, sin alterar la lógica de votos. |
| «Compara el modelo de Firestore y las reglas con el flujo de comentarios; señala qué valida el cliente y qué el servidor.» | Sirvió para ajustar la documentación y dejar claro qué comprobaciones realiza la app y cuáles garantizan las reglas de Firebase. | Contraste con el contrato de datos compartido, las reglas desplegadas y pruebas entre cuentas. |
| «Explica este error de compilación en SwiftUI y divide la vista para simplificarla.» | Se dividieron pantallas extensas en subcomponentes más pequeños manteniendo exactamente el mismo comportamiento y acciones. | Compilación en Xcode y comprobación en simulador e iPhone junto con la auditoría de accesibilidad (**7/7**). |

---

## 10. Conclusiones y trabajo futuro

- **Valoración de objetivos:** hemos conseguido crear una aplicación para Android e iOS con los flujos principales funcionando en las dos plataformas. También hemos podido comprobar la lógica con pruebas automatizadas y validar la interfaz en dispositivos reales. El resultado cumple el objetivo de ofrecer la misma aplicación en dos sistemas, respetando los controles propios de cada uno.
- **Dificultades y aprendizajes:**
  - **Desarrollo simultáneo en dos plataformas nativas:** mantener Android e iOS avanzando en paralelo con un equipo de dos personas resultó muy costoso y poco práctico. Cualquier cambio de diseño, regla de negocio o ajuste en Firestore obligaba a replicar la implementación, las pruebas y la validación visual por duplicado en dos ecosistemas distintos (Kotlin/Compose y Swift/SwiftUI), multiplicando el esfuerzo de coordinación y depuración.
  - **Operación sin servidor propio y pruebas en dispositivo:** trabajar sin backend propio exigió resolver la compresión de imágenes en el dispositivo y usar ubicación aproximada. Además, se comprobó la importancia de repetir y verificar las pruebas en dispositivo real cuando surgen fallos propios del entorno de automatización.
- **Limitaciones actuales:** al no utilizar un servidor propio ni planes de pago en Firebase, las notificaciones de actividad dependen de la app abierta o de alarmas locales y el tamaño de las fotos está acotado por el límite de documento de Firestore. En iOS no se pudieron integrar las notificaciones push remotas ni el inicio de sesión con Apple por no disponer de una cuenta Apple Developer de pago. La nueva batería de rendimiento se midió en Android en emulador y en iOS en simulador y en un iPhone 12 físico.
- **Trabajo futuro:**
  1. **Notificaciones en tiempo real** con la aplicación cerrada mediante mensajería push remota.
  2. **Almacenamiento de imágenes en Firebase Storage** para sustituir la compresión Base64 dentro de Firestore y mejorar la escalabilidad.
  3. **Seguridad en Firestore y filtrado de tráfico** reforzando reglas por colección y validación en servidor de audiencias selectivas.

---

## Fuentes consultadas
- Documentación oficial de Android Developers: Jetpack Compose, Material 3, WorkManager, Macrobenchmark y Accessibility Test Framework.
- Documentación oficial de Apple Developer: SwiftUI, Swift Concurrency, Core Location y UserNotifications.
- Documentación oficial de Firebase: Authentication, Cloud Firestore y Security Rules.
- W3C Web Accessibility Initiative (WAI): pautas WCAG 2.1 / WCAG 2.2 y guía WCAG2ICT.
