# ⚡ Estudio Técnico Conjunto de Rendimiento y Tiempos de Carga (Android e iOS) — Caprichómetro
> **Documento de Análisis de Arquitectura Compartida**  
> **Fecha:** 10 de noviembre de 2026  
> **Autores:** Equipos de Desarrollo de Android e iOS (Adrián y Daniel)  
> **Ámbito:** Evaluación técnica cruzada de los tiempos de respuesta, volumen de lecturas en Firestore y estrategias de optimización para ambos clientes.

---

## 🎯 1. Introducción y Contexto

A medida que el proyecto Caprichómetro avanza hacia sus fases finales (con autenticación, amistades, creación de caprichos con fotos WebP, perfil con recuerdos/estadísticas y votaciones en tiempo real completadas en ambas plataformas), surge una pregunta técnica clave:

> **¿Son necesarios ajustes adicionales para reducir los tiempos de carga en red móvil, o las optimizaciones ya introducidas en Android e iOS son suficientes?**

Este estudio analiza de forma conjunta y simétrica:
1. Las configuraciones y optimizaciones que **ya están implementadas y funcionando** en cada plataforma.
2. **Lo que tiene cada plataforma que no tiene la otra** (análisis cruzado de fortalezas técnicas).
3. Los **cuellos de botella estructurales compartidos**, derivados del modelo de datos de Firebase Firestore y el almacenamiento Base64.
4. Una **clasificación por etiquetas de necesidad** (`[🔴 Muy Necesario]`, `[🟡 Necesario]`, `[🟢 Poco Necesario]`, `[⚪ No Necesario]`).
5. Las alternativas más limpias y sencillas en caso de que ambos equipos decidan dar un paso más.

---

## 🔍 2. Radiografía del Estado Actual: ¿Qué tiene ya cada plataforma?

Ambos clientes han realizado un trabajo exhaustivo para garantizar que la interfaz de usuario nunca se bloquee y que la navegación sea fluida:

```mermaid
flowchart LR
    subgraph iOS["🍎 Estado Real en iOS (Swift / SwiftUI)"]
        direction TB
        I1["CapriceFeedViewModel.loadIfNeeded"]
        I2["CachedUserProfileRepository (TTL 60s)"]
        I3["withThrowingTaskGroup (max 4 en vuelo)"]
        I4["FirestoreCapriceRepository (orden local)"]
        I5["CapriceImageView con loadedSource estable"]
    end

    subgraph Android["🤖 Estado Real en Android (Kotlin / Compose)"]
        direction TB
        A1["CapriceViewModel con StateFlow reactivo"]
        A2["userProfileCache en FirestoreUserProfileRepository"]
        A3["Despacho explícito a Dispatchers.IO y flowOn"]
        A4["ImageModelHelper con LruCache(30)"]
        A5["verdictCache (ConcurrentHashMap con enum)"]
    end

    style iOS fill:#161D26,stroke:#3B82F6,stroke-width:2px
    style Android fill:#172218,stroke:#22C55E,stroke-width:2px
```

### 🍎 En iOS (Daniel)
* **Reutilización del Feed (`loadIfNeeded`):** `CapriceFeedViewModel` no vuelve a descargar el feed de la red al alternar pestañas si el usuario y la lista de amigos son los mismos. Mantiene la respuesta instantánea en navegación ordinaria.
* **Caché de perfiles con TTL (`CachedUserProfileRepository`):** Mantiene en memoria durante 60 segundos los perfiles de los autores de dudas, evitando consultas repetidas a `users/{uid}` pero invalidando a tiempo si el usuario cambia de nombre o avatar.
* **Límite estricto de concurrencia en TaskGroup:** `GetFriendsCapricesUseCase` procesa la descarga de dudas con `withThrowingTaskGroup` limitando a **un máximo de 4 peticiones en vuelo** simultáneas, protegiendo el pool de conexiones del sistema operativo frente a saturación de sockets.
* **Ordenación en memoria sin índice compuesto:** Consulta `userId` puntual en Firestore y delega la ordenación por `timestamp` y el límite de 20 elementos a Swift en memoria.

