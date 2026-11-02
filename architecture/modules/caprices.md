# Creación y Ciclo de Caprichos — Caprichómetro

Este documento describe la validación desacoplada, la construcción inmutable y la persistencia de las dudas de votación en Caprichómetro.

---

## 1. Esquema del Flujo

```text
[ CapriceScreen (Formulario) ]
       │
       ▼ (Chain of Responsibility)
[ Chain: NotBlankValidator ──> MinLengthValidator ──> DifferentOptionsValidator ]
       │
       ▼ (Validación superada)
[ Caprice.Builder ] ──── Construye modelo inmutable validando campos obligatorios
       │
       ▼
[ SaveCapriceUseCase ] ──> [ FirestoreCapriceRepository ]
                                       │
                                       ▼ (db.collection("caprices").add)
                       [ Persistencia en Firestore ]
                       (userId, type, question, answer1, answer2, timestamp)
                                       │
                                       ▼
                       [ Navegación inmediata a ActivePollScreen ]
```

---

## 2. Patrones de Diseño Aplicados

1. **Chain of Responsibility (`Validator<T>`):** Cada validador comprueba una regla concreta (`NotBlankValidator` verifica presencia $\to$ `MinLengthValidator` longitud mínima $\to$ `DifferentOptionsValidator` que ambas opciones difieran) y delega al siguiente elemento de la cadena.
2. **Builder (`Caprice.Builder`):** Construye la entidad inmutable `Caprice` garantizando que todos los invariantes (pregunta no vacía, dos opciones obligatorias) se satisfacen antes de instanciarla.

---

## 3. Implementación actual en iOS — 2 de noviembre de 2026

Los apartados 1 y 2 recogen la implementación Android. iOS mantiene las mismas capas y el formato compartido de datos, con los siguientes componentes propios.

### Modelo y validaciones

- `Caprice` es un `struct` inmutable, `Identifiable` y `Hashable`, con ID del documento, propietario, tipo, pregunta, dos respuestas y fecha en milisegundos.
- `expirationTimestamp` calcula `timestamp + 300_000`; no es un campo guardado. Los campos persistidos están en el [contrato de Firebase](../firebase-data-contract.md).
- `CreateCapriceViewModel` recorta espacios exteriores, exige una pregunta de seis caracteres como mínimo y dos opciones no vacías. Impide opciones iguales ignorando mayúsculas y espacios exteriores, muestra el aviso y desactiva el botón.
- Estas validaciones están en el ViewModel. iOS todavía no incorpora la cadena de validadores ni el Builder del apartado Android.

### Guardado y pantalla activa

1. `CreateCapriceView` recoge los datos y el ViewModel obtiene el UID de la sesión.
2. `SaveCapriceUseCase` genera el `timestamp` y pide guardar a `CapriceRepository`.
3. `FirestoreCapriceRepository` guarda los seis campos actuales y devuelve el ID automático del documento.
4. El caso de uso devuelve un `Caprice` completo con ese ID y el mismo `timestamp`.
5. El ViewModel asigna `createdCaprice`, limpia el formulario y la vista abre `ActivePollView` mediante `navigationDestination(item:)`.
6. La pantalla muestra pregunta, dos opciones y una cuenta atrás actualizada cada segundo desde la fecha de cierre. No reinicia el plazo al crear la vista. En cero muestra «Votación cerrada» y `00:00`.
7. Después del guardado, el ViewModel coordina los [avisos locales](notifications.md) con un manejo de errores separado.

### Lectura y feed de amigos

- `CapriceRepository.getCaprices(userID:limit:)` y `GetCapricesUseCase` consultan por `userId`, con `timestamp` descendente y un límite.
- `GetFriendsCapricesUseCase` reutiliza el cargador de amistades para obtener amigos aceptados y no bloqueados. Consulta hasta 20 caprichos por amigo, combina las listas y conserva los 20 más recientes en total.
- `CapriceFeedItem` une cada capricho con el perfil del autor. `CapriceFeedViewModel` gestiona carga, error, cancelación y resultados correspondientes a la sesión actual.
- `LoggedInView` contiene Inicio y Crear. Inicio muestra el `@username`, tipo, pregunta y opciones, con estado vacío, reintento y actualización manual. Los caprichos se cargan al entrar mediante `.task`; no hay escucha en tiempo real del feed.
- La antigüedad se recalcula cada 60 segundos: «Ahora», minutos, horas o días. Esta actualización visual no consulta Firestore y es independiente de la cuenta atrás de la pantalla activa.

### Límites actuales

- Las opciones son texto: todavía no se guardan votos ni se calculan resultados.
- El cierre mostrado se deriva del tiempo; no escribe un estado nuevo en Firestore.
- No hay fotos, pantalla de perfil ni historial propio. Tampoco se restaura automáticamente el capricho activo al iniciar de nuevo la app.
- El usuario confirmó el flujo de publicación a pantalla activa. La app compiló para iOS Simulator arm64 con SDK 27.2; las pruebas de estos avances no se han ejecutado.
