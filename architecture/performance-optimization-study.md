# ⚡ Estudio de Optimización de Tiempos de Carga y Rendimiento — Caprichómetro
> **Documento de Propuesta Técnica Compartida (Android e iOS)**  
> **Fecha:** 10 de noviembre de 2026  
> **Autores:** Equipo Android (Adrián)  
> **Destinatario para Segunda Opinión:** Equipo iOS (Daniel y su agente de IA)  
> **Estado:** 🟡 Propuesta en revisión — Solicitud de validación cruzada antes de implementar

---

## 🎯 1. Propósito del Estudio y Solicitud de Segunda Opinión

Tras las recientes actualizaciones en ambas plataformas (migración a corrutinas con `Dispatchers.IO` en Android y concurrencia con `withThrowingTaskGroup` en iOS), **hemos resuelto el problema de bloqueo del hilo principal (UI)**: la interfaz ya no se congela ni crashea al realizar peticiones.

Sin embargo, en las pruebas de uso real sobre conexiones móviles (4G/5G con latencias de 80–250 ms por round-trip), se ha observado que **la pantalla de inicio (Feed) y la pantalla de Perfil todavía presentan tiempos de carga perceptibles (1,8 s – 3,5 s con spinners vacíos)**.

### ❓ ¿Por qué subimos este estudio a la documentación compartida?
Queremos que el equipo de iOS (Daniel y su agente de IA) analice esta propuesta técnica y nos dé su **segunda opinión**:
1. ¿Experimenta iOS los mismos cuellos de botella con la carga en paralelo de amigos y votos?
2. ¿Consideráis viable y prioritaria la adopción de estas técnicas en ambos clientes para mantener paridad en la experiencia de usuario?
3. ¿Tenéis observaciones o alternativas más sencillas desde el ecosistema Swift / SwiftUI?

---

## 🔬 2. Auditoría Técnica: Los 5 Cuellos de Botella Detectados

Al auditar los casos de uso y repositorios de datos que comparten ambas plataformas bajo el contrato de Firebase, encontramos 5 puntos críticos que penalizan los tiempos de carga:

```mermaid
flowchart TD
    subgraph Actual["⚠️ Flujo Actual en el Arranque (Tormenta de Red)"]
        A["Usuario abre la app"] --> B["Feed: GetFriendsCapricesUseCase"]
        A --> C["Avisos: NotifyFriendCapriceUseCase"]
        A --> D["Perfil: GetCapricesUseCase(50)"]
        
        B --> E["GetAcceptedFriendsUseCase"]
        C --> E
        
        E --> F["N amigos x 2 queries isBlocked()"]
        B --> G["N amigos x 1 query getCaprices(20)"]
        C --> H["N amigos x 1 query getCaprices(1)"]
        
        D --> I["50 queries simultáneas getVotes() en Perfil"]
    end
    style Actual fill:#2A1414,stroke:#E5484D,stroke-width:2px
```

### Cuello de Botella A: N+1 Consultas en la Comprobación de Bloqueos
* **Código afectado:** `GetAcceptedFriendsUseCase.kt` / `.swift`
* **Mecánica:** Para cada amistad aceptada, el caso de uso ejecuta:
  ```kotlin
  val isBlocked = friendshipRepository.isBlocked(currentUserId, friendId)
  ```
  `isBlocked` hace **2 lecturas de documentos** en Firestore (`userBlocks/{blocker}/blockedUsers/{blocked}` y viceversa).
* **Impacto:** Con 10 amigos, se realizan **20 peticiones de red a Firestore** únicamente para comprobar si están bloqueados. Si un usuario tiene 15 amigos, son **30 lecturas**.

### Cuello de Botella B: Consultas Duplicadas en el Arranque (Feed vs. Notificaciones)
* **Código afectado:** `MainActivity.kt` (Android) / `LoggedInView.swift` (iOS).
* **Mecánica:** En cuanto el usuario inicia sesión, se disparan en paralelo:
  1. `loadFriendsFeed()`: descarga hasta 20 caprichos por amigo.
  2. `checkAndNotifyUnnotifiedFriendCaprices()`: descarga el último capricho (`limit=1`) de cada amigo para ver si hay que lanzar aviso local.
* **Impacto:** Ambos casos de uso ejecutan la lista de amigos por duplicado y hacen peticiones redundantes sobre la colección `caprices`. Para 10 amigos, son 10 queries del feed + 10 queries de notificaciones = **20 lecturas de caprichos en paralelo compitiendo por ancho de banda**.