### 🤖 En Android (Adrián)
* **Caché en memoria de perfiles (`userProfileCache`):** `FirestoreUserProfileRepository` almacena en un `ConcurrentHashMap` los perfiles leídos, logrando lecturas a 0 ms para amigos ya visualizados durante la sesión.
* **Caché de imágenes Base64 (`ImageModelHelper`):** Dispone de un `LruCache` de 30 elementos en memoria que evita redecodificar las cadenas Base64 a `ByteArray` en cada recomposición de Jetpack Compose.
* **Despacho estricto fuera de UI:** Todas las operaciones de red de los repositorios están explícitamente confinadas a `Dispatchers.IO` mediante `withContext` y los flujos con `flowOn(Dispatchers.IO)`.
* **Caché de veredictos con tipado seguro (`verdictCache`):** `ProfileViewModel` almacena los veredictos cerrados en memoria usando un enum `CachedVerdict` para evitar `NullPointerException` ante recuerdos con empate o sin votos.
* **Borrado masivo seguro (`.chunked(450)`):** Limpieza en cascada fraccionada en lotes de 450 elementos para no rebasar el límite de 500 operaciones por WriteBatch de Firestore.

---

## 🔄 3. Matriz de Intercambio Técnico: Lo que tiene uno que no tiene el otro

Al contrastar ambos repositorios, se observa que cada plataforma ha desarrollado soluciones ingeniosas que la otra podría adoptar:

| Característica / Optimización | Implementado en iOS 🍎 | Implementado en Android 🤖 | ¿Qué aporta si se adopta en la otra plataforma? |
| :--- | :---: | :---: | :--- |
| **Límite de concurrencia en red (Pool de 4)** | ✅ `withThrowingTaskGroup` limitado | ❌ `coroutineScope` lanza N corrutinas sin tope | **En Android:** Evita saturar el pool de sockets HTTP/2 de OkHttp/Firebase si el usuario tiene muchos amigos. |
| **Caché con caducidad temporal (TTL 60s)** | ✅ `CachedUserProfileRepository` | ❌ Caché indefinida en sesión | **En Android:** Permite refrescar biografías o avatares cambiados recientemente sin tener que reiniciar la app. |
| **Caché LRU para decodificación Base64** | ❌ Re-decodificación en UI | ✅ `ImageModelHelper` (`LruCache`) | **En iOS:** Evita coste de CPU de `Data(base64Encoded:)` en el hilo principal durante el scroll de SwiftUI. |
| **Fraccionamiento de lotes (`.chunked(450)`)** | ✅ Implementado en borrado | ✅ Implementado en borrado | **Paridad total:** Ambos evitan el crash de lote de Firestore (>500 ops). |
| **Invalidación reactiva por lista de amigos** | ✅ `loadIfNeeded(friendIDs:)` | ⚠️ Solo chequea si la lista local está vacía | **En Android:** Evita recargas si el usuario va a Perfil y vuelve a Inicio. |

---

## ⚠️ 4. Cuellos de Botella Estructurales Compartidos (Nivel Backend / Firestore)

A pesar del buen trabajo en ambos clientes, existen limitaciones inherentes al contrato de datos y a Firebase que afectan por igual a Android y a iOS:

### 4.1. Descarga completa de dudas antes del filtrado
* **El mecanismo:** Para no requerir índices compuestos en Firebase Console `(userId ASC, timestamp DESC)`, tanto Android como iOS consultan:
  ```text
  caprices.whereEqualTo("userId", friendId)
  ```
  y luego recortan los últimos 20 en la memoria del dispositivo.
* **El problema a escala:** Si un amigo tiene 80 caprichos publicados a lo largo del tiempo, la app descarga los 80 documentos enteros por la red (incluidas las imágenes WebP Base64 embebidas) solo para quedarse con los 20 más recientes. Con 5 amigos activos, el volumen de datos descargados puede escalar a varios megabytes.

