# Reporte de Perfilamiento de Desempeño: Sprint 2
 

## 1. Objetivo

Evaluar el desempeño de Vinilos durante la ejecución de cinco historias de usuario de los sprints 1 y 2, observando el **consumo de memoria**, la **utilización de CPU**, los **tiempos de respuesta disponibles** y la presencia de **errores o indicios de ANR**. El perfilamiento se realizará en **tres teléfonos Android físicos**, para comparar comportamientos asociados con distintos entornos de hardware y software.

**Alcance actual:** se cuenta con una ejecución de cada una de las cinco historias en el dispositivo 1. Falta obtener resultados equivalentes de los otros dos dispositivos. La ausencia de un ANR en estas ejecuciones **no prueba que no pueda ocurrir en otras condiciones**.

## 2. Historias de usuario evaluadas

| ID | Historia de usuario | Estado previo / inicio del escenario | Acción realizada | Fin del escenario |
|---|---|---|---|---|
| **HU01** | Catálogo de álbumes | Pantalla de selección de rol | Elegir Visitante o Coleccionista | Catálogo de álbumes cargado |
| **HU03** | Listado de artistas | Catálogo de álbumes cargado | Pulsar **Artistas** | Listado de artistas cargado |
| **HU06** | Detalle de coleccionista | Listado de coleccionistas cargado | Seleccionar un coleccionista | Detalle completo del coleccionista visible |
| **HU08** | Asociar canción | Detalle del álbum seleccionado cargado | Pulsar **Agregar canción**, escribir nombre y duración, y guardar | Confirmación / resultado del guardado |
| **HU11** | Agregar álbum a coleccionista | Detalle de un coleccionista cargado | Elegir **Agregar álbum**, seleccionar álbum, ingresar precio y estado, y confirmar | Confirmación / resultado de la asociación |

Para **tiempo de respuesta** (si se mide posteriormente), el intervalo de HU08 será **Guardar → confirmación** y el de HU11 será **Confirmar asociación → resultado**, sin contar el tiempo de escritura manual. Las mediciones de CPU y memoria comprenden todo el escenario observado en el Profiler.

## 3. Entorno de pruebas

### 3.1. Dispositivos utilizados

| Característica | Dispositivo 1 | Dispositivo 2 | Dispositivo 3 |
|---|---|---|---|
| Marca y modelo | **Xiaomi Redmi Note 13 Pro (4G)** | **Samsung Galaxy S24 Ultra** | **HUAWEI P20**  |
| Identificador del modelo | **23117RA68G** | **SM-S928B** |  **EML-L09**  |
| Versión de Android | **Android 15 (API 35)** | **Android 17 (API 37)** |  **Android 10 (API 29)**  |
| Memoria RAM instalada | **8  GB** | **12 GB** |  **4 GB**  |
| Procesador | **MediaTek Helio G99-Ultra** | **Qualcomm Snapdragon 8 Gen 3 (SM8650); plataforma pineapple** |  **Kirin 970; plataforma kirin970**  |
| Equipo físico | Sí | Sí | Sí |


### 3.2. Herramientas utilizadas

| Herramienta | Uso real en estas pruebas |
|---|---|
| Android Studio → **View Live Telemetry** | Observar CPU (`App`) y memoria total del proceso Vinilos en el tiempo. Exportar `.asdb` y capturas. |
| **Logcat** / `adb logcat` | Revisar advertencias de rendimiento, errores, posibles ANRs y, cuando estén presentes, peticiones HTTP. |
| **System Trace / Heap Dump** | **No ejecutados** en estas cinco mediciones. Se pueden usar como análisis posterior si se investigan bloqueos o fugas. |

## 4. Metodología de perfilamiento

### 4.1. Condiciones de ejecución

