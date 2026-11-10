# Mediciones de rendimiento de Caprichómetro en iPhone

**Fecha:** 10 de noviembre de 2026. **Equipo:** iOS. **Estado:** medición de referencia en dispositivo real, anterior a implementar las nuevas propuestas de rendimiento.

En el iPhone 12 probado por Wi-Fi, el feed necesitó entre **1,56 y 3,24 segundos** desde la marca interna de arranque hasta tener los datos listos. Los tres refrescos completos tardaron entre **0,59 y 0,82 segundos**. Resolver amigos y bloqueos concentró aproximadamente el **87 %** del tiempo de refresco en estas muestras. Los datos favorecen evitar primero las resoluciones repetidas de amistades y bloqueos.

El perfil con veinte caprichos cerrados tuvo sus recuerdos disponibles a los **123–226 ms** desde la señal de aparición de la vista y terminó el cálculo de resultados a los **212–413 ms**. Son tiempos del modelo, no del primer fotograma presentado. Estas observaciones complementan el [estudio compartido, revisado hasta 9d5c426](https://github.com/DanielLuzardo/caprichometro_docs/blob/9d5c426/architecture/performance-optimization-study.md). Las cifras y propuestas de su primera versión se distinguen de estas mediciones reales.

## Condiciones de la prueba

| Elemento | Condición |
| --- | --- |
| Dispositivo | iPhone 12 físico con iOS 27.2.1 |
| Conexión | Wi-Fi confirmado por Daniel; cable USB al Mac y pantalla visible en Device Hub |
| Compilación | Release, SDK iOS 27.2, Xcode 27.2 |
| Código | feature/caprices sobre 8cade8b, con los cambios locales de Chain y Builder existentes al iniciar la prueba |
| Cuenta | Sesión iniciada y tres amigos aceptados; se omiten nombres y UID |
| Feed | Diecinueve caprichos: diez de un amigo, nueve de otro y cero del tercero |
| Perfil | Veinte caprichos propios cerrados; tres documentos de voto devueltos en conjunto por carga |
| Repeticiones | Tres arranques de proceso, tres refrescos, cuatro apariciones del perfil y tres regresos a Inicio con caché |
| Caché | Se conservan sesión y almacenamiento del SDK entre arranques; no se reinicia iOS ni se borra la app |

Las marcas se añadieron a una copia temporal del código. Se usaron intervalos os_signpost y registros numéricos con DispatchTime.now().uptimeNanoseconds. Se cuentan duraciones, llamadas y documentos; no contenido de publicaciones, fotos, credenciales o identificadores de usuarios. Se guardó un manifiesto de hashes de los fuentes originales y no cambiaron durante el estudio.

La navegación se realizó desde Device Hub. El gesto remoto de deslizar no activaba el refresco de forma reproducible. Se añadió solo a la copia temporal un botón que llamaba al mismo CapriceFeedViewModel.load() que utiliza .refreshable. Al terminar se compiló e instaló una copia limpia del código de trabajo y se verificó Inicio sin ese botón, conservando la cuenta y los datos.

## Resultados de latencia

Los valores están en **milisegundos**. Algunas operaciones se solapan: las filas no deben sumarse.

| Operación | Muestras | Mínimo ms | Mediana ms | Máximo ms | Qué se midió |
| --- | ---: | ---: | ---: | ---: | --- |
| Arranque hasta feed listo | 3 | 1559,28 | 2051,29 | 3240,59 | Desde app.init hasta feed.data.ready; no primer fotograma del sistema. |
| Refresco del feed | 3 | 587,29 | 591,05 | 816,99 | Desde entrar en load() hasta terminar con datos en el modelo. |
| Resolver amigos durante el refresco | 3 | 504,36 | 513,12 | 741,47 | Amistades, bloqueos y perfiles necesarios. |
| Datos básicos del perfil | 4 | 54,87 | 58,51 | 100,61 | Operación de lectura del perfil en el ViewModel. |
| Carga de recuerdos | 4 | 90,17 | 99,99 | 194,45 | Operación de carga de veinte caprichos propios. |
| Cálculo de resultados | 4 | 88,98 | 126,42 | 159,11 | Veinte consultas de votos concurrentes y agregación. |
| Perfil visible hasta recuerdos disponibles | 4 | 122,71 | 126,56 | 225,91 | Señal onAppear hasta asignación de recuerdos; no latencia exacta de píxeles. |
| Perfil visible hasta resultados calculados | 4 | 211,78 | 262,31 | 413,28 | Señal onAppear hasta terminar el cálculo de veredictos. |
| Comprobar feed reutilizable | 3 | 0,043 | 0,044 | 0,047 | Rama de caché de loadIfNeeded; no tiempo de renderizado. |
| Conversión Base64 a Data | 12 | 0,027 | 0,036 | 0,071 | Conversiones observadas en las imágenes de esta cuenta. |
| Decodificación de imagen | 12 | 10,835 | 13,764 | 20,527 | Tiempo transcurrido de la operación en segundo plano; no CPU principal. |

### Muestras de las cargas principales

| Repetición | Arranque hasta feed listo ms | Refresco completo ms |
| --- | ---: | ---: |
| 1 | 3240,59 | 587,29 |
| 2 | 2051,29 | 816,99 |
| 3 | 1559,28 | 591,05 |

Son series independientes, no pares antes y después. La mediana de arranque es **2051,29 ms**; la de refresco, **591,05 ms**. No se ha implementado una variante optimizada durante este estudio para calcular un factor de aceleración.

## Resolución repetida de amigos y bloqueos

En cada uno de los tres arranques con registros completos se observaron tres recorridos de resolución de los tres amigos y **nueve llamadas a isBlocked**. Cada una solicita dos documentos: dieciocho accesos lógicos a documentos de bloqueo en ese tramo.

La secuencia observada concuerda con el código:

1. El ViewModel compartido de amistades resuelve los amigos de la sesión.
2. El feed empieza una carga y vuelve a resolverlos mediante LoadIncomingFriendRequestsUseCase.
3. Cuando la lista compartida pasa de vacía a tres amigos, cambia el identificador de la tarea de CapriceFeedView. El primer intento se cancela o descarta y empieza otro recorrido.

El primer intento no entregó feed.data.ready; el siguiente sí. En la primera muestra, el intento que entregó datos duró **1240,59 ms**, pero desde app.init hasta esos datos transcurrieron **3240,59 ms**. Tomar solo la duración del último intento ocultaría parte de la espera.

En los tres refrescos, resolver amigos consumió **504,36 ms**, **741,47 ms** y **513,12 ms**: el **85,88 %**, **90,76 %** y **86,82 %** de cada refresco. La caché de perfiles evita parte de sus lecturas, pero no elimina las comprobaciones de bloqueo.

La primera mejora a comparar sería compartir una resolución válida para la misma cuenta y revisión de amistades, evitando la carga inicial que se reinicia al recibir la lista. Esa colaboración debe mantenerse mediante puertos o casos de uso; Application no debe depender de un ViewModel SwiftUI.

## Caprichos y volumen descargado

Se confirmó que recuperación de avisos y feed hacen lecturas puntuales separadas. Para los amigos con diez y nueve publicaciones, las consultas con límite lógico de uno devolvieron **diez y nueve documentos**. El feed volvió a recuperar esos documentos.

El adaptador actual consulta por userId, ordena localmente y aplica prefix(limit) después. Seleccionar un último capricho no significa que el servidor descargue un solo documento.

Una apertura con una visita al perfil registró siete consultas puntuales de caprichos y **58 documentos devueltos**: diecinueve para recuperar avisos, diecinueve para el feed y veinte propios. Las cadenas de imagen sumaron **484 567 bytes** entre esas respuestas; los veinte documentos propios aportaron **341 437 bytes**. Es el tamaño acumulado de las cadenas recuperadas, con respuestas repetidas contadas por separado, no tráfico exacto de red.

Con historiales grandes conviene comparar este enfoque con orden y límite en servidor mediante un índice y, si procede, paginación. Ordenar localmente evita la dependencia del índice compuesto en este camino, pero no reduce por sí solo los documentos descargados.

Compartir lecturas entre feed y avisos es viable conservando el resultado **por amigo antes del corte global de veinte**. También hay que respetar la confirmación de servidor de los avisos. Usar únicamente las veinte publicaciones finales podría dejar amigos sin notificación.

## Perfil y votos

Las cuatro apariciones del perfil generaron **veinte consultas de votos cada una**, ochenta en total. Cada conjunto devolvió tres documentos de voto y numerosas listas vacías. La cabecera y los recuerdos pudieron aparecer antes de terminar el cálculo completo.

Cambiar de Recuerdos a Estadísticas dentro de una visita reutilizó el cálculo. Salir hacia Inicio y regresar al perfil sí originó otra carga de recuerdos y veinte consultas de votos. Concuerda con ProfileViewModel.load(), que invalida las marcas de estadísticas al iniciar otra carga.

Los votos alimentan los distintivos de Recuerdos, «Hice caso» de la cabecera y Estadísticas. Diferir todo hasta seleccionar Estadísticas modificaría las otras presentaciones. Una mejora compatible sería conservar resultados por cuenta y conjunto de caprichos, con refresco controlado. Si se cargan por visibilidad, deben seguir solicitándose al desplazarse; nueve elementos no deberían ser un límite fijo.

El cálculo con veinte consultas concurrentes tuvo una mediana de **126,42 ms**. Esto no establece el coste de cincuenta caprichos con muchos votos ni reproduce las condiciones móviles de la propuesta Android.

## Caché e imágenes

En los tres regresos a Inicio se conservaron las diecinueve publicaciones sin empezar otra carga del feed. La comprobación de caché duró **0,043–0,047 ms**; es tiempo de una rama del modelo, no renderizado de pantalla de 0 ms.

Mostrar datos y revalidar en segundo plano es viable. El comportamiento actual reutiliza el feed, pero no revalida automáticamente en cada regreso. Una variante futura debería controlar antigüedad, cuenta, amigos y una única tarea, conservando contenido durante el refresco. La reapertura tras terminar el proceso requiere considerar por separado persistencia y reconstrucción del estado.

Las doce conversiones Base64 observadas tardaron **0,027–0,071 ms**. La decodificación de imagen, que ya usa Task.detached, tuvo duraciones transcurridas de **10,835–20,527 ms**. Son etapas distintas; ese segundo intervalo no equivale a CPU consumida íntegramente en el actor principal. En esta cuenta no se reprodujo la estimación de 15–45 ms de CPU principal por conversión Base64 de la primera versión del estudio.

## Fluidez registrada con Instruments

Se capturaron por separado **90 segundos** con Animation Hitches, Time Profiler y os_signpost. El exportador atribuyó a Caprichómetro **diez hitches**: nueve de aproximadamente **16,7 ms** y uno de **33,3 ms**. Hubo arranque, cambios de pestaña y notificaciones de otras apps, con la pantalla remota activa.

El contador de superficies mostradas por segundo mezcla periodos activos e inactivos. No es una medida de FPS de desplazamiento continuo. Esta captura no demuestra «60 FPS estables» ni permite una media comparable con las estimaciones de FPS de la primera versión del estudio. Sí localiza pequeños incumplimientos de plazos de presentación que conviene investigar con una captura específica de desplazamiento y la misma secuencia en ambas variantes.

## Respuesta al equipo Android

### Duplicidad de consultas en iOS

Se confirman lecturas de caprichos separadas y la resolución repetida de amigos y bloqueos. El reparto de archivos es distinto del supuesto del estudio: FriendCapriceNotificationsViewModel recibe los amigos compartidos desde LoggedInView; NotifyFriendCapriceUseCase gestiona autorización, entrega e historial. El feed vuelve a resolver amigos mediante su caso de uso. Los bloqueos se comprueban en ese recorrido previo, no dentro del grupo que descarga caprichos.

El feed agregado espera al conjunto de peticiones de Firestore. La variación corresponde a esas peticiones: no se consulta el teléfono del amigo ni necesita estar conectado.

### Compatibilidad con SwiftUI

Es viable conservar contenido durante una revalidación y compartir peticiones en curso por cuenta, amigo y política de origen de datos. El estado debe publicarse en MainActor, con cancelación y versiones para descartar respuestas antiguas. No hace falta cambiar a Combine ni añadir una base de datos local para reutilizar datos dentro de la sesión.

La carga diferida de votos es viable si preserva cabecera, distintivos y avance al desplazarse. En esta muestra, evitar recalcular al regresar al perfil resulta una alternativa más directa que retirar de la cabecera un dato ya implementado.

### Prioridad de bloqueos en lote y feed inmediato

La resolución de amigos y bloqueos merece prioridad por su peso medido. No debe sustituirse por una consulta únicamente de bloqueos salientes: se perdería el bloqueo inverso. El Set acelera la comprobación de pertenencia, pero obtenerlo tiene un coste y no proporciona por sí mismo quién ha bloqueado al usuario actual. Un fallo de consulta tampoco debe interpretarse como «no hay bloqueos».

Orden para el siguiente experimento:

1. Evitar resoluciones repetidas en el arranque y compartir el resultado de amistades con sus invalidaciones.
2. Comparar otra vez la misma cuenta y amigos, conservando ambos sentidos del bloqueo.
3. Compartir caprichos por amigo entre feed y avisos, manteniendo confirmación de servidor e historial.
4. Conservar y revalidar el feed sin vaciarlo y reutilizar resultados del perfil al regresar.
5. Repetir con historiales y votos mayores; comparar orden/límite en servidor y paginación, y estudiar el desplazamiento con una captura específica.

Estas variantes no se aplicaron durante la prueba. Los datos son una referencia para compararlas después, no una aceleración o ahorro ya demostrado.

## Lecturas del SDK y facturación

Las marcas cuentan operaciones del SDK y documentos devueltos. Una consulta puede devolver muchos documentos; una consulta vacía también puede tener cargo mínimo. Reglas de seguridad, caché y otras lecturas del servicio afectan al consumo. Por ello, «una consulta en lote» no equivale a «una lectura facturada» y estos registros no permiten proyectar usuarios diarios gratuitos. La [documentación de facturación de Firestore](https://firebase.google.com/docs/firestore/pricing) explica esas diferencias.

Las cifras de coste y aceleración de la propuesta Android necesitan una comparación reproducible y datos de consumo del servicio.

## Alcance y reproducción

Es una prueba piloto sobre un dispositivo y una cuenta pequeños, con Wi-Fi y pocas repeticiones. No representa 4G/5G, cincuenta recuerdos con muchos votos, una instalación sin sesión o un arranque tras reiniciar iOS. La instrumentación, la carga por cable y Device Hub pueden afectar a las duraciones. Las series de latencia sin Instruments se mantienen separadas de la captura de fluidez con Instruments.

Para repetirla: compilación Release, mismos datos, dispositivo, conexión y secuencia; registrar por separado arranque, refresco, regreso a Inicio y perfil; conservar origen de datos/cache y documentos. Aplicar una sola variante cada vez e informar muestras, rango y mediana sin convertir una duración de función en latencia exacta de pantalla.

La instrumentación y sus binarios permanecen fuera de los repositorios. Los logs y trazas brutas se guardan localmente y no forman parte de este documento ni de su commit. Se verificó que los fuentes iOS conservan sus hashes y que la app quedó restaurada sin controles temporales. No se publicaron caprichos, votos, solicitudes o cambios de perfil durante la prueba.

Referencias de método: [Recording Performance Data de Apple](https://developer.apple.com/documentation/os/recording-performance-data) y [Reducing your app’s launch time](https://developer.apple.com/documentation/xcode/reducing-your-app-s-launch-time).