### 4.2. Tamaño del payload de fotos Base64
* **El mecanismo:** Para mantener la arquitectura en el plan gratuito de Firebase (0 €), las fotos WebP se serializan en Base64 en el campo `imageUrl` del propio documento (`data:image/webp;base64,...`).
* **El problema:** Un documento de Firestore con imagen pesa entre 100 KB y 250 KB. Una lista de 20 caprichos supone entre **2 MB y 5 MB de transferencia de red** en cada descarga completa en frío. En conexiones 4G/5G con cobertura inestable, transferir 4 MB requiere entre 800 ms y 2.000 ms independientemente de lo rápido que sea el dispositivo.

### 4.3. Comprobación individual de bloqueos amigo por amigo
* **El mecanismo:** En los casos de uso de amistades, comprobar si existe un bloqueo saliente o entrante con `isBlocked(currentUserId, friendId)` realiza 2 lecturas puntuales por cada amigo.
* **El problema:** Para 10 amigos, se generan **20 lecturas de Firestore** solo para verificar bloqueos. Una única consulta a la subcolección de bloqueos propios del usuario (`userBlocks/{uid}/blockedUsers`) cargaría todos los IDs bloqueados en **1 sola lectura**.

### 4.4. Cálculo de "Hice caso" en la pantalla de Perfil
* **El mecanismo:** Para mostrar el porcentaje de decisiones ("Hice caso en X de Y dudas") y las categorías, ambos clientes cargan los 50 caprichos del perfil y consultan en paralelo las subcolecciones `votes` de todas las dudas cerradas.
* **El problema:** Si el usuario tiene 30 dudas cerradas, se disparan **30 consultas a subcolecciones `caprices/{id}/votes`** nada más entrar al perfil, aunque el usuario solo haya entrado a mirar sus recuerdos o su biografía y no revise la pestaña de estadísticas.

---

## 🏷️ 5. Evaluación de Necesidad de cada Ajuste (Semáforo de Prioridades)

Para decidir con criterio técnico qué conviene hacer y qué no, valoramos cada posible optimización con una etiqueta de necesidad estandarizada:

```text
[🔴 Muy Necesario]           -> Crítico para evitar errores duros, caídas o sobrecostes insostenibles.
[🟡 Necesario]               -> Gran ganancia de velocidad percibida (2-3x) y reducción masiva de peticiones.
[🟢 Poco Necesario]          -> Micro-optimización o refinamiento estético; la app funciona bien sin él.
[⚪ No Necesario en esta fase]-> Sobreingeniería prematura; complejidad innecesaria para el alcance actual.
```

| Ajuste / Optimización Propuesta | Etiqueta de Necesidad | Justificación Técnica para Ambos Equipos |
| :--- | :---: | :--- |
| **Comprobación de bloqueos en lote (1 query)** | 🟡 **Necesario** | Pasa de $2N$ consultas a 1 sola. Con 10 amigos ahorra 19 lecturas por refresco de forma inmediata y con solo 4 líneas de código en ambos repositorios. |
| **Lazy-Loading de votos en Perfil (bajo demanda)** | 🟡 **Necesario** | Evita disparar hasta 50 consultas de votos al abrir el perfil. Solo se calculan si el usuario pulsa la pestaña *Estadísticas* o para los 9 recuerdos visibles. |
| **Límite de concurrencia en Android (Pool de 4)** | 🟡 **Necesario (Android)** | Android adopta la buena práctica que ya tiene iOS en `withThrowingTaskGroup`, evitando saturar conexiones simultáneas. |
| **Caché de decodificación Base64 en iOS** | 🟢 **Poco Necesario (iOS)** | Aunque pre-decodificar ahorra ciclos de CPU, `SDWebImageWebPCoder` y `CapriceImageView` en iOS ya mantienen la imagen estable sin tirones perceptibles en pruebas reales. |
| **Filtro temporal en Feed (`timestamp >= cutoff`)** | 🟢 **Poco Necesario** | Útil a futuro si un amigo tiene 200 caprichos. Hoy, en fase de pruebas con pocos caprichos por amigo, el impacto es marginal. |
| **Base de datos local completa (Room / CoreData / SQLite)** | ⚪ **No Necesario en esta fase** | Introduciría sincronización bidireccional compleja, migraciones y desalineación de paridad sin aportar una mejora que no logre la memoria RAM. |
| **Migración a Cloud Storage de pago (Plan Blaze)** | ⚪ **No Necesario en esta fase** | El objetivo del proyecto es funcionar a **0 € de coste**. La compresión WebP actual (800 px al 75%) cabe perfectamente en Firestore. |