| Condición | Dispositivo 1 | Dispositivo 2 | Dispositivo 3 |
|---|---|---|---|
| Versión de la aplicación (tag/commit) | [Pendiente] | Rama develop-bo, commit 61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798 | Rama develop-bo, commit 61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798 |
| Tipo de compilación | **Debuggable** (observado en Profiler) | **Debuggable** (observado en Profiler) | Debuggable, versionName=1.0; mismo APK durante las mediciones |
| Conexión a internet | Wi-Fi  | Backend local por USB mediante adb reverse tcp:3000 tcp:3000; URL del APK http://127.0.0.1:3000/. No se registró el tipo de acceso a Internet para imágenes remotas | Backend local por USB mediante adb reverse tcp:3000 tcp:3000; URL del APK http://127.0.0.1:3000/. No se registró el tipo de acceso a Internet para imágenes remotas |
| Repeticiones por HU | **1** | **2** | **3** |
| Caché | Sin vaciado sistemático documentado; [confirmar] | App inicialmente sin instalar; tras instalar se completó una entrada al catálogo y se volvió al selector como calentamiento. Después se conservaron proceso, datos y cachés; sin GC solicitado ni vaciado sistemático | App inicialmente sin instalar; tras instalar se completó una entrada al catálogo y se volvió al selector como calentamiento. Después se conservaron proceso, datos y cachés; sin GC solicitado ni vaciado sistemático |
| Rol / álbum / coleccionista usados | [Registrar datos de prueba] | [Completar] | Coleccionista. HU06: Manolo Bellon. HU08: álbum de prueba 25, inicialmente vacío, con tres canciones de 1:45. HU11: colección de prueba 10, inicialmente vacía, con tres álbumes distintos por 150 y estado Active|


### 4.3. Criterio de medición

- **Memoria máxima (MB):** valor **Total** del gráfico `MEMORY` en Live Telemetry. Cuando no hay lectura sobre el máximo, se informa una **estimación visual**.
- **CPU máxima (%):** máximo aproximado del área verde **App** de `LIVE_CPU`, no la suma con **Others**. Los porcentajes no están exportados como una serie numérica verificable en este reporte.
- **Tiempo de respuesta E2E (ms):** desde la acción del usuario hasta que la pantalla termina de cargar o confirma el guardado. **No medido** en las pruebas disponibles.
- **Tiempo HTTP (ms):** solo cuando aparece en OkHttp / Logcat; **no equivale** al tiempo E2E.
- **ANR y estabilidad:** se reportan eventos observados en pantalla o en Logcat para el intervalo examinado; «no identificado» no asegura ausencia en todas las ejecuciones.

## 5. Resultados del perfilamiento

### 5.1. Resultados por dispositivo e historia

| Dispositivo | Historia | Memoria máxima (MB) | CPU máxima App (%) | Tiempo E2E (ms) | ANR observado |
|---|---|---:|---:|---|---|
| **1 – Redmi Note 13 Pro** | **HU01** | **198** (lectura) | **≈ 40** | No medido | No identificado |
| **1 – Redmi Note 13 Pro** | **HU03** | **≈ 188** | **≈ 30** | No medido | No identificado |
| **1 – Redmi Note 13 Pro** | **HU06** | **≈ 170** (lectura de 169.9) | **≈ 20** | No medido | No identificado |
| **1 – Redmi Note 13 Pro** | **HU08** | **≈ 200** | **≈ 25** | No medido | No identificado |
| **1 – Redmi Note 13 Pro** | **HU11** | **≈ 205–210** | **≈ 20** | No medido (HTTP: 384 ms) | No identificado |
| **2 – Samsung Galaxy S24 Ultra** | **HU01** | **345.6** | **10.2** | No medido | No identificado en el archivo |
| **2 – Samsung Galaxy S24 Ultra** | **HU03** | **440.1** | **13.2** | No medido | No identificado en el archivo |
| **2 – Samsung Galaxy S24 Ultra** | **HU06** | **438.9** | **11.0** | No medido | No identificado en el archivo |
| **2 – Samsung Galaxy S24 Ultra** | **HU08** | **540.8** | **12.6** | No medido | No identificado en el archivo |
| **2 – Samsung Galaxy S24 Ultra** | **HU11** | **537.2** | **14.0** | No medido | No identificado en el archivo |
| **3 - Huawei P20** | **HU01** | **186.3 (181.4–191.9)** | **27.4 (24.1–28.4)** | No medido | **No identificado en registros conservados** |
| **3 - Huawei P20** | **HU03** | **176.8 (168.1–191.9)** | **21.7 (19.0–23.0)** | No medido | **No identificado en registros conservados** |
| **3 - Huawei P20** | **HU06** | **165.1 (152.8–174.6)** | **27.3 (22.1–27.5)** | No medido | **No identificado en registros conservados** |
| **3 - Huawei P20** | **HU08** | **183.6 (183.5–189.4)** | **23.2 (17.8–25.2)** | No medido | **No identificado en registros conservados** |
| **3 - Huawei P20** | **HU11** | **200.1 (188.9–201.0)** | **25.0 (21.6–27.0)** | No medido | **No identificado en registros conservados** |

 
### 5.2. Análisis de consumo de memoria

