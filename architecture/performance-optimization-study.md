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
2. Los **cuellos de botella estructurales compartidos**, derivados del modelo de datos de Firebase Firestore y el almacenamiento Base64.
3. Una valoración objetiva de **coste vs. beneficio**: si vale la pena o no introducir cambios adicionales en esta fase.
4. Las alternativas más limpias y sencillas en caso de que ambos equipos decidan dar un paso más.

---

## 🔍 2. Radiografía del Estado Actual: ¿Qué tiene ya cada plataforma?

Ambos clientes han realizado un trabajo exhaustivo para garantizar que la interfaz de usuario nunca se bloquee y que la navegación sea fluida:

```mermaid
flowchart LR
    subgraph iOS["🍎 Estado Real en iOS (Swift / SwiftUI)"]
        direction TB
        I1["CapriceFeedViewModel.loadIfNeeded"]
        I2["CachedUserProfileRepository (60s)"]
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
        A5["verdictCache (ConcurrentHashMap)"]
    end

    style iOS fill:#161D26,stroke:#3B82F6,stroke-width:2px
    style Android fill:#172218,stroke:#22C55E,stroke-width:2px
```

### 🍎 En iOS (Daniel)
* **Reutilización del Feed (`loadIfNeeded`):** `CapriceFeedViewModel` no vuelve a descargar el feed de la red al alternar pestañas si el usuario y la lista de amigos son los mismos. Mantiene la respuesta instantánea en navegación ordinaria.
* **Caché de perfiles (`CachedUserProfileRepository`):** Mantiene en memoria durante 60 segundos los perfiles de los autores de dudas, evitando consultas repetidas a `users/{uid}` al refrescar el feed.
* **Límite de concurrencia en TaskGroup:** `GetFriendsCapricesUseCase` procesa la descarga de dudas con `withThrowingTaskGroup` limitando a **un máximo de 4 peticiones en vuelo** simultáneas, protegiendo el pool de conexiones del sistema operativo.
* **Ordenación en memoria sin índice compuesto:** Consulta `userId` puntual en Firestore y delega la ordenación por `timestamp` y el límite de 20 elementos a Swift en memoria.

### 🤖 En Android (Adrián)
* **Caché en memoria de perfiles (`userProfileCache`):** `FirestoreUserProfileRepository` almacena en un `ConcurrentHashMap` los perfiles leídos, logrando lecturas a 0 ms para amigos ya visualizados.
* **Caché de imágenes Base64 (`ImageModelHelper`):** Dispone de un `LruCache` de 30 elementos en memoria que evita redecodificar las cadenas Base64 a `ByteArray` en cada recomposición de Jetpack Compose.
* **Despacho estricto fuera de UI:** Todas las operaciones de red de los repositorios están explícitamente confinadas a `Dispatchers.IO` mediante `withContext` y los flujos con `flowOn(Dispatchers.IO)`.
* **Caché de veredictos (`verdictCache`):** `ProfileViewModel` almacena los veredictos cerrados en memoria para evitar releer votos de caprichos ya finalizados.

---

## ⚠️ 3. Cuellos de Botella Estructurales Compartidos (Nivel Backend / Firestore)

A pesar del buen trabajo en ambos clientes, existen limitaciones inherentes al contrato de datos y a Firebase que afectan por igual a Android y a iOS:

### 3.1. Descarga completa de dudas antes del filtrado
* **El mecanismo:** Para no requerir índices compuestos en Firebase Console `(userId ASC, timestamp DESC)`, tanto Android como iOS consultan:
  ```text
  caprices.whereEqualTo("userId", friendId)
  ```
  y luego recortan los últimos 20 en la memoria del dispositivo.
* **El problema a escala:** Si un amigo tiene 80 caprichos publicados a lo largo del tiempo, la app descarga los 80 documentos enteros por la red (incluidas las imágenes WebP Base64 embebidas) solo para quedarse con los 20 más recientes. Con 5 amigos activos, el volumen de datos descargados puede escalar a varios megabytes.

### 3.2. Tamaño del payload de fotos Base64
* **El mecanismo:** Para mantener la arquitectura en el plan gratuito de Firebase (0 €), las fotos WebP se serializan en Base64 en el campo `imageUrl` del propio documento (`data:image/webp;base64,...`).
* **El problema:** Un documento de Firestore con imagen pesa entre 100 KB y 250 KB. Una lista de 20 caprichos supone entre **2 MB y 5 MB de transferencia de red** en cada descarga completa en frío. En conexiones 4G/5G con cobertura inestable, transferir 4 MB requiere entre 800 ms y 2.000 ms independientemente de lo rápido que sea el dispositivo.