---

## ⚖️ 6. Valoración Coste vs. Beneficio: ¿Es necesario optimizar ahora?

Ambos equipos deben evaluar si este esfuerzo está justificado en la fase actual del desarrollo:

| Criterio | Situación para Pruebas / Demo Actual | Situación para Producción Masiva |
| :--- | :--- | :--- |
| **Volumen de datos por usuario** | Pocos amigos (2 a 5) y pocos caprichos (< 15) | Decenas de amigos y cientos de dudas |
| **Tiempo de carga en frío** | **400 ms – 900 ms** (muy aceptable) | **2.500 ms – 4.000 ms** (perceptiblemente lento) |
| **Consumo de cuota Spark (50k reads)** | Menos de 500 lecturas/día (muy lejos del límite) | Se puede alcanzar el límite con ~800 usuarios activos |
| **Riesgo de regresiones en código** | Tocar el pipeline puede romper paridad | Necesario para escalar |

> [!IMPORTANT]
> **Dictamen Técnico:**  
> **Para el estado actual del proyecto (validación funcional y académica de los flujos), las optimizaciones existentes en Android e iOS son MÁS QUE SUFICIENTES**. Las aplicaciones responden rápido, no bloquean la UI y cumplen todas las especificaciones de paridad.  
> **Solo si se desea preparar la app para usuarios intensivos o un despliegue real con cientos de caprichos, convendría abordar los 2 ajustes etiquetados como 🟡 Necesario.**

---

## 💡 7. Código de los Ajustes [🟡 Necesario] (Si se decide aplicarlos)

Si ambos equipos acuerdan incorporar las optimizaciones marcadas como **[🟡 Necesario]**, este es el código simétrico correspondiente:

### 1. Comprobación de bloqueos en lote (1 query en lugar de 2N)
En lugar de preguntar por cada amigo si está bloqueado, leer una sola vez los bloqueos propios:
* **En Android (`GetAcceptedFriendsUseCase.kt`):**
  ```kotlin
  val blockedIds = friendshipRepository.getBlockedUserIds(currentUserId).getOrDefault(emptyList()).toSet()
  val activeFriends = acceptedFriendships.filterNot { blockedIds.contains(it.friendId) }
  ```
* **En iOS (`GetAcceptedFriendsUseCase.swift`):**
  ```swift
  let blockedIDs = Set(try await friendshipRepository.getBlockedUserIds(currentUserId))
  let activeFriends = acceptedFriendships.filter { !blockedIDs.contains($0.friendId) }
  ```

### 2. Cálculo perezoso (*Lazy-Loading*) de votos en Perfil
* **Estrategia:** Al abrir `ProfileView` / `ProfileScreen`, descargar únicamente los 50 caprichos base (1 query de ~200 ms).
* **Diferimiento:** No consultar las subcolecciones `votes` de inmediato. Consultarlas **únicamente cuando el usuario pulsa la pestaña "Estadísticas"** (`selectedTab == 1`) o calcular el veredicto solo para los recuerdos que estén actualmente en pantalla.

---

## 📋 8. Conclusión y Próximos Pasos Compartidos

1. **Paridad actual garantizada:** Tanto Android como iOS cuentan con soluciones eficaces de caché en memoria y concurrencia controlada que aseguran un funcionamiento fluido.
2. **Sin urgencia de refactor:** Ningún cambio es obligatorio de forma inmediata; el proyecto está listo para ser defendido y probado tal cual está.
3. **Punto de decisión:** Ambos equipos pueden valorar incorporar los ajustes **[🟡 Necesario]** (bloqueos en lote y estadísticas diferidas) de forma conjunta cuando convenga, o mantener el código actual ya verificado.
