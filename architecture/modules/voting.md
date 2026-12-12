# 🗳️ Arquitectura del Módulo de Votaciones (`voting`) — Caprichómetro

Documento técnico y de referencia compartida para Android e iOS sobre el módulo de **Votaciones en Tiempo Real (`feature/voting`)**.

---

## 🎯 1. Responsabilidad del Módulo

El módulo de votaciones es el núcleo interactivo de Caprichómetro. Permite que:
1. Los amigos aceptados (en caprichos privados / de audiencia selectiva) y los usuarios autenticados no bloqueados (en caprichos públicos marcados con `nearbyCell` para **General / Para ti**) emitan un voto irrevocable por la opción 1 (`answer1`) o la opción 2 (`answer2`) dentro de los 5 minutos (`PollTiming.POLL_DURATION_MILLIS = 300_000L`).
2. Se garantice la **idempotencia total** mediante documento por `voterId` y transacción en servidor (`db.runTransaction` en Android e iOS).
3. Tanto el autor del capricho como quienes ya hayan votado observen los **porcentajes y recuentos en vivo** mediante un canal en tiempo real (`Flow` / `AsyncThrowingStream` / `SnapshotListener`).
4. Al expirar la cuenta atrás de 5 minutos, se cierre la recepción de votos, se calcule el veredicto definitivo mediante `StandardVerdictStrategy` y el autor pueda confirmar (o rectificar en Android) su **decisión final (`finalDecision`)** avisando a sus amigos.

---

## 💾 2. Contrato de Datos en Firestore (`firebase-data-contract.md`)

Para evitar conflictos de concurrencia al escribir votos concurrentes sobre el documento del capricho, los votos se almacenan en una **subcolección dedicada**:

### Ruta del Documento:
`caprices/{capriceId}/votes/{voterId}`

> [!IMPORTANT]
> El ID del documento es exactamente el `voterId` (UID de Firebase Auth). Esto garantiza que si un usuario pulsa varias veces o intenta enviar múltiples votos, la operación sobreescribe su único voto en lugar de duplicarlo.

### Estructura del Documento:
```json
{
  "option": 1,
  "voterId": "pB2qZ8...uid_del_votante",
  "timestamp": 1730938000000
}
```

| Campo | Tipo Firestore | Tipo Kotlin | Tipo Swift | Descripción |
| :--- | :---: | :---: | :---: | :--- |
| `option` | `Number` (entero) | `Int` | `Int` | `1` para la primera opción (`answer1`) o `2` para la segunda (`answer2`). |
| `voterId` | `String` | `String` | `String` | UID del usuario que emite el voto. |
| `timestamp` | `Number` (milisegundos) | `Long` | `Int64` | Momento exacto (epoch ms) en que se emitió el voto. |

---

## 🏛️ 3. Patrones de Diseño de Software Aplicados

### A. Patrón Estado (`State Pattern`) — Ciclo de Vida del Capricho / Encuesta

En lugar de anidar múltiples banderas booleanas e `if/else` en las vistas (`isExpired`, `hasVoted`, `isAuthor`), la encuesta se modela mediante una máquina de estados limpia:

```mermaid
stateDiagram-v2
    [*] --> ActivePollState: Capricho creado (< 5 min, amigo no ha votado)
    ActivePollState --> VotedPollState: Amigo emite voto (Opción 1 o 2)
    ActivePollState --> ExpiredPollState: Tiempo actual >= timestamp + 300_000
    VotedPollState --> ExpiredPollState: Tiempo actual >= timestamp + 300_000
    ActivePollState --> AuthorPollState: El usuario actual es el autor de la duda
    AuthorPollState --> ExpiredPollState: Tiempo actual >= timestamp + 300_000
    ExpiredPollState --> [*]: Muestra pantalla de veredicto final (ResultScreen/ResultView)
```

#### Estados del Patrón:
1. **`ActivePollState`:**
   - La encuesta está dentro de los 5 minutos y el usuario es un amigo que aún no ha votado.
   - **Comportamiento UI:** Botones de las dos opciones activos y pulsables; porcentajes de recuento ocultos para no sesgar la decisión.
2. **`VotedPollState`:**
   - El amigo ya emitió su voto (guarda cuál eligió).
   - **Comportamiento UI:** Botones deshabilitados con checkmark en la opción elegida; barras de porcentaje en vivo visibles con los votos del grupo.
3. **`AuthorPollState`:**
   - Quien visualiza es el creador de la duda.
   - **Comportamiento UI:** No puede votar en su propio capricho; visualiza en tiempo real los votos y porcentajes que van llegando de sus amigos.
4. **`ExpiredPollState`:**
   - Han transcurrido más de 300.000 ms (5 minutos).
   - **Comportamiento UI:** Encuesta formalmente cerrada. La pantalla activa conserva los porcentajes congelados y resalta la opción ganadora con el distintivo `🏆 GANADOR`. En la vista del autor, tras finalizar el tiempo, se transiciona automáticamente (o mediante el botón explícito) a la pantalla de veredicto final (`ResultScreen`), mostrando titular, desglose de votos y ganador en verde lima.

---

### B. Patrón Estrategia (`Strategy Pattern`) — Veredicto Final

Para resolver el resultado de la votación al expirar los 5 minutos de forma desacoplada y 100% testable:

```mermaid
classDiagram
    class VerdictStrategy {
        <<interface>>
        +calculate(option1Votes: Int, option2Votes: Int, answer1Text: String, answer2Text: String) VerdictResult
    }
    class StandardVerdictStrategy {
        +calculate(...) VerdictResult
    }

    VerdictStrategy <|.. StandardVerdictStrategy
```

`StandardVerdictStrategy` implementa `VerdictStrategy` en Android e iOS cubriendo de manera uniforme las tres resoluciones posibles:
1. **Mayoría (`winningOption = 1` o `2`):** Cuando una opción supera a la otra. Veredicto: *"¡Tus amigos han hablado!"*.
2. **Empate técnico (`winningOption = null`, `totalVotes > 0`):** Igualdad de votos entre ambas opciones. Veredicto: *"¡Empate técnico (50/50)!"*.
3. **Sin votos (`winningOption = null`, `totalVotes == 0`):** Nadie votó durante los 5 minutos. Veredicto: *"Sin respuestas — Tus amigos te han dejado con la duda"*.

---

## 🧱 4. Estructura de Clases y Capas (Arquitectura Hexagonal)

### 🌿 Capa de Dominio (`Domain`)
- **`Vote` (Data Class / Struct):** Modelo puro e inmutable con `capriceId`, `voterId`, `option` (1 o 2) y `timestamp`.
- **`PollTiming` (Object / extensión en `Caprice`):** Constante pura `300_000L` (5 min), `calculateTriggerTime`, `isPollExpired` y `remainingMillis` sin dependencias del sistema.
- **`PollState` (Sealed Interface / Enum con estado):** Define los 4 estados del Patrón Estado (`Active`, `Voted`, `Author`, `Expired`).
- **`VerdictResult` (Data Class):** Representa el resultado calculado (`winningOption`, porcentajes, `totalVotes`, titular y subtítulo).
- **`VerdictStrategy` (Interface) + `StandardVerdictStrategy`:** Contrato e implementación estándar para mayoría, empate y ausencia de votos.
- **`VoteRepository` (Puerto de Dominio):**
  - `castVote(vote: Vote): Result<Unit>`
  - `observeVotes(capriceId: String): Flow<List<Vote>>` / `AsyncThrowingStream`
  - `getUserVote(capriceId: String, voterId: String): Result<Vote?>`
  - `getVotesForCaprice(capriceId: String): Result<List<Vote>>`

### ⚙️ Capa de Aplicación (`Application` / Casos de Uso)
- **`CastVoteUseCase`:** Valida usuario, no-autoría, visibilidad (`visibleToUserIds` o `nearbyCell` público), ventana activa (< 5 min), amistad/bloqueos y delega en `VoteRepository`.
- **`ObserveVotesUseCase`:** Expone el flujo en tiempo real de votos de un capricho.
- **`CalculateVerdictUseCase`:** Aplica `VerdictStrategy` filtrando votos pertenecientes al `caprice.id`.
- **`UpdateFinalDecisionUseCase` / `ConfirmFinalDecisionUseCase`:** Valida autoría y cierre del plazo y persiste `finalDecision` (`1`/`2`) y `finalDecisionAt`.

### 🔌 Capa de Infraestructura (`Infrastructure`)
- **`FirestoreVoteRepository` (Adaptador de Persistencia):** Implementa `VoteRepository` sobre `caprices/{capriceId}/votes/{voterId}` con **`db.runTransaction`** en ambas plataformas y `callbackFlow` / `snapshots` para escucha en vivo.
- **`ActivePollViewModel`:** Orquesta `PollState`, cuenta atrás segundo a segundo, emisión de voto, resolución de zona aproximada (`GetApproximatePlaceNameUseCase`) y guardado/rectificación de `finalDecision`.
- **`ActivePollScreen` / `ActivePollView`:** Vista declarativa reactiva con visor ampliable (`FullScreenImageViewer`), avatar/perfil interactivo y píldora compartida de ubicación (`CapriceLocationPill` en Android).
- **`ResultScreen` / `ResultView`:** Pantalla de veredicto definitivo con barras animadas `ResultBar`, tarjeta de decisión final (`FinalDecisionCard`) con rectificación en Android y retorno al feed o perfil.


## 🍎 5. Estado iOS — primer paso: guardar el voto (8 de noviembre de 2026)

Esta etapa se conserva como historial; se amplía con la escucha del apartado 6.

Implementado en `feature/voting`, contrastado con Android `057fad1`. El estado anterior de este documento describe el módulo completo y la referencia Android; iOS solo incorpora aquí persistencia y recuperación, además de la lectura previa de Estadísticas.

```text
ActivePollView: comprueba el voto propio al entrar
    └── ActivePollViewModel.loadVote > VoteRepository.getUserVote (servidor)
        ├── Existente: marcar su opción y desactivar botones
        ├── Ausente: habilitar para un amigo mientras esté abierto
        └── Error: mantener desactivado y ofrecer reintento

Pulsar opción 1 o 2
    └── ActivePollViewModel.castVote > CastVoteUseCase.execute
        └── FirestoreVoteRepository.castVote (transacción)
            ├── Leer capricho actual y voto propio
            ├── Si ya existe: devolver el voto guardado sin modificarlo
            ├── Si es nuevo: comprobar amistad aceptada, ambos bloqueos, autor y plazo
            └── Escribir caprices/{capriceID}/votes/{UID}
                option: Int (1/2), voterId: String, timestamp: Int64 (ms)
```