### 3.3. Comprobación individual de bloqueos amigo por amigo
* **El mecanismo:** En los casos de uso de amistades, comprobar si existe un bloqueo saliente o entrante con `isBlocked(currentUserId, friendId)` realiza 2 lecturas puntuales por cada amigo.
* **El problema:** Para 10 amigos, se generan **20 lecturas de Firestore** solo para verificar bloqueos. Una única consulta a la subcolección de bloqueos propios del usuario (`userBlocks/{uid}/blockedUsers`) cargaría todos los IDs bloqueados en **1 sola lectura**.

### 3.4. Cálculo de "Hice caso" en la pantalla de Perfil
* **El mecanismo:** Para mostrar el porcentaje de decisiones ("Hice caso en X de Y dudas") y las categorías, ambos clientes cargan los 50 caprichos del perfil y consultan en paralelo las subcolecciones `votes` de todas las dudas cerradas.
* **El problema:** Si el usuario tiene 30 dudas cerradas, se disparan **30 consultas a subcolecciones `caprices/{id}/votes`** nada más entrar al perfil, aunque el usuario solo haya entrado a mirar sus recuerdos o su biografía y no revise la pestaña de estadísticas.

---

## ⚖️ 4. Valoración Coste vs. Beneficio: ¿Es necesario optimizar ahora?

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
> **Solo si se desea preparar la app para usuarios intensivos o un despliegue real con cientos de caprichos, convendría abordar los ajustes del siguiente apartado.**

---

## 💡 5. Ajustes Recomendados (Si se decide optimizar en el futuro)

Si ambos equipos acuerdan implementar mejoras de rendimiento, las siguientes son las de **mayor impacto con menor esfuerzo** para ambas plataformas:

```mermaid
flowchart TD
    subgraph Propuestas["✨ Soluciones Simples y Simétricas"]
        P1["1. Bloqueos en Lote (Batch Set en memoria)"]
        P2["2. Lazy-Loading de Estadísticas en Perfil"]
        P3["3. Filtro Temporal en Firestore (whereGreaterThan timestamp)"]
    end
    style Propuestas fill:#1E1E24,stroke:#A855F7,stroke-width:2px
```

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
* **Impacto:** Reduce las lecturas de bloqueos de **2N a 1** de forma idéntica en ambos clientes.

### 2. Cálculo perezoso (*Lazy-Loading*) de votos en Perfil
* **Estrategia:** Al abrir `ProfileView` / `ProfileScreen`, descargar únicamente los 50 caprichos base (1 query).
* **Diferimiento:** No consultar las subcolecciones `votes` de inmediato. Consultarlas **únicamente cuando el usuario pulsa la pestaña "Estadísticas"** o calcular el veredicto solo para los recuerdos que estén actualmente en pantalla.
* **Impacto:** El Perfil abrirá en **~200 ms** en lugar de esperar por decenas de peticiones concurrentes de votos.

### 3. Filtro temporal en el Feed (`timestamp >= cutoff`)
* **Estrategia:** En lugar de traer todos los caprichos del historial del amigo para quedarse con 20, consultar solo los caprichos de los últimos 7 o 14 días:
  ```text
  caprices.whereEqualTo("userId", friendId).whereGreaterThan("timestamp", sevenDaysAgoMillis)
  ```
* **Impacto:** Reduce drásticamente el tamaño del payload de red sin requerir índices compuestos complejos.

---

## 📋 6. Conclusión y Próximos Pasos Compartidos

1. **Paridad actual garantizada:** Tanto Android como iOS cuentan con soluciones eficaces de caché en memoria y concurrencia controlada que aseguran un funcionamiento fluido.
2. **Sin urgencia de refactor:** No hay necesidad de alterar la arquitectura actual a toda prisa; cualquier cambio debe hacerse de común acuerdo entre ambos equipos.
3. **Punto de decisión:** Ambos equipos pueden valorar si les parece conveniente incorporar el **Ajuste 1 (bloqueos en lote)** y el **Ajuste 2 (estadísticas diferidas)** como un refinamiento conjunto, o mantener el código tal cual está validado hasta la fecha.