**Dispositivo 1: Redmi Note 13 Pro.**

- **HU01:** al cargar el catálogo de álbumes, la memoria crece desde alrededor de 100 MB hasta una **lectura de 198 MB** cercana al segundo 11. La categoría **Graphics alcanza 68.6 MB** en ese punto; las imágenes y recursos de interfaz podrían contribuir al incremento. Posteriormente se observa alrededor de **189.7 MB**.
- **HU03:** la grabación comienza con memoria relativamente alta (aproximadamente **188 MB**) y muestra una reducción hacia **157.3 MB**. El máximo puede incluir recursos de la pantalla de álbumes que ya estaba cargada antes de pulsar Artistas.
- **HU06:** el consumo parte de aproximadamente **151 MB**, aumenta temporalmente a una **lectura de 169.9 MB** en el segundo 13.592 y retorna cerca de **151.2 MB**. En el punto inspeccionado se registraron 24.1 MB Java, 45.8 MB Native y 29.8 MB Graphics, entre otras categorías.
- **HU08:** durante el flujo de agregar una canción, la memoria oscila y presenta un máximo **visual aproximado de 200 MB**; la lectura de cierre visible es **174.6 MB**.
- **HU11:** durante la asociación de un álbum se observan varias oscilaciones, con un máximo estimado de **205–210 MB** y una lectura final de **185.4 MB**.

**Hallazgo preliminar:** HU11 registra el mayor máximo de memoria estimado, seguido de HU08 y HU01. Sin embargo, cada escenario parte de pantallas diferentes y puede retener datos anteriores. **Ninguna de estas gráficas, por sí sola, demuestra una fuga de memoria**. Se recomienda analizar objetos retenidos con Heap Dump si el consumo crece al repetir la navegación.

**Dispositivo 2: Samsung Galaxy S24 Ultra.**

- **HU01:** en la visita sostenida al catálogo la memoria pasa de 329.0 MB, en el cambio desde el selector de rol, a **345.6 MB** cerca del segundo 5.1 y se mantiene ahí mientras el listado sigue en pantalla. En ese máximo, Graphics aporta **207.1 MB**, Native **63.9 MB** y Java **22.7 MB**. Una pasada anterior de unos 2.5 s llegó a 319.9 MB y queda fuera de esta lectura.
- **HU03:** al pulsar Artistas el total está en **440.1 MB**. Esa lectura arrastra lo que ya ocupaban las pantallas anteriores de la misma sesión: Graphics 263.2 MB, Native 96.1 MB y Java 28.8 MB. Con el listado de artistas visible, el total baja a **370.7 MB** y cierra en **368.5 MB**. En ese tramo, Java queda en 19.6 MB, Native en 46.7 MB y Graphics en 252.2 MB.
- **HU06:** en la visita larga al detalle la memoria sube de 427.6 MB a **438.9 MB** cerca del segundo 39.6 y se queda junto a 434.9 MB hasta salir. En el máximo se registran 29.1 MB Java, 93.6 MB Native y 263.8 MB Graphics. Una apertura anterior, de unos 2 s, tuvo máximo de 393.5 MB.
- **HU08:** el detalle del álbum permanece abierto y la hoja de agregar canción se abre dos veces. El máximo del escenario es **540.8 MB** cerca del segundo 61, durante la primera hoja: Graphics **387.8 MB**, Native 74.7 MB y Java 23.5 MB. Al cerrar esa hoja el total baja hasta 350.0 MB. La segunda hoja llega a 452.4 MB y, al salir del detalle, la memoria queda en **378.1 MB**.
- **HU11:** el flujo de asociar un álbum se recorre dos veces en la misma grabación. En la primera hoja el total pasa de 413.1 MB a **537.2 MB** cerca del segundo 105.5, con Graphics **392.2 MB**, Native 65.8 MB y Java 24.4 MB. La segunda hoja alcanza 508.3 MB y, al cerrarla, el total vuelve a **424.5 MB**.