`CastVoteUseCase` comprueba identificadores, opción, autor y vencimiento antes de delegar. La transacción revalida el documento del capricho y la elegibilidad con las lecturas anteriores a la escritura; revalida sesión/hora antes de guardar y no modifica estado de UI dentro del callback. El repositorio devuelve el voto confirmado para que otra pestaña/dispositivo o un reintento no hagan marcar una opción distinta a la que ya estaba guardada. `getUserVote` valida 1/2; admite `voterId` ausente usando el UID del documento y timestamp ausente como 0, igual que la lectura compatible existente.

La vista mantiene pregunta, foto, perfil del autor y cuenta atrás. Muestra comprobación/guardado/error y permite reintentar; bloquea acciones repetidas y descarta respuestas canceladas o de otra cuenta. `CapriceComposition` conecta el nuevo ViewModel. Las previews reciben repositorios ficticios. No se añaden paquetes, inicializaciones de Firebase ni cambios en el proyecto Xcode.

El ID por UID garantiza una ruta única; no garantiza por sí solo un voto inmutable. iOS conserva el primero mediante transacción; Android `057fad1` usa `set`, que puede sobrescribir el documento. No se han desplegado reglas nuevas: estas comprobaciones no representan protección global frente a todos los clientes y utilizan el reloj del dispositivo.

**Verificado:** compilación con SDK 27.2 para iOS Simulator arm64; 40 comprobaciones temporales de caso de uso/ViewModel y 42 de regresión de Estadísticas con repositorios ficticios. Sin simulador/Canvas, suites XCTest ni Firebase real. **Pendiente:** prueba real de transacciones, permisos, concurrencia, voto entre iOS/Android y restauración al reabrir con cuentas de prueba.

**Siguientes pasos:** observar votos en tiempo real, porcentajes/barras del poll, pantalla de resultados y veredictos de recuerdos. No se dan por implementados `PollState`, `ObserveVotesUseCase`, `CalculateVerdictUseCase` ni las estrategias de veredicto en iOS.


## 🍎 6. Estado iOS — votos y porcentajes en tiempo real (8 de noviembre de 2026)

Esta etapa se conserva como historial y se amplía con los resultados del apartado 7. Implementado sobre el paso anterior, contrastado con `ActivePollScreen`/`ActivePollViewModel` de Android `057fad1`.

```text
ActivePollView .task(id: UID + acceso + segundo plano + reintento)
    └── ActivePollViewModel.observeVotes (espera/cancela la observación anterior)
        └── ObserveVotesUseCase > VoteRepository.observeVotes
            └── FirestoreVoteRepository: caprices/{capriceID}/votes
                query.snapshots(includeMetadataChanges: true)
                    └── AsyncThrowingStream<[Vote], Error> (solo último snapshot)
                        └── VoteSummary: cantidades por opción, total y porcentajes
                            └── PollOptionCard: barra animada + porcentaje + selección
```

El adaptador comparte el decodificador de `getVotes`, filtra snapshots de caché o con escrituras pendientes y espera la confirmación del servidor. Hasta la primera respuesta muestra carga; una lista vacía confirmada muestra cero. Al cancelar el flujo, se cancela la tarea del adaptador y el SDK retira su listener. No se consulta Firestore desde el reloj.

La observación pertenece a la vista mediante una tarea que permanece esperando el flujo. El ViewModel tiene una sola tarea interna, la cancela/espera antes de reemplazarla y usa versiones/UID para descartar datos antiguos. Cambiar de cuenta o perder acceso elimina las cifras; segundo plano conserva el último recuento y cancela la escucha, que se retoma al volver. Abrir perfiles/hojas no se trata mediante un `onDisappear` manual. Un error mantiene el recuento conocido y ofrece reintento; no se transforma en una lista vacía. Si la escucha confirma el voto mientras termina su envío, no se muestra un fallo de guardado engañoso.

Android e iOS muestran porcentajes para el autor, para quien ya votó y en caprichos cerrados. Un amigo sin votar ve el total y el mensaje para votar, con los porcentajes ocultos. El flujo también detecta el voto propio emitido desde otro dispositivo y bloquea otro envío; una lectura puntual antigua no borra la selección recibida en vivo. La cuenta atrás continúa desactivando votos al llegar a cero. El detalle conserva el recuento; no abre todavía una pantalla final ni añade un trofeo/veredicto.

`VoteSummary` cuenta opciones 1/2 y calcula el porcentaje decimal sin divisiones por cero. Las etiquetas truncan a entero como Android (2 de 3 produce 66 %), y la barra usa la proporción decimal. `PollOptionCard` usa fondo `#1A1A1D`, lima `#D4FF00`, borde `#2C2C30`, esquinas de 14, círculo de 28 y animación de 0,3 s. El borde se dibuja hacia dentro con `strokeBorder`; la fila del `Form` deja 2 puntos laterales para que no se recorte el contorno. Los archivos nuevos pertenecen al target por la carpeta sincronizada; previews con flujos ficticios. No se añaden campos, paquetes, reglas o inicializaciones de Firebase. El ocultamiento previo al voto es de presentación, sin protección nueva de servidor.