### Cuello de Botella C: El Síndrome del "Amigo Más Lento" (`awaitAll` / `TaskGroup`)
* **Código afectado:** `GetFriendsCapricesUseCase`
* **Mecánica:** Se descargan los caprichos de todos los amigos usando `awaitAll()` o `TaskGroup`. Hasta que la promesa del **último amigo** no se resuelve, la lista resultante no se entrega a la interfaz.
* **Impacto:** Si 9 amigos responden en 150 ms pero 1 amigo tarda 2.500 ms (por conexión lenta de Firebase o mala cobertura), **el usuario espera 2.500 ms frente a un spinner de carga**, aunque el 90% del feed ya esté listo en memoria.

### Cuello de Botella D: Sobrecarga en Perfil por Lectura Masiva de Votos (hasta 50 peticiones)
* **Código afectado:** `ProfileViewModel`
* **Mecánica:** Al abrir el perfil, se cargan los 50 caprichos más recientes. Inmediatamente después, se itera sobre todos los caprichos cerrados y se lanza:
  ```kotlin
  loadedCaprices.map { caprice -> async { voteRepository.getVotes(caprice.id) } }
  ```
* **Impacto:** Hasta **50 consultas simultáneas** a subcolecciones `caprices/{id}/votes` nada más entrar al perfil, aunque el usuario solo esté visualizando los 9 recuerdos visibles en la cuadrícula o nunca toque la pestaña de *Estadísticas*.

### Cuello de Botella E: Decodificación Base64 en el Hilo de Composición
* **Código afectado:** `ImageModelHelper.parseImageModel` / `CapriceImageView`
* **Mecánica:** Las imágenes se guardan como cadenas Base64 de 80 KB a 250 KB en el campo `imageUrl`. Si la decodificación `Base64.decode` se produce durante el ciclo de composición de Compose o en el cuerpo de una vista SwiftUI, consume **entre 15 y 45 ms de CPU** en el hilo principal por cada tarjeta visible.
* **Impacto:** Pérdida de frames ("jank" o tirones) al hacer scroll rápido en el Feed.

---

## 📊 3. Tabla Comparativa de Tiempos y Rendimiento: Sin vs. Con Optimización

A continuación se presentan las estimaciones basadas en mediciones de latencia de red estándar sobre Firebase Firestore (usando un perfil con **10 amigos** y **30 caprichos**):

### 3.1. Tiempos de Carga (Latencia en Milisegundos)

| Escenario de Uso | Estado Actual (Sin Optimizar) | Con los Trucos Propuestos | Ganancia / Factor de Aceleración |
| :--- | :---: | :---: | :---: |
| **Apertura de App (Feed en frío - 4G)** | **2.800 ms – 3.600 ms** (pantalla vacía con spinner) | **0 ms** (render inmediato de caché local) + refresco silencioso en ~600 ms | **🚀 Instantáneo (0 ms percibidos)** |
| **Refresco Manual del Feed (Pull-to-refresh)** | 2.400 ms | **550 ms – 750 ms** (sin duplicidad de bloqueos) | **⚡ 3,5x más rápido** |
| **Apertura de la Pantalla de Perfil** | **2.100 ms – 2.900 ms** (50 queries de votos) | **300 ms – 450 ms** (solo datos de perfil y caprichos base) | **⚡ 6x más rápido** |
| **Cálculo de la Pestaña "Estadísticas"** | Se calcula siempre al abrir perfil | Se calcula **solo bajo demanda** al pulsar la pestaña (400 ms) | **Ahorro total si no se visita** |
| **Desplazamiento / Scroll en el Feed (FPS)** | 42 – 50 FPS (micro-tirones por decodificación Base64) | **60 FPS estables** (pre-decodificación asíncrona fuera de UI) | **Fluidez perfecta** |

### 3.2. Consumo de Lecturas en Firestore (Por sesión de usuario típica)

| Operación | Lecturas Actuales | Lecturas Optimizadas | Reducción de Cuota |
| :--- | :---: | :---: | :---: |
| Comprobación de bloqueos (10 amigos) | 20 lecturas (`isBlocked` x 10) | **1 lectura** (`getBlockedUserIds`) | **-95%** |
| Descarga de Feed + Notificaciones | 20 lecturas (10 feed + 10 notify) | **10 lecturas** (unificadas) | **-50%** |
| Apertura de Perfil (Recuerdos + Votos) | 1 (perfil) + 1 (caprices) + 30 (votos) = **32 lecturas** | 1 (perfil) + 1 (caprices) = **2 lecturas** | **-93%** |
| **Total de lecturas en una sesión de 3 min** | **~54 lecturas** | **~14 lecturas** | **📉 -74% de lecturas totales** |