**Hallazgo en el dispositivo 2:** el mayor máximo es HU08 (540.8 MB), seguido de HU11 (537.2 MB). En ambos el pico coincide con la hoja abierta y el total desciende al cerrarla. Durante los 132 s de la grabación, Java se mueve entre unos 19 MB y 33 MB. El Total acompaña a Graphics, que va de 207 MB en el catálogo a 388 MB y 392 MB en las hojas de HU08 y HU11. El proceso siguió vivo de una historia a la siguiente, así que cada escenario parte con memoria de las pantallas anteriores. Estas curvas, por sí solas, no alcanzan para afirmar una fuga. Si el consumo crece al repetir la navegación, el siguiente paso es un Heap Dump.  
**Dispositivo 3:** [Añadir observaciones y comparación.]  
**Comparación entre dispositivos:** [Completar cuando existan los tres conjuntos.]

### 5.3. Análisis de CPU y tiempos de respuesta

En el dispositivo 1 se estimaron picos de CPU de **≈ 40% (HU01), ≈ 30% (HU03), ≈ 20% (HU06), ≈ 25% (HU08) y ≈ 20% (HU11)**. Son picos **transitorios** del área `App` en Live Telemetry; las gráficas muestran descensos después de la actividad. No se atribuyen a métodos concretos porque no se realizó una traza de métodos o System Trace.

Los picos de **HU08** y **HU11** representan el flujo completo del formulario (apertura, escritura, selección y guardado), no exclusivamente el tiempo de la acción Guardar.

**Dispositivo 2:** en el Galaxy S24 Ultra los máximos de CPU App, calculados desde la exportación con la misma serie verde de Live Telemetry, son **10.2 % (HU01), 13.2 % (HU03), 11.0 % (HU06), 12.6 % (HU08) y 14.0 % (HU11)**. Cada uno es una muestra de cerca de 0.2 s en el cambio de pantalla. Con la pantalla quieta, la serie App queda alrededor de **0.6 %**. El porcentaje es la fracción del tiempo de CPU disponible en los 8 núcleos, no la carga de un solo núcleo. Dentro de las cinco historias el mayor pico es HU11. En todo el archivo, la muestra más alta es **15.2 %** cerca del segundo 52, al salir del detalle de coleccionista y volver hacia el catálogo, entre HU06 y HU08. No se atribuyen a métodos concretos: la exportación es Live View y no incluye System Trace ni traza de métodos.

Los picos de **HU08** y **HU11** cubren el flujo completo de cada formulario, incluida la segunda apertura de la hoja. En HU08 el 12.6 % ocurre al abrir el álbum; durante las dos hojas las muestras llegan a 10.8 % y 10.5 %. En HU11 el 14.0 % ocurre al cerrar el primer intento de asociación.


**Dispositivo 3:** [Análisis de CPU y tiempo.]  


**Comparación entre dispositivos:** [Pendiente.]

### 5.4. Análisis de ANRs y estabilidad

En los registros examinados **no se identificaron ANRs ni cierres fatales de Vinilos correspondientes a los escenarios evaluados**. Se encontraron, no obstante, advertencias y fallos no fatales que conviene investigar:

| HU | Hallazgo de Logcat | Interpretación / límite |
|---|---|---|
| HU01 | `MainActivity onStart took 142ms` y latencia del Looper de 619 ms (18:52:35) | Advertencias del **arranque**, no tiempo E2E del catálogo ni ANR. |
| HU03 | `Slow handle traversal` (19:05:23) | Indicio de trabajo lento de interfaz; requiere análisis adicional para atribuir causa. |
| HU06 | En el archivo hay tres `Slow handle traversal` a las 19:09:05–19:09:07 | Se registraron antes de la captura final; **no se ha probado que pertenezcan al instante exacto de apertura del detalle**. |
| HU08 | Dos `Slow handle traversal` (19:14:06 y 19:14:23); Glide no pudo cargar un recurso remoto (19:14:19) | Posible lentitud visual y fallo de imagen; ninguno confirma fallo del guardado de canción. |
| HU11 | `Slow handle traversal` (19:17:50), Glide falló al cargar una imagen (19:17:47) y advertencia `UntaggedSocketViolation` (19:17:46) | Posibles mejoras de UI, gestión de errores gráficos y etiquetado de tráfico. **El POST de asociación sí respondió HTTP 200.** |

**Limitación:** las exportaciones de Logcat incluían registros históricos del sistema. Los mensajes se examinaron por timestamp y asociación con Vinilos, sin asumir que todos los errores del dispositivo fueran defectos de la aplicación. La ausencia de mensajes ANR no sustituye un análisis del hilo principal con System Trace.

## 6. Evidencias del perfilamiento

 
Dispositivo 1: 

### 6.1. Dispositivo 1 – Xiaomi Redmi Note 13 Pro (4G)
 
**Android:** 15 (API 35)  
**Modelo:** 23117RA68G

#### HU01 – Catálogo de álbumes
 
<img width="70%" alt="Captura de pantalla 2026-11-08 185313" src="https://github.com/user-attachments/assets/91706fef-010b-4e44-b3a1-29e168cf83b4" />

**Observación:** pico de memoria de 198 MB; aumento de CPU transitorio (≈ 40%, lectura visual); advertencias de inicio de `MainActivity` sin ANR identificado.

#### HU03 – Listado de artistas

 
<img width="70%"  alt="Captura de pantalla 2026-11-08 190543" src="https://github.com/user-attachments/assets/96c80abc-110d-41e7-a351-3f87347f2147" />

**Observación:** memoria descendente durante la prueba, de ≈ 188 MB a 157.3 MB; CPU transitoria de ≈ 30%; una advertencia de interfaz.

#### HU06 – Detalle de coleccionista

<img width="70%" alt="Captura de pantalla 2026-11-08 191154" src="https://github.com/user-attachments/assets/3625cd92-93dd-44a7-8091-f905ab366a9d" />

**Observación:** memoria máxima observada ≈ 170 MB y descenso posterior; CPU ≈ 20%; advertencias históricas de interfaz no atribuibles con certeza al evento perfilado.

#### HU08 – Asociar canción

<img width="70%"  alt="Captura de pantalla 2026-11-08 191455" src="https://github.com/user-attachments/assets/707c3255-5cd9-4621-be5c-31949436ea0f" />

**Observación:** memoria ≈ 200 MB y CPU ≈ 25%; avisos de procesamiento de interfaz lento y error de carga de imagen. Tiempo E2E del guardado pendiente.

#### HU11 – Agregar álbum a coleccionista

<img width="70%" alt="Captura de pantalla 2026-11-08 191805" src="https://github.com/user-attachments/assets/7c8d73b5-62db-474c-899f-d652c1bc9094" />

**Observación:** memoria ≈ 205–210 MB; CPU ≈ 20%; POST de asociación HTTP 200 en 384 ms; advertencias de Glide, interfaz y StrictMode.

### 6.2. Dispositivo 2 – **Samsung Galaxy S24 Ultra**
 
**Android/API:** 17 / 37  
**Modelo:** SM-S928B
**Fecha y versión de Vinilos:**  13/11/2026, `develop-bo` / `61535e6`

Cada captura muestra las dos repeticiones de la HU. Los valores de las observaciones se calcularon desde las exportaciones originales, no desde el valor final de la cabecera.