Verificación: compilación con SDK 27.2 para iOS Simulator arm64 y 39 comprobaciones temporales de escucha con flujos ficticios, más las 40 de guardado y 42 de Estadísticas. Sin simuladores/Canvas, suites XCTest ni Firebase real. Quedan pendientes permisos, metadata del SDK, animaciones y prueba de actualización iOS/Android con dos cuentas/dispositivos.

Pendiente del módulo iOS: pantalla de resultados, estrategias/veredicto, transición al cerrar y distintivos de los recuerdos. No se dan por implementados en este paso.


## 🍎 7. Estado iOS — pantalla de resultados y veredicto (8 de noviembre de 2026)

Implementado en `feature/voting` sobre `5af86f8`; referencia contrastada con Android `develop`/`feature/voting` `057fad1`, `VerdictStrategy.kt`, `CalculateVerdictUseCase.kt`, `ResultScreen.kt` y su navegación. Los apartados 5 y 6 describen etapas anteriores. Los apartados 3 y 4 contienen el diseño general: la implementación real Android usa **una sola `StandardVerdictStrategy`** para mayoría, empate y cero votos, no tres clases separadas; iOS sigue esa estructura. En esa etapa `PollState` todavía no estaba portado; se incorpora en el apartado 9.

```text
FirestoreVoteRepository.observeVotes (flujo existente)
    └── ActivePollViewModel: votos confirmados + hasLoadedVotes
        └── verdict: nil antes del primer snapshot confirmado
            └── CalculateVerdictUseCase.execute(caprice, votes)
                ├── Filtrar por caprice.id > VoteSummary
                └── VerdictStrategy > StandardVerdictStrategy
                    ├── total == 0: noVotes
                    ├── cantidades iguales (> 0): tie
                    └── mayor cantidad: winner(option: 1/2)
                        └── VerdictResult(outcome, summary)
                            └── ResultView: mensajes + opciones + vuelta
```

### Capas y datos

- **Dominio:** `VerdictResult` contiene un `VerdictOutcome` y `VoteSummary`; `winningOption` es opcional. `VerdictStrategy` es un protocolo sustituible; `StandardVerdictStrategy` comprueba cero antes de igualdad. Son tipos puros, sin Firebase ni textos de interfaz.
- **Aplicación:** `CalculateVerdictUseCase` recibe capricho/votos y delega el cálculo. Ignora votos de otro capricho; `VoteSummary` cuenta solo opciones 1/2 y evita división por cero. Porcentajes decimales en barras y enteros truncados en las etiquetas, igual que Android.
- **Presentación:** `ActivePollViewModel.verdict` reutiliza los votos existentes. No se calcula una falsa ausencia de respuestas antes de cargar. Un fallo inicial muestra error/reintento; si ya había datos, se conserva el último resultado con un aviso. Al perder acceso se oculta y limpia el recuento mediante el flujo existente.
- `ResultView` no crea otro ViewModel, repositorio o listener. `ActivePollView` conserva la observación y el control de cancelación: como máximo una escucha activa, con espera antes de reemplazarla. Cambiar la composición de SwiftUI puede reiniciar la tarea; no se asume que la suscripción permanezca idéntica durante toda la transición.

### Cierre y navegación

`ActivePollView` sigue siendo la entrada común desde creación, feed, recuerdos y notificaciones. Inicializa la fase de resultado si `Date` ya supera `timestamp + 300_000`. Si se abre activo, una tarea espera el plazo restante y unos 1,2 segundos de cierre antes de sustituir el formulario por el resultado en la misma ruta. No añade otra pantalla a la pila ni reinicia cinco minutos. Se cancela en segundo plano; al regresar comprueba la fecha original y muestra directamente resultados si venció. Son fechas del cliente, sin una nueva garantía de reloj de servidor.

La vista mantiene la escucha después de cerrar para recibir votos confirmados y corregir un recuento atrasado; no congela una copia ni persiste un resultado. Las comprobaciones existentes siguen impidiendo votar desde el cliente al vencer. Abrir ya cerrado omite la lectura puntual inicial del voto propio; la observación sigue activa para cargar el resumen.

`ResultView` reproduce Android: cabecera «El veredicto», inicial del autor, fondo `#0F0F0F`, acento `#D4FF00`, etiqueta «VOTACIÓN CERRADA», foto opcional de 200 puntos, pregunta y dos `PollOptionCard`. La ganadora tiene trofeo, borde lima y porcentajes/cantidades. Empate positivo muestra «¡Empate técnico (50/50)!»; cero votos muestra «Sin respuestas». Título/avatar abren `FriendProfileView` solo para el autor amigo con acceso actual.

Flecha y «Volver con mis amigos» usan el cierre de la ruta. Desde Crear, `CreateCapriceView` limpia su `createdCaprice` y un callback selecciona Inicio en `LoggedInView`; desde feed/recuerdos se vuelve al origen y desde un aviso se cierra su presentación. `ActivePollView` oculta su barra nativa en resultados y el destino de recuerdos deja de forzarla visible, para evitar dos cabeceras.

### Verificación y límites

Compilación correcta para iOS Simulator arm64 con SDK 27.2, sin abrir simulador/Canvas. **17 comprobaciones temporales del cálculo** verifican mayorías, empates, cero votos, cantidades/porcentajes, opciones inválidas, filtrado por capricho, estrategia sustituible y determinismo. **46 comprobaciones de integración** con flujos ficticios incluyen las 39 de escucha anteriores y siete de veredicto: ausencia antes de cargar, vacío confirmado, empate, ganador, error con datos, pérdida de acceso y error inicial sin resultado inventado. Son ejecutables fuera del repo; no suites XCTest ni consultas a Firebase real.

