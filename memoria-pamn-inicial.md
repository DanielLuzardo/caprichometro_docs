# Memoria — Trabajo Final PAMN: Caprichómetro

- **Aplicación:** Caprichómetro (Android en Kotlin + Jetpack Compose / iOS en Swift + SwiftUI)
- **Grupo:** Grupo de prácticas 14
- **Versiones estables identificadas:**
  - Android `v1.0.0.0` — commit `aac63755dcb048292aa3ce6196ae29694af7777a` (6 de diciembre de 2026).
  - iOS `v1.0.0` — commit `047d8dc64bda36624fe2f092ac7cc5352c199289` (8 de diciembre de 2026).
- **Tablero de seguimiento:** [Caprichómetro en Trello](https://trello.com/b/qGrs7urE/caprichometro)

---

## 1. Introducción y objetivos

**Caprichómetro** es una aplicación móvil nativa social pensada para resolver dudas cotidianas sobre compras y planes en **5 minutos** mediante micro-encuestas binarias (*caprichos*). Frente a los chats grupales, donde las preguntas se pierden entre mensajes sin llegar a una conclusión clara, la aplicación estructura cada consulta con una pregunta, dos opciones (A/B), foto opcional, precio orientativo y un veredicto final trazable.

- **Público objetivo:** jóvenes y adultos que comparten decisiones rápidas de consumo o tiempo libre con su círculo cercano o con personas de su misma zona.
- **Objetivos y alcance:** ofrecer un recorrido de extremo a extremo (registro e inicio de sesión, red de amistades y bloqueos, creación en 7 categorías, feeds *Amigos* y *General*, votación en tiempo real con rectificación, comentarios en vivo, edición/borrado/denuncia, accesibilidad auditada y funcionamiento parcial sin conexión), buscando compatibilidad de datos y paridad de los flujos principales entre Android e iOS sin servidor propio.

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
| **RNF-02** | No funcional | Accesibilidad (contraste, áreas táctiles, lectores de pantalla) e interfaz bilingüe ES/EN. | Auditorías automatizadas y revisión manual con resultados, alcance e incidencias documentados; cambio de idioma integrado en Ajustes. |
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

La identidad visual usa un fondo oscuro (`#0F0F0F`) y acento lima (`#D4FF00`). El diseño evolucionó desde pantallas funcionales iniciales hacia tarjetas más compactas: se redujo la repetición de metadatos, se dio prioridad a la foto, el título y el resultado, y se hicieron más visibles la audiencia, el estado de la votación y el acceso a quienes votaron. Las capturas actuales muestran la misma tarea en ambas plataformas con controles nativos de cada sistema.

- **Android:** Jetpack Compose y Material 3, con soporte para TalkBack. La auditoría de accesibilidad en dispositivo obtuvo **7/7**.
- **iOS:** SwiftUI, navegación por pestañas y etiquetas para VoiceOver. La auditoría también obtuvo **7/7**; los resultados se resumen en el apartado 7.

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

Las dos aplicaciones separan presentación, acciones de aplicación y acceso a datos, aunque la distribución de carpetas no es idéntica. Las reglas de plazo y las estructuras compartidas se describen en contratos y se prueban en cada implementación; no se afirma que todos los detalles de ejecución sean idénticos.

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

> **[Pendiente: capturas de las carpetas del proyecto]** Incluir una captura de `domain/`, `application/usecase/`, `infrastructure/data/` e `infrastructure/ui/` en Android, y de `Domain/`, `Application/`, `Infrastructure/App/Composition/` e `Infrastructure/Presentation/` en iOS.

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
| `caprices/{id}/votes/{voterId}` | `option` (`1` o `2`), `voterId`, `timestamp` | Un voto por usuario y capricho; puede actualizarse durante el plazo permitido. |
| `caprices/{id}/comments/{commentId}` | `userId`, `username`, `text` (1–200 caracteres), `createdAt` | Comentarios asociados a la publicación. |
| `caprices/{id}/media/image` | `imageUrl`, `userId`, `createdAt` | Foto del capricho; el contrato admite WebP como data URI o URL HTTPS y mantiene lectura de `imageUrl` legado. |
| `caprices/{id}/reports/{reporterId}` y `users/{uid}/reportedCaprices/{id}` | autor, denunciante, razón, fecha | Registro de denuncias y publicaciones que el denunciante oculta. |

La audiencia de una publicación privada se guarda en `visibleToUserIds`; *General* usa una celda aproximada `nearbyCell`. La ubicación del usuario para distancias entre amigos se conserva como `locationCell` (celda de `0,05°`); no se persiste el GPS exacto. Los clientes aplican filtros de amistad y bloqueos, pero las reglas de Firestore no garantizan por sí solas todas las condiciones de audiencia, amistad y bloqueo: algunas comprobaciones siguen estando en las aplicaciones. El cierre temporal de votos sí se valida con tiempo de servidor en las reglas versionadas.

Las imágenes se reducen en el dispositivo antes de guardarse para limitar el tamaño transferido. Las nuevas escrituras usan la subcolección `media/image`; se conserva compatibilidad de lectura con `imageUrl` del documento principal en publicaciones antiguas. Las ubicaciones se transforman en celdas aproximadas para evitar guardar coordenadas GPS exactas.

Dos decisiones clave condicionaron el modelo de datos:
1. **Imágenes optimizadas en cliente:** en lugar de usar un almacenamiento de archivos aparte, las fotos se comprimen localmente en formato **WebP** por debajo de `550 KB` antes de guardarse, reduciendo consumo de datos y manteniendo compatibilidad en ambas plataformas.
2. **Privacidad de ubicación aproximada:** el feed *General* no guarda ni muestra coordenadas GPS exactas, sino una zona geográfica aproximada calculada en el dispositivo.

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
    AppA->>DB: Escribe el voto; las reglas comprueban UID y plazo
    DB-->>AppA: Voto confirmado
    DB-->>AppO: Evento en tiempo real (nuevo voto / comentario)
    AppO->>AppO: Recalcula porcentajes y actualiza la pantalla
    Note over AppO,DB: Tras el cierre, el autor puede confirmar su decisión final
    AppO->>DB: Guarda finalDecision y finalDecisionAt
```

---

## 6. Desarrollo e implementación

Las aplicaciones son nativas. Comparten el contrato Firestore y el comportamiento esperado de los flujos principales, con diferencias de implementación propias de Kotlin/Compose y Swift/SwiftUI. El estado se conserva en ViewModels y se observa desde la interfaz; no se guarda en Firestore salvo que forme parte del modelo.

| Área | Android | iOS |
|---|---|---|
| **Interfaz y estado** | Compose recoge `StateFlow` desde ViewModels con ciclo de vida; `HomeFeedViewModel` mantiene feed, paginación, ubicación y resultados en `HomeFeedState`. | SwiftUI observa ViewModels `@Observable`; `CapriceFeedViewModel` mantiene publicaciones, carga, ubicación y paginación. |
| **Asincronía** | Corrutinas con `viewModelScope`; operaciones de datos detrás de casos de uso y repositorios. | `async/await`, `Task` y listeners/streams de Firebase; las tareas se cancelan al salir o cambiar de sesión cuando corresponde. |
| **Composición** | `ViewModelFactory` crea repositorios y casos de uso de forma manual. | `Infrastructure/App/Composition/` ensambla dependencias; `SessionCoordinator` coordina el estado de sesión. |
| **Datos locales** | Cachés acotadas para perfiles, publicaciones, fotos y ubicación; la factoría expone controles de invalidación. | Cachés de perfiles, medios e imágenes; limpieza coordinada en cambios de sesión junto con los estados de cada feature. |
| **Servicios** | Firebase Auth/Firestore, ubicación Android y notificaciones locales. | Firebase Auth/Firestore, Core Location y UserNotifications. |

El detalle de los nombres y los límites de cada módulo está en el contrato compartido y en las carpetas indicadas en el apartado 4. La aplicación no incorpora un backend propio ni microservicios.

---

## 7. Pruebas y validación

- **Android (Samsung Galaxy A53 5G, Android 16):** el recuento actual es de **213 pruebas unitarias**; el informe disponible registra **213/213** y `lintDebug` con 0 errores, aunque no identifica el SHA probado. En el smoke UI: perfil/autenticación **8/8**, caprichos **8/9** y Firestore **3 omitidas** por no acceder al emulador desde el teléfono. La auditoría de accesibilidad obtuvo **7/7**. El Macrobenchmark registró medianas de arranque frío de **803,49 ms** y caliente de **196,42 ms**.
- **iOS:** el proyecto también contiene **213 tests XCTest**. Las **64 pruebas de paridad añadidas más recientemente** pasaron **64/64** en simulador; no se ha repetido la suite completa de 213 después de añadirlas. La auditoría de accesibilidad obtuvo **7/7** en iPhone y simulador. XCTest de rendimiento pasó en ambos destinos con `Debug` y datos sintéticos.
- **CI:** Android ejecuta unit tests y lint y compila los instrumentados, pero no ejecuta estos últimos. iOS tiene `xcodebuild test` configurado para simulador.

> **[Pendiente: capturas de las pruebas]** Añadir aquí resultados de las suites de Android e iOS y de las auditorías de accesibilidad, indicando dispositivo, sistema y fecha.

---

## 8. Proceso de desarrollo y gestión del proyecto

El trabajo se organizó en cuatro etapas: análisis y contrato común, núcleo funcional, paridad/accesibilidad y estabilización. El repositorio de documentación mantiene el contrato de Firestore, fixtures JSON, reglas versionadas y decisiones técnicas para que los dos clientes contrasten sus cambios.

- **Gestión visual:** seguimiento de tareas en **[Trello](https://trello.com/b/qGrs7urE/caprichometro)** por columnas (*Backlog / Ideas*, *Listo para empezar*, *En desarrollo*, *Pruebas / QA*, *Listo para integrar* y *Hecho*), diferenciando tareas por plataforma y tareas compartidas.
- **Flujo de trabajo en Git:** ramas funcionales (`feature/authentication`, `feature/friendships`, `feature/caprices`, `feature/voting`, `feature/profile`) y ramas de integración `develop`/`main`. Las ramas son evidencia del trabajo por área; su existencia no significa que cada rama contenga cambios distintos de la versión final.
- **Reparto del trabajo:** ambos participamos en el desarrollo de las dos plataformas, la lógica, Firebase, las pruebas y la documentación. Adrian puso algo más de foco en optimización y rendimiento; Daniel, en la interfaz. El resto del trabajo se realizó de forma compartida.
- **Hitos enlazados:** el tablero Trello recoge las etapas y tareas. Como referencias de integración están las ramas funcionales de Android e iOS y la [PR iOS #4](https://github.com/DanielLuzardo/caprichometro_ios/pull/4), que integra `develop` en `main` para la release. Los tags y SHA completos de entrega están al inicio de esta memoria.

| Funcionalidad | Android | iOS |
|---|---|---|
| Autenticación | [feature/authentication](https://github.com/adrianrobaina102/Caprichometro-Android/tree/feature/authentication) | [feature/authentication](https://github.com/DanielLuzardo/caprichometro_ios/tree/feature/authentication) |
| Amistades | [feature/friendships](https://github.com/adrianrobaina102/Caprichometro-Android/tree/feature/friendships) | [feature/friendships](https://github.com/DanielLuzardo/caprichometro_ios/tree/feature/friendships) |
| Caprichos y feeds | [feature/caprices](https://github.com/adrianrobaina102/Caprichometro-Android/tree/feature/caprices) | [feature/caprices](https://github.com/DanielLuzardo/caprichometro_ios/tree/feature/caprices) |
| Votaciones | [feature/voting](https://github.com/adrianrobaina102/Caprichometro-Android/tree/feature/voting) | [feature/voting](https://github.com/DanielLuzardo/caprichometro_ios/tree/feature/voting) |
| Perfil | [feature/profile](https://github.com/adrianrobaina102/Caprichometro-Android/tree/feature/profile) | [feature/profile](https://github.com/DanielLuzardo/caprichometro_ios/tree/feature/profile) |

---

## 9. Uso de herramientas de IA generativa

Se utilizaron Antigravity/Gemini en el trabajo de Android y Codex en el de iOS para explorar soluciones, revisar código, preparar pruebas y pulir la interfaz. Los ejemplos siguientes son **instrucciones representativas para la memoria, redactadas/parafraseadas**; no son transcripciones literales de un historial de prompts.

| Instrucción representativa | Resultado y decisión humana | Cómo se comprobó |
|---|---|---|
| «Revisa estas tarjetas con la skill `unslop-ui`; quita textos que repitan el resultado y conserva la identidad visual de Caprichómetro.» | Se aceptó la recomendación de quitar rótulos redundantes y simplificar metadatos. Se conservaron los elementos que ayudan a reconocer autor, ubicación, opción y estado. | Revisión visual de las capturas finales de feed, votación activa y veredicto; no se cambió la lógica de votos. |
| «Compara el modelo Firestore y las reglas con el flujo de comentarios; señala qué valida el cliente y qué valida el servidor.» | Se usó el análisis para ajustar documentación/código de comentarios y explicitar los límites de las reglas. Se descartó cualquier conclusión que diera por protegida toda la audiencia solo por `visibleToUserIds`. | Contraste con `architecture/firebase-data-contract.md`, reglas versionadas y pruebas disponibles; la guía distingue validaciones de cliente de las que hace Firestore. |
| «Analiza por qué fallan los escenarios de accesibilidad y separa errores de la app de fallos de automatización.» | La IA ayudó a clasificar los resultados; no se aceptó como aprobada la ejecución iOS del 4 de diciembre (1/7). El equipo repitió la suite al día siguiente y el informe registró 7/7 en iPhone y simulador. | Contraste del primer `.xcresult` local con el informe compartido del 5 de diciembre; falta conservar también el `.xcresult` de la repetición. |
| «Explica el error de compilación de SwiftUI y divide la vista compleja para que el compilador pueda inferir sus tipos.» | Se aceptó dividir expresiones largas en subexpresiones pequeñas cuando el diagnóstico apuntaba al `ViewBuilder`; se revisó que los cambios conservaran el contenido y las acciones. | Compilación/pruebas de Xcode cuando se aplicó cada corrección; esta memoria no atribuye un resultado global verde a partir de una compilación aislada. |

El equipo decidió qué sugerencias aplicar, adaptó el código a las capas y contratos existentes y rechazó las que no tenían respaldo suficiente. La IA fue una herramienta de apoyo; la validación final depende de informes reproducibles y revisión humana, no de la respuesta generada.

---

## 10. Conclusiones y trabajo futuro

- **Valoración de objetivos:** hemos conseguido crear una aplicación para Android e iOS con los flujos principales funcionando en las dos plataformas. También hemos podido comprobar la lógica con pruebas automatizadas y validar la interfaz en dispositivos reales. El resultado cumple el objetivo de ofrecer la misma aplicación en dos sistemas, respetando los controles propios de cada uno.
- **Dificultades y aprendizajes:** trabajar sin servidor propio exigió resolver la compresión de imágenes en el dispositivo, usar ubicación aproximada y mantener contratos compatibles entre dos clientes nativos. También se comprobó que una suite puede fallar por el harness o por automatización del dispositivo, por lo que hay que guardar el `.xcresult` o reporte junto con las condiciones de ejecución.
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