#### HU01 – Catálogo de álbumes
 
<img width="70%" alt="image" src="https://github.com/user-attachments/assets/0b11b428-fcf9-4c64-a78b-bdd4b350a67b" />
**Observación:** en la visita sostenida al catálogo (entra hacia el segundo 4.8 y sale hacia el 14.9), la memoria pasa de **329.0 MB** en el cambio de pantalla a **345.6 MB** cerca del segundo 5.1 y se mantiene en ese valor mientras el listado sigue visible. En el máximo, Graphics aporta **207.1 MB**, Native **63.9 MB** y Java **22.7 MB**. La CPU App llega a **10.2 %** en la entrada al catálogo y baja enseguida. Hubo una pasada anterior de unos 2.5 s, con máximo de 319.9 MB; no entra en esta lectura. Sin ANR identificable en el archivo.

#### HU03 – Listado de artistas

<img width="70%" alt="image" src="https://github.com/user-attachments/assets/e721f55a-ba3e-4626-97c4-531597c5b764" />

**Observación:** al pulsar Artistas la memoria está en **440.1 MB** (Graphics **263.2 MB**, Native **96.1 MB**, Java **28.8 MB**), arrastrada de las pantallas previas de la misma sesión. Ya con el listado de artistas en pantalla, el total baja a **370.7 MB** y cierra en **368.5 MB**. En ese tramo estable, Java queda en **19.6 MB** y Native en **46.7 MB**; Graphics sigue en **252.2 MB**. La CPU App marca **13.2 %** en la transición y después permanece baja. Una visita previa de cerca de 1 s llegó a 384.5 MB y no se mezcla con este máximo. Sin ANR identificable en el archivo.

#### HU06 – Detalle de coleccionista
 
<img width="70%" alt="image" src="https://github.com/user-attachments/assets/c7f8454a-1c71-4545-b7aa-465ea9eb0223" />

**Observación:** en la visita larga al detalle (entra hacia el segundo 38.7 y sale hacia el 51.2), la memoria sube de **427.6 MB** a **438.9 MB** cerca del segundo 39.6 y se queda junto a **434.9 MB** hasta salir. En el máximo, Graphics aporta **263.8 MB**, Native **93.6 MB** y Java **29.1 MB**. La CPU App llega a **11.0 %** al abrir el detalle. Una apertura anterior, de unos 2 s, tuvo máximo de 393.5 MB y no entra en esta lectura. Sin ANR identificable en el archivo.

#### HU08 – Asociar canción

<img width="70%" alt="image" src="https://github.com/user-attachments/assets/334e5c31-ffa1-4839-9ed7-20364e9d8172" />

**Observación:** el detalle del álbum permanece desde el segundo 55.4 hasta el 94.9 y la hoja de agregar canción se abre dos veces. El máximo del escenario es **540.8 MB** cerca del segundo 61, durante la primera hoja: Graphics **387.8 MB**, Native **74.7 MB** y Java **23.5 MB**. Al cerrar esa hoja el total baja hasta **350.0 MB**. La segunda hoja sube hasta **452.4 MB** y, al salir del detalle, la memoria queda en **378.1 MB**. La CPU App marca **12.6 %** al abrir el álbum; durante las hojas el pico de esa serie queda en 10.8 % y 10.5 %. El archivo no trae el resultado del guardado ni tiempo E2E. Sin ANR identificable en el archivo.

#### HU11 – Agregar álbum a coleccionista
<img width="70%" alt="image" src="https://github.com/user-attachments/assets/54b24490-2c8c-4e8f-8518-d1da5ece99a8" />

**Observación:** en la misma grabación el flujo de asociar álbum se recorre dos veces. En la primera hoja el total pasa de **413.1 MB** a un máximo de **537.2 MB** cerca del segundo 105.5 (Graphics **392.2 MB**, Native **65.8 MB**, Java **24.4 MB**). La CPU App llega a **14.0 %** al cerrar ese intento. La segunda hoja alcanza **508.3 MB** y, al cerrarla, el total vuelve a **424.5 MB**. El archivo no contiene la petición HTTP ni el tiempo E2E de la asociación. Sin ANR identificable en el archivo.