La validación manual de estos flujos fue confirmada por Daniel el 8 de noviembre de 2026. Los distintivos de recuerdos se incorporan en el apartado 8 y `PollState`, en el 9; el visor de fotos se incorpora en el apartado 10 para poll/resultados; su acceso desde el feed se incorpora en el apartado 5 del módulo de caprichos. Este paso no añade campos, colecciones, reglas o dependencias.


## 🍎 8. Estado iOS — resultado en las tarjetas de Recuerdos (8 de noviembre de 2026)

`GetProfileStatisticsUseCase` reutiliza sus lecturas de votos cerrados y aplica `CalculateVerdictUseCase` por capricho. `ProfileDecisionStatistics` conserva los veredictos por ID en memoria; el mismo mapa calcula «Hice caso» y alimenta `ProfileMemoryCard`, tanto en perfiles propios como visitantes. No crea un caso de lectura o listener por tarjeta.

Como Android `057fad1`, una duda activa tiene reloj; una cerrada muestra check verde para mayoría de la primera opción o cruz roja para la segunda. Empate y cero votos no muestran ganador. Una carga fallida o todavía pendiente tampoco produce una marca falsa. La ruta ya existente permite abrir el veredicto completo pulsando el recuerdo.

El reloj y las tareas comunes están en `ProfileView`, fuera de Recuerdos/Estadísticas: cambiar de sección no cancela ni repite la carga. El ViewModel reutiliza el resultado o petición en marcha para los mismos ID cerrados; al cambiar el conjunto o refrescar se vuelve a consultar. Recuerdos tiene progreso y error/reintento. Son lecturas puntuales, sin garantía de actualización continua de cada badge; refrescar/reintentar recupera confirmaciones posteriores.

Compilación con SDK 27.2 y 69 comprobaciones locales verificadas (42 de regresión y 27 de resultados por ID, carga compartida, cierre, visitante, errores y sesión). Sin simulador/Canvas, suites XCTest ni Firebase real. Daniel confirmó la validación manual de los indicadores y la navegación el 8 de noviembre de 2026. `PollState` se incorpora en el apartado 9; no se añaden campos, reglas o paquetes.


## 🍎 9. Estado iOS — `PollState` (9 de noviembre de 2026)

Implementado en `feature/voting` sobre `cde8ac8`, contrastado con `PollState.kt` y `ActivePollViewModel.resolveCurrentPollState` de Android `057fad1`.

```text
Votos + voto propio + UID + fecha original
    └── ActivePollViewModel.pollState(at: Date)
        ├── Sin sesión: nil
        ├── Plazo vencido: expired(verdict: VerdictResult?)
        ├── Autor: author(remainingMillis, summary: VoteSummary?)
        ├── Falta comprobar voto propio: nil
        ├── Voto confirmado: voted(selectedOption, remainingMillis, summary: VoteSummary?)
        └── Sin voto: active(remainingMillis)
            ├── canVote / canShowPercentages
            ├── ActivePollView: mensaje, selección, porcentajes y tiempo
            └── ResultView: veredicto del caso expired
```

El enum puro `Domain/Voting/PollState.swift` es `Equatable` y `Sendable`. Reproduce las cuatro fases Android con valores asociados Swift; expone `remainingMillis`, `selectedOption`, `summary`, `verdict`, `allowsVoting` y `allowsPercentages`. La decisión de cerrar tiene prioridad sobre el rol de autor o un voto previo. La fecha se calcula siempre desde `timestamp + 300_000`, sin reiniciar el plazo.

iOS conserva su distinción entre carga y cero votos: `summary` y `verdict` son opcionales hasta tener datos confirmados de la sesión actual. Una lectura fallida inicial no se convierte en `noVotes`; un error tras recibir datos conserva el último recuento. Sin comprobar el voto propio no se habilita activa/votada. El estado no sustituye los indicadores de carga, errores o la comprobación de amistad/bloqueo.

`ActivePollViewModel` deriva la fase cuando recibe la fecha del reloj existente, sin otro estado almacenado que pueda quedar desincronizado y sin nuevo ticker. `canVote` combina la fase activa con los bloqueos de carga/guardado; la vista mantiene el acceso por amistad. El contador total antes de votar sigue leyendo los votos confirmados, igual que Android. `ActivePollView` utiliza el estado para los mensajes, la opción elegida, barras y tiempo. `ResultView` obtiene el resultado desde `expired`; la demora visual de 1,2 segundos y `showsResult` coordinan la navegación existente, sin añadir otra fase de dominio.

No cambia el repositorio, el contrato persistido, los listeners, las dependencias o el proyecto Xcode. El archivo nuevo pertenece al target por la carpeta sincronizada. Compilación correcta con SDK 27.2 para iOS Simulator arm64 y **76 comprobaciones temporales** con flujos ficticios: 46 de regresión y 30 de estados/observación/cierre, selección, datos pendientes, errores, sesión y listener único. Sin simulador/Canvas, suites XCTest ni Firebase real. Las suites permanentes se incorporan el 10 de noviembre en el apartado 11; el visor de poll/resultados se incorpora en el apartado 10.

