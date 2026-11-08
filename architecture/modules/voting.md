# 🗳️ Arquitectura del Módulo de Votaciones (`voting`) — Caprichómetro

Documento técnico y de referencia compartida para Android e iOS sobre el módulo de **Votaciones en Tiempo Real (`feature/voting`)**.

---

## 🎯 1. Responsabilidad del Módulo

El módulo de votaciones es el núcleo interactivo de Caprichómetro. Permite que:
1. Los amigos aceptados emitan un voto irrevocable por la opción 1 (`answer1`) o la opción 2 (`answer2`) de una duda activa (< 5 minutos).
2. Se garantice la **idempotencia total** (un usuario solo puede votar una vez por capricho; no existe el voto duplicado).
3. Tanto el autor del capricho como los amigos que ya hayan votado observen los **porcentajes y recuentos en vivo** mediante un canal en tiempo real (`Flow` / `Combine` / `SnapshotListener`).
4. Al expirar la cuenta atrás de 5 minutos, se cierre la recepción de votos y se calcule el veredicto definitivo según la estrategia aplicable, mostrando claramente el ganador y el desglose de votos.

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

Para resolver el resultado de la votación al expirar los 5 minutos sin código espagueti:

```mermaid
classDiagram
    class VerdictStrategy {
        <<interface>>
        +calculate(option1Votes: Int, option2Votes: Int, question: String, answer1: String, answer2: String) VerdictResult
    }
    class MajorityVerdictStrategy {
        +calculate() VerdictResult
    }
    class TieVerdictStrategy {
        +calculate() VerdictResult
    }
    class NoQuorumVerdictStrategy {
        +calculate() VerdictResult
    }

    VerdictStrategy <|.. MajorityVerdictStrategy
    VerdictStrategy <|.. TieVerdictStrategy
    VerdictStrategy <|.. NoQuorumVerdictStrategy
```

1. **`MajorityVerdictStrategy`:** Cuando una opción obtiene más del 50% de los votos. Veredicto: *"¡Tus amigos han hablado! Elige la opción ganadora"*.
2. **`TieVerdictStrategy`:** Cuando ambas opciones obtienen el mismo número de votos (> 0). Veredicto: *"¡Empate técnico! Sigue tu intuición"*.
3. **`NoQuorumVerdictStrategy`:** Cuando nadie votó en los 5 minutos (0 votos en total). Veredicto: *"Tus amigos te han dejado con la duda"*.

---

## 🧱 4. Estructura de Clases y Capas (Arquitectura Hexagonal)

### 🌿 Capa de Dominio (`Domain`)
- **`Vote` (Data Class / Struct):** Modelo puro e inmutable con `capriceId`, `voterId`, `option` (1 o 2) y `timestamp`.
- **`PollState` (Sealed Interface / Enum con estado):** Define los 4 estados del Patrón Estado (`Active`, `Voted`, `Author`, `Expired`).
- **`VerdictResult` (Data Class):** Representa el resultado calculado (ganador, porcentajes, total de votos, mensaje).
- **`VerdictStrategy` (Interface):** Interfaz del Patrón Estrategia con las 3 implementaciones (`Majority`, `Tie`, `NoQuorum`).
- **`VoteRepository` (Puerto de Dominio):**
  - `castVote(vote: Vote): Result<Unit>`
  - `observeVotes(capriceId: String): Flow<List<Vote>>` / `AnyPublisher`
  - `getUserVote(capriceId: String, voterId: String): Result<Vote?>`

### ⚙️ Capa de Aplicación (`Application` / Casos de Uso)
- **`CastVoteUseCase`:** Valida que el capricho no haya expirado (< 5 min), que el usuario no vote su propio capricho y persiste el voto en Firestore.
- **`ObserveVotesUseCase`:** Expone un flujo en tiempo real de los votos de un capricho específico.
- **`CalculateVerdictUseCase`:** Recibe la lista de votos y aplica la estrategia adecuada para emitir el veredicto.

### 🔌 Capa de Infraestructura (`Infrastructure`)
- **`FirestoreVoteRepository` (Adaptador de Persistencia):** Implementa `VoteRepository` interactuando con la subcolección `caprices/{capriceId}/votes`. Mantiene el listener vivo ante desconexiones transitorias.
- **`ActivePollViewModel`:** Gestiona el estado de la pantalla activa escuchando votos en vivo y actualizando el `PollState`. Soporta reseteo de sesión y reconexión atómica.
- **`ActivePollScreen` / `ActivePollView`:** Vistas declarativas que reaccionan a los cambios de estado. Muestra porcentajes congelados y badge de ganador cuando la encuesta expira.
- **`ResultScreen` / `ResultView`:** Pantalla de veredicto definitivo con desglose numérico, barras animadas y trofeo al ganador.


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

Implementado sobre el paso anterior, contrastado con `ActivePollScreen`/`ActivePollViewModel` de Android `057fad1`.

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