### 6.3. Dispositivo 3 – HUAWEI P20
 
**Android/API:** 10 / API 29
**Fecha y versión de Vinilos:**  13/11/2026, `develop-bo` / `61535e6`

Cada captura muestra las tres repeticiones de la HU. Los valores de las observaciones se calcularon desde las exportaciones originales, no desde el valor final de la cabecera.

#### HU01 – Catálogo de álbumes

<img width="70%" alt="live-telemetry-tres-repeticiones" src="https://github.com/user-attachments/assets/9a4ce28e-5527-4239-ac54-d770d9d03be0" />

**Observación:** memoria máxima 186.3 MB y CPU App máxima 27.4 % como medianas de tres máximos. Se conserva el rango en la tabla de resultados.

#### HU03 – Listado de artistas

<img width="70%" alt="live-telemetry-tres-repeticiones" src="https://github.com/user-attachments/assets/1da2d608-574a-4dbe-8f4b-94822af7c890" />

**Observación:** memoria máxima 176.8 MB y CPU App máxima 21.7 % como medianas de tres máximos. Se conserva el rango en la tabla de resultados.

#### HU06 – Detalle de coleccionista

<img width="70%" alt="live-telemetry-tres-repeticiones" src="https://github.com/user-attachments/assets/b578716d-7e22-46d9-a9bb-572bea459484" />

**Observación:** memoria máxima 165.1 MB y CPU App máxima 27.3 % como medianas de tres máximos. Se conserva el rango en la tabla de resultados.

#### HU08 – Asociar canción

<img width="70%" alt="live-telemetry-tres-repeticiones" src="https://github.com/user-attachments/assets/324acbcf-dee3-4b01-a3d2-a01c5d8adf56" />

**Observación:** memoria máxima 183.6 MB y CPU App máxima 23.2 % como medianas de tres máximos. Se conserva el rango en la tabla de resultados.

#### HU11 – Agregar álbum a coleccionista

<img width="70%"  alt="live-telemetry-tres-repeticiones" src="https://github.com/user-attachments/assets/1db243b5-e455-45bc-99c9-ee3bafb11635" />

**Observación:** memoria máxima 200.1 MB y CPU App máxima 25.0 % como medianas de tres máximos. Se conserva el rango en la tabla de resultados.


## 7. Optimizaciones y mejoras de desempeño

**Estado:** se han identificado oportunidades de mejora, pero no se proporcionó evidencia de PRs o código que permita afirmar que estas optimizaciones ya están implementadas. El equipo debe completar la columna de implementación con cambios reales.

| HU | Problema u oportunidad observada | Optimización propuesta / implementada | Evidencia PR / código | Estado |
|---|---|---|---|---|
| HU01 | Memoria gráfica elevada durante carga de álbumes | Revisar escalado, caché y carga eficiente de imágenes | [Enlace] | Pendiente de validar |
| HU03 / HU06 | Advertencias de interfaz `Slow handle traversal` | Revisar trabajo en hilo principal y renderizado | [Enlace] | Pendiente de validar |
| HU08 / HU11 | Fallos de imagen remota con Glide | Manejo de errores, placeholders y límites de tamaño de imagen | [Enlace] | Pendiente de validar |
| HU11 | `UntaggedSocketViolation` | Revisar etiquetado del tráfico de red / política StrictMode | [Enlace] | Pendiente de validar |
| [HU] | [Otra micro-optimización basada en Android Lint] | [Detalle] | [Enlace] | [Estado] |

### 7.1. Gestión de memoria

**Observación:** la memoria presenta picos y reducciones al ejecutar las HU. El perfilamiento no es suficiente para demostrar ausencia de fugas.

**Implementaciones del equipo:** [Documentar manejo de imágenes y caché, referencias a vistas, liberación de recursos, ciclo de vida y enlaces a commits/PRs. No afirmar optimizaciones no verificadas.]

### 7.2. Prevención de ANRs