Corrección de observación en esta misma integración: `loadedUserID` es estado observable del ViewModel. `pollState(at:)` lo consulta antes de `hasLoadedVotes`; con `@ObservationIgnored`, la evaluación inicial del resultado cerrado no registraba una dependencia que cambiara con el primer snapshot. La reproducción mostró un ganador calculado pero 0 invalidaciones de vista. Tras retirar esa exclusión, recibe 1 invalidación y puede presentar el resultado. El caso está incluido entre las 76 comprobaciones mediante `withObservationTracking`, sin Firebase real.


## 🍎 10. Estado iOS — ampliar fotos en votación y resultados (9 de noviembre de 2026)

Ambas pantallas abren `FullScreenImageViewer` al pulsar su foto. La presentación se mantiene una sola vez en `ActivePollView`; `ResultView` comunica la acción con `onOpenPhoto`. El contenedor raíz estable conserva ese punto de presentación al cambiar de fase. El plazo sigue calculándose desde la fecha original y no se alteran votos, listeners ni `PollState`.

El visor reutiliza `CapriceImageView` para Base64/HTTPS y un adaptador `UIScrollView` para pellizco, arrastre y doble toque. Tiene la escala 1…4,5× de Android, doble toque 2,5×/restablecer, foto ajustada completa, fondo negro y cierre circular. Detalles y ciclo de vida en [caprichos, visor iOS](caprices.md).

Compilación con SDK 27.2 para iOS Simulator arm64; revisión de accesos, reutilización de imagen y desmontaje. Sin simulador/Canvas, gestos en dispositivo, suites XCTest o Firebase real. Esta etapa describe poll/resultados; el acceso desde el feed se incorpora el 10 de noviembre en el apartado 5 del módulo de caprichos.

Actualización del 10 de noviembre de 2026: `CapriceFeedView` ya abre este mismo visor con una ruta de foto independiente del perfil y del poll. Compilación con SDK 27.2 verificada; el flujo de votación no cambia. Detalles en [caprichos, apartado 5](caprices.md).


---

## 🍎 11. Tests permanentes de voting en XCTest (10 de noviembre de 2026)

En iOS `feature/voting`, sobre `883a765`, se añaden tres archivos a la carpeta sincronizada `CaprichometroTests`, sin modificar código de producción, dependencias ni configuración del proyecto:

- `VotingUseCasesTests.swift`: **18 tests** de casos de uso y cálculo.
- `ActivePollViewModelTests.swift`: **15 tests** de presentación y observación.
- `VotingTestDoubles.swift`: `TestVoteRepository`, `TestVotingSession` y `VotingFixture`. Son adaptadores en memoria con reloj fijo, fallos y snapshots controlados; no usan Firebase.

La referencia es `VotingUseCasesTest.kt` de Android `develop` `2b5dc13`, con siete escenarios: voto válido, rechazo del autor, rechazo de expirados, observación, mayoría de primera opción, empate y cero votos. iOS cubre los siete; comprueba `.winner`, `.tie` y `.noVotes` como resultados de dominio, sin trasladar textos de interfaz al cálculo.

La cobertura adicional verifica segunda opción, UID/IDs/opciones inválidos, cierre exacto a 300 000 ms y aceptación a 299 999 ms, propagación de rechazos del repositorio, eventos sucesivos, errores de stream y filtrado de votos ajenos/incorrectos. El ViewModel verifica las cuatro fases, restauración, bloqueo de doble pulsación, reintento, porcentajes, conservación del último resultado ante fallo, cancelación y descarte al cambiar de cuenta. Los errores de amistad/bloqueo son simulados: estos tests no validan la consulta ni las reglas reales del adaptador Firestore.

La regresión `testFirstSnapshotInvalidatesAnAlreadyClosedPollWithoutLoadingPersonalVote` reproduce la primera lectura de `ResultView` con `withObservationTracking`. Sin llamar a `loadVote`, la llegada del primer snapshot debe invalidar la vista y entregar el ganador. Protege específicamente que `loadedUserID` permanezca observable.

Para ejecutar en Xcode: esquema `Caprichometro`, un destino de pruebas y **Product > Test (`⌘U`)**, o una suite desde el navegador de tests (`⌘6`).

**Verificación realizada:** `build-for-testing` compiló el target real iOS `CaprichometroTests` con SDK 27.2 para arm64 y destino genérico iOS Simulator, sin firma ni arranque de simulador. Un runner SwiftPM temporal para macOS ejecutó los mismos archivos de tests y código puro sin modificaciones: **50 XCTest superados, 0 fallos**, incluidos los 33 nuevos; también pasó el ejemplo inicial de Swift Testing. El runner queda fuera del repositorio, los tests quedan dentro. No se ejecutó el bundle iOS en simulador ni se consultó Firebase. Las comprobaciones temporales de los apartados anteriores quedan como historial.

## 🍎 12. Decisión final del autor y avisos locales a amigos (13 de noviembre de 2026)

La decisión usa los campos opcionales `finalDecision` (1/2) y `finalDecisionAt` (epoch ms) de `caprices/{capriceID}`, descritos en el [contrato Firebase](../firebase-data-contract.md). No crea colecciones ni cambia las reglas.