> [!TIP]
> **Impacto en costes:** En la capa gratuita de Firebase (Spark Plan: 50.000 lecturas/día), con el modelo actual 900 usuarios activos diarios agotarían la cuota diaria. Con la optimización propuesta, la misma cuota soporta **más de 3.500 usuarios activos diarios a coste 0 €**.

---

## 🛠️ 4. Los 4 "Trucos" Simples de Implementación (Sin Sobreingeniería)

No es necesario introducir bases de datos complejas (como Room o CoreData local) para lograr este salto de rendimiento. Se puede implementar de manera limpia con 4 ajustes concretos:

### Truco 1: *Stale-While-Revalidate* en Memoria para el Feed
* **Concepto:** Cuando el usuario entra a `HomeScreen` o vuelve a abrir la app, si ya existen `feedItems` en memoria (en el `StateFlow` o `@Published`), **se muestran de inmediato**.
* **Comportamiento:**
  1. La UI renderiza las tarjetas al instante (0 ms).
  2. En background (`Dispatchers.IO` / `Task`), se lanza la consulta de actualización.
  3. Al terminar, la lista se actualiza discretamente. El usuario nunca vuelve a ver un spinner a pantalla completa.

### Truco 2: Comprobación de Bloqueos en Lote (Batch Set O(1))
* **Problema actual:** Se llama a `isBlocked(currentUserId, friendId)` dentro del bucle de cada amigo.
* **Solución:** Hacer **una sola consulta** para obtener todos los bloqueos del usuario actual y convertirlo a un `Set<String>` en memoria:
  ```kotlin
  // Android
  val blockedUserIds = friendshipRepository.getBlockedUserIds(currentUserId).getOrDefault(emptyList()).toSet()
  val activeFriends = acceptedFriendships.filterNot { blockedUserIds.contains(it.friendId) }
  ```
  ```swift
  // iOS
  let blockedUserIDs = Set(try await friendshipRepository.getBlockedUserIds(currentUserId))
  let activeFriends = acceptedFriendships.filter { !blockedUserIDs.contains($0.friendId) }
  ```
* **Ahorro:** De 20–30 lecturas a **1 sola lectura**.

### Truco 3: Unificación del Pipeline Feed ↔ Notificaciones
* **Problema actual:** `loadFriendsFeed()` y `checkAndNotifyUnnotifiedFriendCaprices()` descargan lo mismo por separado.
* **Solución:** Cuando `loadFriendsFeed()` recibe los caprichos recientes de los amigos, esos mismos datos se pasan al verificador de notificaciones. Se elimina la segunda consulta concurrente de `limit = 1`.

### Truco 4: *Lazy-Loading* de Votos y Estadísticas en Perfil
* **Problema actual:** Al abrir el perfil, se consultan los votos de los 50 recuerdos a la vez.
* **Solución:**
  1. Al entrar al Perfil, solo se descargan los documentos de `caprices` del usuario (1 query rápida de ~200 ms).
  2. Los distintivos de veredicto (check verde / cruz roja) se calculan solo para los **primeros 9 recuerdos visibles** en la cuadrícula 3x3 inicial.
  3. El cálculo masivo de todas las dudas cerradas para el gráfico de dona ("Hice caso en X de Y") se traslada al evento de **selección de la pestaña "Estadísticas"** (`selectedTab == 1`). Si el usuario solo entra a ver su perfil o recuerdos, no se hace ninguna petición de votos.

---

## 🤝 5. Puntos de Consulta para la IA de iOS (Daniel)

Agradecemos que el equipo de iOS revise los siguientes puntos antes de proceder:

1. **¿Confirmáis la duplicidad de consultas en iOS?**  
   Revisad si `GetFriendsCapricesUseCase.swift` y `NotifyFriendCapriceUseCase.swift` están ejecutando lecturas separadas de amigos y si `isBlocked` se está llamando elemento a elemento en los TaskGroups.
2. **Compatibilidad con SwiftUI:**  
   ¿Ves viable en `LoggedInView.swift` o `ProfileView.swift` la estrategia de *Stale-While-Revalidate* y el retraso en el cálculo de estadísticas hasta la selección de pestaña?
3. **Priorización:**  
   ¿Estáis de acuerdo en priorizar primero el **Truco 2 (Batch de bloqueos a 1 query)** y el **Truco 1 (Feed instantáneo)** como fase 1 inmediata?

---
*Documento registrado en `shared-docs/architecture/performance-optimization-study.md` para seguimiento conjunto de paridad y rendimiento.*