**Observación:** no se encontraron ANRs correspondientes a los escenarios revisados, pero sí advertencias de interfaz lenta.

**Implementaciones del equipo:** [Indicar uso comprobado de corrutinas, `Dispatchers.IO`, procesamiento fuera del hilo principal y control de solicitudes a red, con rutas de código o PRs.]

### 7.3. Impacto de las optimizaciones

[Si existen mediciones antes y después, registrar resultados y dispositivo. Si no, indicar «No se realizó una medición pre/post de optimizaciones; no es posible cuantificar su impacto».]

## 8. Problemas identificados

Estos hallazgos requieren **comprobación funcional** antes de clasificarlos como defectos confirmados:

| Hallazgo | Dispositivo / HU | Issue GitHub | Estado |
|---|---|---|---|
| Glide no pudo cargar recurso de imagen remota (19:14:19) | Redmi Note 13 Pro / HU08 | [Crear si se reproduce en UI] | Por verificar |
| Glide no pudo cargar recurso de imagen remota (19:17:47) | Redmi Note 13 Pro / HU11 | [Crear si se reproduce en UI] | Por verificar |
| Advertencias `Slow handle traversal` | Redmi Note 13 Pro / HU03, HU06 (asociación temporal sin confirmar), HU08, HU11 | [Agregar issue de rendimiento si procede] | En investigación |
| Advertencia de tráfico `UntaggedSocketViolation` | Redmi Note 13 Pro / HU11 | [Agregar issue] | Por revisar |
| Advertencias de sockets sin etiqueta | Huawei P20 / varias HU | No creado | Revisar trazas antes de atribuir causa |
| Fallos de imágenes de Glide | Huawei P20 / varias HU | No creado | Comprobar recurso y efecto visual |
| Autocorrección en búsqueda | Huawei P20 / piloto HU11 | No creado | Resuelto para el procedimiento usando búsqueda numérica; intento excluido |
| Riesgo de colisión de IDs de álbum al crear nuevos registros | Backend local / preparación | No creado | Se reutilizaron álbumes existentes; no se modificó la secuencia |

El código de respuesta **HTTP 200** en HU11 aporta evidencia de petición exitosa, pero no valida por sí solo todos los cambios visuales de la asociación en la interfaz.

## 9. Conclusiones

### 9.1. Comportamiento general

En el primer dispositivo físico se completó una ejecución exploratoria de cada HU con Live Telemetry y Logcat. Se observaron **picos transitorios de CPU**, fluctuaciones de memoria y advertencias no fatales de renderizado y carga de imágenes. Entre las historias evaluadas, **HU11 registró el mayor consumo máximo estimado de memoria (≈ 205–210 MB)**. La aplicación no presentó ANRs identificables en los fragmentos de evidencia revisados.

### 9.2. Diferencias entre dispositivos

**Pendiente:** aún no existen resultados del dispositivo 2 y del dispositivo 3. No es válido extraer conclusiones sobre fragmentación o diferencias entre procesadores y memoria hasta contar con las mismas HU evaluadas en los tres teléfonos.

### 9.3. Estabilidad y optimizaciones

Los registros ofrecen indicios de oportunidades de mejora, principalmente en el **renderizado de UI**, el **manejo de fallos al cargar imágenes** y la configuración de **tráfico de red**. Falta vincular estas observaciones con PRs, micro-optimizaciones y prácticas reales del proyecto. Una prueba sin ANR no sustituye la verificación de corrutinas/hilos ni una traza del hilo principal.

### 9.4. Conclusión final

El primer perfilamiento físico aporta una **línea base exploratoria** de consumo de CPU y memoria para las cinco historias y documenta los hallazgos de Logcat. Para cerrar el reporte se deben incorporar los resultados de **dos dispositivos físicos adicionales**, verificar versión de APK y RAM del primer equipo, enlazar los artefactos originales y documentar las optimizaciones efectivamente aplicadas. Los **tiempos de respuesta E2E** siguen pendientes; en HU11 se dispone únicamente de un tiempo HTTP de 384 ms.