Flujo de escritura: `ResultView` → `ActivePollViewModel.confirmFinalDecision(option)` → `ConfirmFinalDecisionUseCase` → `FinalDecisionRepository` → `FirestoreCapriceRepository.updateData`, que actualiza solo `finalDecision` y `finalDecisionAt`.

Flujo de aviso: `FirestoreCapriceObservationRepository.observeFinalDecisions(friendUID)` detecta cambios `MODIFIED` con `finalDecisionAt` nuevo → `NotifyFriendCapriceUseCase` → `UNUserNotificationCenter`. `UserDefaultsCapriceNotificationHistoryRepository` evita duplicados por destinatario y capricho.

- El autor puede elegir A o B una vez cerrada la encuesta y con al menos un voto. La escritura parcial conserva los demás campos de capricho.
- En iOS, `confirmFinalDecision` evita escrituras concurrentes mientras está guardando; ante un fallo conserva el selector y permite volver a intentar. Al recibir la confirmación actualiza el resultado local; la observación de caprichos y el historial de avisos propagan la decisión a amigos. Cambiar una decisión ya guardada actualiza ambos campos de decisión y genera el aviso de cambio.
- Los recuerdos cerrados muestran «Pendiente» si falta la decisión. Si hay ganador, un check indica que el autor lo siguió y una cruz que eligió la otra opción; empate y cero votos muestran que ya decidió sin comparar con ganador.
- La notificación solo llega a amigos incluidos en `visibleToUserIds`. El listener entrega avisos mientras la app está activa; al volver, se recupera la decisión pendiente más reciente de cada amigo. iOS no usa FCM/Cloud Functions ni manda push con la app cerrada.
- El listener usa una consulta por UID y filtra `MODIFIED` en el cliente para no exigir índice compuesto; su snapshot inicial lee los caprichos del amigo. Es una optimización pendiente si crece el volumen. La recuperación usa la lectura existente de caprichos del amigo.
- Compilación verificada para dispositivo iOS con SDK 27.2. No se ejecutaron tests, simulador ni consultas a Firebase real.

---

## 🟢 13. Estado Android — Transacciones, General, Ubicación y Rectificación (15 de noviembre de 2026)

La implementación actual en Android (`develop` / `feature/caprices`) cierra la paridad completa y amplía el módulo con:

1. **Voto transaccional idempotente (`FirestoreVoteRepository.castVote`):**
   - Sustituye el `set` inicial por `db.runTransaction`: revalida existencia del capricho, `authorId != voterId`, visibilidad (`nearbyCell != null || visibleToUserIds`), ventana activa (`now < timestamp + 300_000L`), ausencia de voto previo en `votes/{voterId}`, amistad aceptada (cuando `nearbyCell == null`) y ausencia de bloqueos bidireccionales en `userBlocks`.
2. **Voto público en «General» (`nearbyCell`):**
   - `CastVoteUseCase` y `FirestoreVoteRepository` permiten votar a usuarios autenticados no amigos únicamente cuando `!caprice.nearbyCell.isNullOrBlank()`, manteniendo intacto el bloqueo bidireccional y la regla de no votar dudas propias o expiradas.
3. **Píldora de ubicación compartida (`CapriceLocationPill`) y navegación de perfiles:**
   - Tanto `ActivePollScreen` como `ResultScreen` muestran la insignia `GENERAL` (si tiene `nearbyCell`) y `CapriceLocationPill` (`📍 En tu zona · <zona>` / `📍 Aprox. X km · <zona>`), alimentada por `ActivePollViewModel` mediante `caprice.effectiveDistanceCell(authorLocationCell)` y `GetApproximatePlaceNameUseCase` (`AndroidApproximatePlaceNameRepository` con `Geocoder`).
   - Pulsar cabecera o `@autor` en `ActivePollScreen` o `ResultScreen` usa `resolveAuthorTapAction`: abre perfil propio/amigo si aplica (`canOpenAuthorProfile == true`), o despliega `GeneralAuthorProfileSheet` para buscar/enviar solicitud en «Tu gente» cuando el autor procede del feed público.
4. **Confirmación, rectificación y sello en empate (`UpdateFinalDecisionUseCase` + `ResultScreen`):**
   - Cuando la encuesta cierra con al menos 1 voto, `FinalDecisionCard` permite al autor confirmar A/B (`finalDecision`, `finalDecisionAt`) y **rectificar su opinión final** («Rectificar opinión final»), emitiendo una nueva actualización observada por el listener unificado de amigos (`ObserveFriendCapricesUseCase.observeAllUpdates`).
   - En `ProfileMemoriesTab`, los recuerdos cerrados muestran etiqueta `Pendiente` si falta decisión, ✅/❌ según coincidencia con el ganador por mayoría y un sello circular verde (`Icons.Filled.Verified`) cuando el autor guarda su decisión tras un empate con votos.
5. **Verificación automatizada en Android:**
   - Cubierto por suites JUnit 5 permanents (`VotingUseCasesTest.kt`, `ActivePollViewModelTest.kt`, `UpdateFinalDecisionUseCaseTest.kt`, `FinalDecisionNotificationsTest.kt`) y smoke tests Compose UI (`CapriceUiSmokeTest.kt` para `ActivePollScreen` y `ResultScreen`), verificados en CI (`.github/workflows/android-ci.yml`).


## 🍎 14. Lista de votantes por opción en iOS (17 de noviembre de 2026)

