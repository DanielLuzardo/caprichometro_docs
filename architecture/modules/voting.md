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
