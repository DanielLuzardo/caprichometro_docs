# Votaciones y veredicto

## 1. Estados de la votación

```mermaid
stateDiagram-v2
    [*] --> Abierta: Puede votar
    [*] --> Autor: Publicación propia
    [*] --> Votada: Ya existe un voto
    [*] --> Cerrada: Plazo vencido
    Abierta --> Votada: Voto confirmado
    Votada --> Votada: Rectificación confirmada
    Abierta --> Cerrada: Fin del plazo
    Votada --> Cerrada: Fin del plazo
    Autor --> Cerrada: Fin del plazo
    Cerrada --> Veredicto
```

`PollState` determina los controles disponibles. El autor consulta el progreso y los demás usuarios pueden votar si tienen acceso. El cierre se calcula sumando 300 000 milisegundos a `caprices.timestamp`. Abrir de nuevo la pantalla no reinicia el contador.

## 2. Guardado y rectificación

1. `CastVoteUseCase` comprueba la identidad, la autoría, la visibilidad, el plazo y la opción elegida.
2. `FirestoreVoteRepository` realiza una transacción. Comprueba el capricho, la audiencia, los bloqueos y la amistad cuando corresponde. Cada usuario tiene una única ruta, `caprices/{capriceId}/votes/{voterId}`.
3. La escucha de votos actualiza los recuentos y porcentajes en `ActivePollViewModel`. El detalle agrupa a los votantes por opción y reutiliza los perfiles disponibles.
4. Mientras la votación esté abierta, «Rectificar mi voto» permite cambiar la elección. La operación actualiza el mismo documento. Cancelar la edición conserva el voto confirmado.

Las [reglas versionadas](../../firebase/firestore.rules) comprueban el UID, la opción, que el votante no sea el autor y el plazo según la hora del servidor. La comprobación de amistad, audiencia y bloqueos depende del cliente. El [contrato de Firebase](../firebase-data-contract.md) describe los datos y las limitaciones de privacidad.

## 3. Reintentos y cierre

Si falla la red, la app conserva la opción pendiente y distingue un voto inicial de una rectificación. Al recuperar la conexión o volver a primer plano, solo reintenta si queda tiempo. Si la escritura llegó al servidor pero se perdió la respuesta, la confirmación del voto evita duplicarlo.

En iOS, `expirePendingVoteIfNeeded(at:)` descarta la opción pendiente al vencer el plazo y sale del modo de rectificación. La confirmación por respuesta o por escucha limpia el aviso de error. Este estado se conserva en memoria.

## 4. Resultado y decisión del autor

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

`StandardVerdictStrategy` devuelve la opción con más votos. Si ambas reciben la misma cantidad, hay empate. Si el total es cero, el resultado queda sin respuestas. En estos dos últimos casos no hay opción ganadora.

Tras el cierre y con al menos un voto, el autor puede confirmar o cambiar su elección. Android usa `UpdateFinalDecisionUseCase` e iOS usa `ConfirmFinalDecisionUseCase`. La actualización modifica `finalDecision` y `finalDecisionAt` sin alterar el recuento. En iOS se bloquean los envíos simultáneos y se permite reintentar si falla el guardado.

En [Recuerdos](users-and-profile.md) se distingue una decisión pendiente de una decisión confirmada. Cuando hay mayoría, se indica si el autor siguió el resultado.

## 5. Avisos a amigos

La escucha de cada amigo detecta cambios de decisión. Si `visibleToUserIds` falta o está vacío, el aviso puede llegar a cualquier amigo aceptado. Si hay una selección explícita, se limita a los amigos incluidos. Se respetan los bloqueos y el historial de avisos de cada cuenta evita duplicados. Véase el [flujo de avisos locales](notifications.md).