`PollVotersButton` se muestra en `ActivePollView` cuando están disponibles los porcentajes y en `ResultView` cuando hay votos. Usa `ActivePollViewModel.votes`, muestra hasta cuatro avatares de los votos más recientes y el total. Al pulsarlo abre una hoja con todos los votos agrupados en «Votaron A» y «Votaron B», el nombre de usuario y la opción elegida.

`PollVotersViewModel` reutiliza perfiles ya cargados en amistades y resuelve los que faltan mediante `GetUserProfileUseCase`. No vuelve a consultar los votos ni agrega campos, colecciones, índices o reglas. Un perfil ausente no impide mostrar el voto. Android implementa la misma experiencia en `PollVotersButton`, `PollVotersSheet` y `ActivePollViewModel.resolveVoterProfilesIfNeeded` (en `ActivePollScreen` y `ResultScreen`), logrando paridad completa entre ambas plataformas.

### Rectificación del voto antes del cierre (Android, 19 de noviembre de 2026)

Mientras no hayan transcurrido los 5 minutos (`!isPollExpired`), `ActivePollScreen` ofrece al votante (`PollState.Voted`) el botón **«Rectificar mi voto»** con el mismo patrón visual que `FinalDecisionCard` en `ResultScreen`: al pulsarlo muestra la tarjeta de aviso (*«RECTIFICANDO TU VOTO»* + cancelar) y habilita de nuevo las tarjetas A/B para emitir `ActivePollViewModel.castVote(option, allowChange = true)` → `CastVoteUseCase(..., allowChange = true)` → `VoteRepository.updateVote(vote)` (`FirestoreVoteRepository`). La copia versionada de [las reglas de Firestore](../../firebase/firestore.rules) ya permite `create` y `update` del documento propio, con opción válida, sin voto del autor y dentro del plazo medido por `request.time`.

### Rectificación del voto antes del cierre en iOS

`ActivePollView` ofrece «Rectificar mi voto» solo si el usuario tiene un voto confirmado y el estado sigue siendo `voted`, antes del cierre de cinco minutos. Al activarlo muestra «RECTIFICANDO TU VOTO» con «Cancelar» y habilita las opciones existentes. Al cancelar se cierra el modo de edición; no se crea otro documento ni se revierte una escritura que ya hubiera llegado a Firestore.

`ActivePollViewModel` solo habilita el cambio durante ese estado. Envía `allowChange: true` a `CastVoteUseCase`, que llama a `VoteRepository.updateVote`; un envío inicial o su reintento conserva el comportamiento idempotente previo. `FirestoreVoteRepository` vuelve a validar en transacción la sesión, el capricho y autor, la audiencia, el plazo, la amistad cuando aplique y los bloqueos en ambos sentidos. Exige que ya exista `votes/{voterId}` y escribe la opción nueva en ese mismo documento. Si falla, conserva la opción y el tipo de operación para reintentar al volver la conexión o al primer plano, siempre que siga abierto; la escucha confirma el resultado y actualiza los porcentajes.

No se cambian campos ni reglas en el cliente. La transacción del cliente no sustituye las reglas del servidor: [la copia versionada](../../firebase/firestore.rules) permite actualizar el voto propio y aplica el plazo de cinco minutos con `request.time`. El [contrato de Firebase](../firebase-data-contract.md) registra el despliegue de reglas en `caprichometro-7b290` el 8 de diciembre de 2026. Las reglas de votos no comprueban por sí solas la audiencia, la amistad aceptada ni los bloqueos; esos controles siguen dependiendo parcialmente de los clientes. La lectura de `caprices` también continúa siendo amplia para usuarios autenticados, como advierte el contrato.

## 🍎 15. Reintento de voto y cierre durante operaciones en iOS (30 de noviembre de 2026)

Si `ActivePollViewModel.castVote` falla por red, conserva la opción elegida en `pendingVoteOption` y ofrece «Reintentar voto». Al recuperar conexión o volver a primer plano reenvía la misma operación mientras el poll siga abierto. La escritura inicial y `updateVote` de una rectificación son idempotentes: la transacción devuelve el voto ya confirmado si el servidor lo guardó pero se perdió la respuesta; la escucha también limpia la operación cuando confirma la opción.

`expirePendingVoteIfNeeded(at:)` se ejecuta al llegar el plazo y al intentar reanudar un reintento. Si ya pasaron los 300.000 ms, limpia la opción pendiente y sale del modo de rectificación, sin volver a enviarla. Muestra un mensaje contextual para el voto inicial o el cambio rectificado. Si una petición en vuelo termina con `CastVoteError.pollClosed` o falla una vez vencido el plazo, aplica la misma limpieza aunque la pantalla aún no haya cambiado a «El veredicto». Si el snapshot o respuesta confirma el voto, se limpia cualquier aviso de fallo. Este estado es solo de memoria; no se crea una cola persistente ni cambian campos, colecciones o reglas de Firestore.

En «El veredicto», el autor confirma A/B tras el cierre y con votos. `ConfirmFinalDecisionUseCase` valida autor, opción, cierre y cantidad de votos; `ActivePollViewModel` impide envíos simultáneos con `isSavingFinalDecision`. Si la escritura falla, el error queda visible y los botones vuelven a habilitarse para reintentar; una escritura confirmada se refleja en el detalle y activa la notificación local a amigos mediante los listeners existentes. La UI permite cambiar una decisión ya guardada.
