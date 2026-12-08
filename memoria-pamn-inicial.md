# Memoria — Trabajo Final PAMN: Caprichómetro

- **Aplicación:** Caprichómetro (Android en Kotlin + Jetpack Compose / iOS en Swift + SwiftUI)
- **Grupo:** Grupo de prácticas 14 *(sin nombres de integrantes, según normativa de entrega)*
- **Repositorios GitHub:**
  - Android: `https://github.com/adrianrobaina102/Caprichometro-Android` (entrega: `https://github.com/adrianrobaina102/Caprichometro`) — Tag `v1.0.0.0`
  - iOS: `https://github.com/DanielLuzardo/caprichometro_ios`
  - Contratos y documentación compartida: `https://github.com/DanielLuzardo/caprichometro_docs`
- **Tablero de seguimiento:** [Caprichómetro en Trello](https://trello.com/b/qGrs7urE/caprichometro)

---

## 1. Introducción y objetivos

**Caprichómetro** es una aplicación móvil nativa social pensada para resolver dudas cotidianas sobre compras y planes en **5 minutos** mediante micro-encuestas binarias (*caprichos*). Frente a los chats grupales, donde las preguntas se pierden entre mensajes sin llegar a una conclusión clara, la aplicación estructura cada consulta con una pregunta, dos opciones (A/B), foto opcional, precio orientativo y un veredicto final trazable.

- **Público objetivo:** jóvenes y adultos que comparten decisiones rápidas de consumo o tiempo libre con su círculo cercano o con personas de su misma zona.
- **Objetivos y alcance:** ofrecer un recorrido completo de extremo a extremo (registro e inicio de sesión, red de amistades y bloqueos, creación en 7 categorías, feeds *Amigos* y *General*, votación en tiempo real con rectificación, comentarios en vivo, edición/borrado/denuncia, accesibilidad verificada y funcionamiento parcial sin conexión) manteniendo **paridad funcional y de datos** entre Android e iOS sin servidor propio.

---

## 2. Análisis de requisitos y casos de uso

### Requisitos funcionales y no funcionales

| ID | Tipo | Descripción | Criterio de verificación |
|---|---|---|---|
| **RF-01** | Funcional | Registro e inicio de sesión con correo o Google, eligiendo un `@username` único. | Verificación de credenciales, fecha de nacimiento obligatoria y reserva única del nombre de usuario. |
| **RF-02** | Funcional | Gestión de amistades (búsqueda, solicitudes, aceptación/rechazo, enlaces de invitación) y bloqueos mutuos. | Ocultación mutua de perfiles, búsquedas y publicaciones al bloquear a un usuario. |
| **RF-03** | Funcional | Creación de caprichos en 7 categorías (*Compra*, *Plan*, *Ropa*, *Tecnología*, *Comida*, *Viajes*, *Otro*), foto opcional y precio. | Validación de campos obligatorios, compresión automática de imagen y filtrado por audiencia elegida. |
| **RF-04** | Funcional | Feeds *Amigos* (orden cronológico) y *General* (publicaciones cercanas por zona aproximada) paginados de 10 en 10. | Carga desde caché local primero, orden cronológico en *Amigos* y distancia aproximada en *General*. |
| **RF-05** | Funcional | Votación de 5 minutos en tiempo real, cambio de voto mientras siga abierta y decisión final del autor. | Registro único de voto, cuenta atrás sincronizada y actualización en vivo de porcentajes. |
| **RF-06** | Funcional | Comentarios en vivo, edición antes del primer voto, borrado y denuncia de contenido inapropiado. | Guardado de comentarios y denuncias, con opción directa de bloquear al autor. |
| **RNF-01** | No funcional | Arquitectura Hexagonal desacoplada entre lógica de negocio, casos de uso y servicios externos. | Reglas de dependencia verificadas automáticamente en ambas plataformas. |
| **RNF-02** | No funcional | Accesibilidad (contraste AA, áreas táctiles amplias, lectores de pantalla) e interfaz bilingüe ES/EN. | Auditorías automáticas de accesibilidad superadas y cambio de idioma integrado en Ajustes. |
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
        F2["Explorar tarjetas (10 en 10)"]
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

La navegación principal se organiza en **tres pestañas**: **Inicio**, **Crear** y **Perfil**. La pestaña *Inicio* separa las dudas del círculo cercano (*Amigos*) de las publicaciones públicas cercanas (*General*), cargando bloques de **10 tarjetas** conforme el usuario hace scroll.

Toda la interfaz adopta un tema oscuro de alto contraste (`#0F0F0F` con acento lima `#D4FF00`), tipografía legible, jerarquía visual limpia sin iconos decorativos redundantes y estados vacíos o de error explícitos con acción de reintento.

- **Android:** desarrollada con Jetpack Compose y Material 3, adaptada a pantallas completas (*edge-to-edge*), áreas táctiles mínimas de `48 dp` y soporte semántico para TalkBack.
- **iOS:** desarrollada con SwiftUI, navegación independiente por pestaña, áreas táctiles de referencia de `44 pt` y etiquetas adaptadas para VoiceOver.

### Capturas comparativas — Android e iOS

Caprichómetro ofrece el mismo recorrido principal en ambas plataformas. Estas parejas muestran el feed, la sección Tu gente, los recuerdos y las estadísticas; cada versión conserva los componentes visuales propios de Android o iOS.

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

---

## 4. Arquitectura de la aplicación

Ambas plataformas comparten una **Arquitectura Hexagonal (Puertos y Adaptadores)** con flujo unidireccional de estado. Esta separación permite que las reglas del juego (duración de 5 minutos, cálculo de veredicto, validaciones) sean idénticas y fáciles de probar sin depender de la interfaz ni de Firebase.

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
- **Infraestructura:** implementa los puertos conectándose con Firebase, la ubicación del teléfono, el sistema de avisos locales y la caché en memoria.

---

## 5. Gestión de datos y comunicación entre servicios

Para operar sin servidor propio (plan gratuito Firebase Spark), toda la persistencia se apoya en **Cloud Firestore** organizada en colecciones principales (`users`, `usernames`, `friendships`, `userBlocks`, `caprices`) y subcolecciones por capricho (`votes`, `media`, `comments`, `reports`), además de un registro privado de denuncias por usuario.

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
    AppA->>Auth: Verifica sesión activa
    Auth-->>AppA: Token de usuario válido
    AppA->>DB: Transacción atómica en votes (comprueba < 5 min)
    DB-->>AppA: Voto confirmado
    DB-->>AppO: Evento en tiempo real (nuevo voto / comentario)
    AppO->>AppO: Recalcula porcentajes y actualiza la pantalla
    Note over AppO,DB: Pasados 5 minutos el autor registra su decisión final
    AppO->>DB: Guarda decisión final (A o B)
```

---

## 6. Desarrollo e implementación

Aunque Android e iOS son desarrollos 100 % nativos, comparten exactamente el mismo contrato de datos, las mismas reglas de negocio y la misma experiencia de usuario:

| Área | Android | iOS |
|---|---|---|
| **Interfaz** | Jetpack Compose + Material 3 | SwiftUI |
| **Asincronía y estado** | Corrutinas Kotlin y flujos reactivos de estado | Swift Concurrency (`async/await`) y streams reactivos |
| **Imágenes y caché** | Compresión WebP local y caché acotada en memoria (`4 MiB`) | Compresión WebP nativa y caché en memoria gestionada |
| **Servicios del sistema** | Inicio con Google, ubicación bajo demanda y avisos en segundo plano | Inicio con Google, Core Location y notificaciones locales |
| **Seguridad adicional** | Validación de integridad de la app (App Check) y tráfico cifrado | Reglas estrictas de Firestore y almacenamiento seguro de sesión |

---

## 7. Pruebas y validación

La calidad del sistema se ha verificado mediante pruebas automáticas compartidas (validación de contratos JSON entre plataformas, límites de arquitectura y reglas de negocio) y pruebas sobre hardware real:

- **Android (Samsung Galaxy A53 5G, Android 16):**
  - **Pruebas unitarias:** `213` casos superados sin fallos ni omisiones (lógica de negocio, arquitectura hexagonal, contraste WCAG, ciclo de vida de caprichos y comentarios).
  - **Análisis estático:** `0` errores de `lint`.
  - **Pruebas en dispositivo físico:** pruebas de interfaz (`8/8` en perfil y autenticación; `8/9` en flujo de caprichos por un cambio en el selector horizontal) y auditoría automática de accesibilidad (`7/7` superada tras ampliar los controles táctiles a `48 dp`).
  - **Rendimiento real medido:** arranque en frío con mediana de **803,49 ms**, arranque en caliente de **196,42 ms** y scroll fluido del feed.
- **iOS:**
  - Batería de pruebas unitarias cubriendo autenticación, registro, votación en vivo, carga del feed por lotes de 30 autores, decodificación compartida de datos, límites hexagonales y accesibilidad.

> **[ESPACIO PARA EVIDENCIAS — Apartado 7]**
> - *Capturas de ejecución de pruebas en Android e iOS y capturas de errores controlados (aviso sin conexión, cierre de encuesta y validación de formularios).*

---

## 8. Proceso de desarrollo y gestión del proyecto

El trabajo se organizó de forma iterativa en **4 etapas** (análisis y contrato común, núcleo funcional, paridad/accesibilidad y estabilización en dispositivo real), manteniendo un repositorio compartido de documentación y contratos separado de las dos aplicaciones nativas.

- **Gestión visual:** seguimiento de tareas en **[Trello](https://trello.com/b/qGrs7urE/caprichometro)** por columnas (*Backlog / Ideas*, *Listo para empezar*, *En desarrollo*, *Pruebas / QA*, *Listo para integrar* y *Hecho*), diferenciando tareas por plataforma y tareas compartidas.
- **Flujo de trabajo en Git:** ramas independientes por funcionalidad integradas en `develop` y consolidadas en `main` bajo la versión etiquetada `v1.0.0.0`.
- **Coordinación del equipo:** desarrollo en paralelo (un responsable en Android y otro en iOS) validando cada cambio de modelo contra fixtures JSON compartidos.

---

## 9. Uso de herramientas de IA generativa

Se utilizaron asistentes de IA generativa (**Antigravity / Gemini** en Android y **Codex** en iOS) como apoyo para estructurar módulos, redactar baterías de pruebas, auditar accesibilidad y diagnosticar errores. **Todas las propuestas generadas se revisaron manualmente, se contrastaron con los contratos de datos y se validaron compilando y ejecutando en dispositivo real.**

- **Ejemplo 1 (Depuración de permisos y cierres inesperados):** al detectar un error de permisos en las denuncias y un fallo al abrir comentarios en dispositivo real, la IA ayudó a contrastar la petición con las reglas de Firestore y a proteger los escuchadores en tiempo real; se verificó la corrección probando el flujo completo entre dos cuentas reales.
- **Ejemplo 2 (Auditoría de accesibilidad en dispositivo físico):** se generaron comprobaciones automáticas de accesibilidad que detectaron botones y filas por debajo de `48 dp`; tras ajustar los tamaños, se volvió a ejecutar la auditoría en el teléfono físico logrando `7/7` en verde.
- **Ejemplo 3 (Sincronización de avisos y carga por lotes en iOS):** al pasar a consultas por bloques de 30 amigos y al editar caprichos antes del primer voto, la IA asistió en la adaptación de pruebas unitarias y en la renovación del aviso local conservando el tiempo restante original, validado en simulador.
- **Ejemplo 4 (Refinamiento de interfaz):** en iOS se utilizó la skill `unslop-ui` de Codex como guía para revisar las pantallas y quitar contenido redundante, como textos que repetían el resultado ya visible, etiquetas innecesarias y elementos visuales que ocupaban espacio sin aportar información. Los cambios se revisaron sobre la interfaz de la app.

---

## 10. Conclusiones y trabajo futuro

- **Valoración de objetivos:** se han cumplido los objetivos funcionales y técnicos propuestos. Android e iOS ofrecen el recorrido completo sobre un mismo esquema en Firebase, con arquitectura desacoplada, rendimiento medido en hardware real y accesibilidad contrastada.
- **Dificultades y aprendizajes:** trabajar sin servidor propio exigió resolver la compresión de imágenes en el dispositivo, trabajar con ubicación aproximada por zonas para proteger la privacidad y alinear comportamientos entre dos plataformas nativas (paginación, caché local y actualización en tiempo real).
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
