# Reporte de perfilamiento de desempeño: Sprint 2

**Antes y después de las optimizaciones · Vinilos (MobileVynils)**

## Tabla de contenidos

- [1. Objetivo](#1-objetivo)
- [2. Historias de usuario evaluadas](#2-historias-de-usuario-evaluadas)
- [3. Entorno de pruebas](#3-entorno-de-pruebas)
   - [3.1. Dispositivos utilizados](#31-dispositivos-utilizados)
   - [3.2. Herramientas utilizadas](#32-herramientas-utilizadas)
- [4. Metodología de perfilamiento](#4-metodología-de-perfilamiento)
   - [4.1. Versiones comparadas](#41-versiones-comparadas)
   - [4.2. Condiciones de ejecución](#42-condiciones-de-ejecución)
   - [4.3. Criterio de medición](#43-criterio-de-medición)
   - [4.4. Comparabilidad y limitaciones](#44-comparabilidad-y-limitaciones)
- [5. Resultados del perfilamiento](#5-resultados-del-perfilamiento)
   - [5.1. Resultados consolidados antes y después](#51-resultados-consolidados-antes-y-después)
   - [5.2. Análisis de consumo de memoria](#52-análisis-de-consumo-de-memoria)
   - [5.3. Análisis de CPU y tiempos de respuesta](#53-análisis-de-cpu-y-tiempos-de-respuesta)
   - [5.4. Comparación entre dispositivos (fragmentación)](#54-comparación-entre-dispositivos-fragmentación)
   - [5.5. Análisis de ANRs y estabilidad](#55-análisis-de-anrs-y-estabilidad)
- [6. Optimizaciones implementadas](#6-optimizaciones-implementadas)
   - [6.1. Gestión de memoria](#61-gestión-de-memoria)
   - [6.2. Prevención de ANRs](#62-prevención-de-anrs)
   - [6.3. Impacto de las optimizaciones](#63-impacto-de-las-optimizaciones)
- [7. Problemas identificados](#7-problemas-identificados)
- [8. Conclusiones](#8-conclusiones)
   - [8.1. Estabilidad](#81-estabilidad)
   - [8.2. Efecto de las optimizaciones](#82-efecto-de-las-optimizaciones)
   - [8.3. Diferencias entre dispositivos](#83-diferencias-entre-dispositivos)
   - [8.4. Trabajo siguiente](#84-trabajo-siguiente)
- [9. Evidencias del perfilamiento](#9-evidencias-del-perfilamiento)
   - [9.1. Antes de optimizar](#91-antes-de-optimizar)
   - [9.2. Después de optimizar](#92-después-de-optimizar)

## 1. Objetivo

Evaluar el desempeño de Vinilos durante cinco historias de usuario de los sprints 1 y 2. Se observaron el **consumo de memoria**, la **utilización de CPU**, los **tiempos de respuesta disponibles** y la presencia de **errores o indicios de ANR**. El objetivo fue doble:

1. Comparar el comportamiento en tres teléfonos con hardware y versiones de Android distintas (fragmentación).
2. Comparar cada teléfono consigo mismo antes y después de aplicar las optimizaciones de memoria, de ANRs y las micro-optimizaciones.

**Alcance:** cinco historias de usuario (HU01, HU03, HU06, HU08 y HU11), tres teléfonos Android físicos y dos versiones de la aplicación. La versión previa es el commit `61535e6` de la rama `develop-bo`. La versión optimizada es la rama `develop`, medida en el Huawei P20 con el commit `f327ed2`.

## 2. Historias de usuario evaluadas

Estas son las cinco historias de usuario que se perfilaron y sobre las que se aplicaron las optimizaciones (micro-optimizaciones, buenas prácticas de memoria y prevención de ANRs). La tabla describe el recorrido de cada historia: desde qué pantalla se parte, qué acción se realiza y en qué pantalla termina. Esos pasos se repitieron igual en los tres dispositivos, para que las mediciones fueran comparables entre sí.

| ID | Historia de usuario | Inicio del escenario | Acción realizada | Fin del escenario |
|---|---|---|---|---|
| **HU01** | Catálogo de álbumes | Pantalla de selección de rol | Elegir Visitante o Coleccionista | Catálogo de álbumes cargado |
| **HU03** | Listado de artistas | Catálogo de álbumes cargado | Pulsar **Artistas** | Listado de artistas cargado |
| **HU06** | Detalle de coleccionista | Listado de coleccionistas cargado | Seleccionar un coleccionista | Detalle completo del coleccionista visible |
| **HU08** | Asociar canción | Detalle del álbum cargado | Pulsar **Agregar canción**, escribir nombre y duración, y guardar | Confirmación del guardado |
| **HU11** | Agregar álbum a coleccionista | Detalle de un coleccionista cargado | Elegir **Agregar álbum**, seleccionar álbum, ingresar precio y estado, y confirmar | Confirmación de la asociación |

Las mediciones de CPU y memoria de HU08 y HU11 cubren **todo el flujo del formulario**, incluida la escritura. No miden solamente el intervalo Guardar → confirmación.

## 3. Entorno de pruebas

En esta sección se describen los teléfonos y las herramientas con los que se hicieron las mediciones.

### 3.1. Dispositivos utilizados

Se utilizaron tres dispositivos físicos, no emuladores. Se eligieron teléfonos de distinta gama, fabricante y versión de Android, para ver cómo se comporta la app en entornos diferentes:

| Característica | Dispositivo 1 | Dispositivo 2 | Dispositivo 3 |
|---|---|---|---|
| Marca y modelo | **Xiaomi Redmi Note 13 Pro (4G)** | **Samsung Galaxy S24 Ultra** | **HUAWEI P20** |
| Identificador del modelo | 23117RA68G | SM-S928B | EML-L09 |
| Versión de Android | **Android 15 (API 35)** | **Android 17 (API 37)** | **Android 10 (API 29)** |
| Memoria RAM | 8 GB | 12 GB | 4 GB |
| Procesador | MediaTek Helio G99-Ultra (8 núcleos) | Qualcomm Snapdragon 8 Gen 3 (8 núcleos) | Kirin 970 (8 núcleos) |
| Resolución de pantalla | 1080 × 2400 | 1440 × 3120 (600 dpi) | 1080 × 2244 (densidad 480, override 408) |
| Gama | Media | Alta | Media-baja (2018) |
| Equipo físico | Sí | Sí | Sí |

Los tres teléfonos cubren **tres generaciones de Android** (10, 15 y 17), **tres fabricantes de chip** (MediaTek, Qualcomm y HiSilicon) y **tres tamaños de RAM** (4, 8 y 12 GB). Esa variedad es la que permite observar el efecto de la fragmentación.

### 3.2. Herramientas utilizadas

Las herramientas utilizadas fueron las siguientes. Para cada una se indica para qué se usó en estas pruebas:

| Herramienta | Uso en estas pruebas |
|---|---|
| Android Studio → **View Live Telemetry** | CPU (serie `App`) y memoria Total del proceso, con su desglose por categoría (Java, Native, Graphics, Stack, Code, Others). Exportación `.asdb` y capturas. |
| **Logcat** / `adb logcat` | Advertencias de rendimiento, errores, posibles ANRs y peticiones HTTP de OkHttp. En el P20 también marcadores START–END por recorrido. |
| Lectura de las exportaciones `.asdb` | En el S24 Ultra y el P20 los valores se extrajeron de la exportación (series `CPU_USAGE` y `MEMORY_USAGE`), no de la lectura visual. |
| Lecturas del backend | En el P20 se verificó en el backend que las canciones y asociaciones quedaran creadas. |
| System Trace / Heap Dump | **No ejecutados.** Se recomiendan como siguiente paso (ver § 8). |

## 4. Metodología de perfilamiento

La metodología fue la misma para las dos versiones de la app: instalar la versión en cada teléfono, recorrer las cinco historias de usuario con Live Telemetry grabando, y registrar el máximo de memoria y de CPU de cada historia junto con los avisos de Logcat. Después se compararon los valores de antes y de después en el mismo teléfono. En esta sección se detallan las versiones comparadas, las condiciones de ejecución, cómo se tomó cada medida y qué limita la comparación.

### 4.1. Versiones comparadas

Esta tabla indica qué versión de la app se midió antes y después de optimizar en cada teléfono, y cuántas veces se repitió cada historia:

| Dispositivo | Versión antes de optimizar | Versión después de optimizar | Repeticiones por HU |
|---|---|---|---|
| 1 – Redmi Note 13 Pro |  `develop-bo` · `61535e6` (13/11/2026)| Rama y commit no registrados | 1 antes · 1 después |
| 2 – Galaxy S24 Ultra | `develop-bo` · `61535e6` (`profile-bo.asdb`, 14/11/2026 12:22) | `develop` con optimizaciones (`profile-ao.asdb`, 14/11/2026 15:43). La exportación no guarda el commit. | 1 sesión antes · 1 sesión después (varias pasadas por HU) |
| 3 – Huawei P20 | `develop-bo` · `61535e6` (13/11/2026) | `develop` · `f327ed2` (14/11/2026) | 3 antes · 3 después |

En todos los casos se usó un APK **debuggable** perfilado con Live Telemetry. En el P20 se verificó el SHA-256 del APK instalado (`fb7aeaf4…a1b1a1`) y se usó el mismo archivo en las cinco historias.

### 4.2. Condiciones de ejecución

Estas son las condiciones en las que se corrió la app en cada teléfono: cómo se conectó al backend, en qué estado estaba el proceso y qué datos se usaron:

| Condición | Dispositivo 1 | Dispositivo 2 | Dispositivo 3 |
|---|---|---|---|
| Conexión | Wi-Fi | Backend local por USB (`adb reverse tcp:3000 tcp:3000`) | Backend local por USB (`adb reverse tcp:3000 tcp:3000`) |
| Estado del proceso | El proceso se conservó entre historias | **Antes:** la grabación se enganchó a un proceso ya en marcha (caliente). **Después:** la grabación incluye el arranque en frío. En ambas el proceso siguió vivo entre historias. | Instalación limpia y una entrada al catálogo como calentamiento. Después se conservaron proceso y cachés, sin GC manual. |
| Datos de prueba | HU11: coleccionista 101 antes y coleccionista 100 después; álbum 103 | No registrados | Coleccionista Manolo Bellon (HU06); álbumes de prueba inicialmente vacíos (HU08); coleccionistas de prueba inicialmente vacíos, precio 150 y estado Active (HU11) |

### 4.3. Criterio de medición

Para que los valores significaran lo mismo en todos los casos, cada métrica se tomó así:

- **Memoria máxima (MB):** valor **Total** del gráfico `MEMORY` de Live Telemetry (Java + Native + Graphics + Stack + Code + Others).
- **CPU máxima (%):** máximo de la serie verde **App** de `LIVE_CPU`, sin sumar Others. Es la fracción del tiempo de CPU disponible en los 8 núcleos, no la carga de un solo núcleo.
- **Cómo se obtuvo cada valor:**
  - Redmi: **estimación visual** sobre la gráfica (se marca con ≈).
  - S24 Ultra: valor exacto de la exportación; si la historia se recorrió varias veces, se toma el mayor máximo.
  - P20: **mediana de los máximos de tres repeticiones**, con el rango mínimo–máximo, en ventanas alineadas con los eventos táctiles (5 s para HU01, HU03 y HU06; 18 s para HU08; 23 s para HU11).
- **Tiempo de respuesta E2E (ms):** desde la acción del usuario hasta que la pantalla carga o confirma. **No se midió** en ningún dispositivo.
- **Tiempo HTTP (ms):** solo cuando aparece en los registros de OkHttp en Logcat. **No equivale** al tiempo E2E.
- **ANR y estabilidad:** eventos observados en pantalla o en Logcat dentro del intervalo examinado. "No identificado" no asegura su ausencia en otras ejecuciones.

### 4.4. Comparabilidad y limitaciones

Estas condiciones limitan lo que se puede concluir y deben tenerse en cuenta al leer los resultados:

1. **Procedimientos distintos por dispositivo.** El Redmi usa una sola ejecución con lectura visual, el S24 Ultra una sesión continua con valores exportados y el P20 la mediana de tres repeticiones. Por eso **la comparación entre dispositivos es cualitativa**. La comparación antes/después, en cambio, se hace siempre en el mismo teléfono y con el mismo método.
2. **Estado previo del proceso.** El proceso no se reinició entre historias. Cada escenario parte con la memoria de las pantallas anteriores, de modo que el máximo de una historia puede incluir recursos de la anterior.
3. **S24 Ultra, CPU.** La grabación previa parte de un proceso caliente; la posterior, de un arranque en frío. La primera carga del catálogo después del arranque (28.7 %) no es comparable con el 10.2 % anterior.
4. **Datos de prueba no idénticos.** Por ejemplo, en el Redmi HU11 usó el coleccionista 101 antes y el 100 después; en el P20, HU08 y HU11 usaron registros equivalentes pero distintos.
5. **Varios cambios acumulados.** La comparación mide dos versiones de la app, no el efecto aislado de cada optimización.
6. **Build debuggable bajo Profiler.** Los valores absolutos son más altos que en una build de release.
7. **Cobertura de versiones.** Los dispositivos físicos cubren Android 10 a 17. Las versiones desde Android 5 (L) hasta la 9 no se perfilaron en dispositivo físico.

## 5. Resultados del perfilamiento

En esta sección se presentan los resultados obtenidos. Primero se muestra una tabla con todas las mediciones y tres gráficas que las resumen. Después se analizan por separado la memoria, la CPU, la comparación entre teléfonos y la estabilidad.

### 5.1. Resultados consolidados antes y después

La siguiente tabla reúne todas las mediciones. Cada fila es una historia de usuario en un teléfono. Para cada una se muestra la memoria máxima y el pico de CPU antes y después de optimizar, y la columna **Δ** indica cuánto cambió en porcentaje: un valor negativo significa que bajó (mejoró) y uno positivo que subió.

| Dispositivo | HU | Memoria antes (MB) | Memoria después (MB) | Δ memoria | CPU App antes (%) | CPU App después (%) | Δ CPU | ANR |
|---|---|---:|---:|---:|---:|---:|---:|---|
| **1 – Redmi Note 13 Pro** | HU01 | ≈ 198 | ≈ 212 | +7.1 % | ≈ 40 | ≈ 27 | −32.5 % | No identificado |
| | HU03 | ≈ 188 | ≈ 207 | +10.1 % | ≈ 30 | ≈ 18 | −40.0 % | No identificado |
| | HU06 | ≈ 170 | ≈ 212 | +24.7 % | ≈ 20 | ≈ 18 | −10.0 % | No identificado |
| | HU08 | ≈ 200 | ≈ 320 | +60.0 % | ≈ 25 | ≈ 20 | −20.0 % | No identificado |
| | HU11 | ≈ 205–210 | ≈ 320 | +52 % a +56 % | ≈ 20 | ≈ 17 | −15.0 % | No identificado |
| **2 – Galaxy S24 Ultra** | HU01 | 345.6 | 317.3 | −8.2 % | 10.2 | 28.7\* (9.6) | no comparable\* | No identificado |
| | HU03 | 440.1 | 394.7 | −10.3 % | 13.2 | 18.3\* (13.0) | no comparable\* | No identificado |
| | HU06 | 438.9 | 367.5 | −16.3 % | 11.0 | 13.2\* (8.7) | no comparable\* | No identificado |
| | HU08 | 540.8 | 503.2 | −7.0 % | 12.6 | 15.2\* (10.1) | no comparable\* | No identificado |
| | HU11 | 537.2 | 493.2 | −8.2 % | 14.0 | 15.8\* (10.3) | no comparable\* | No identificado |
| **3 – Huawei P20** | HU01 | 186.3 (181.4–191.9) | 182.0 (177.2–203.6) | −2.3 % | 27.4 (24.1–28.4) | 25.9 (24.7–33.5) | −5.3 % | No identificado |
| | HU03 | 176.8 (168.1–191.9) | 178.1 (176.0–181.7) | +0.7 % | 21.7 (19.0–23.0) | 21.2 (18.5–25.6) | −1.9 % | No identificado |
| | HU06 | 165.1 (152.8–174.6) | 158.3 (151.0–166.3) | −4.1 % | 27.3 (22.1–27.5) | 19.7 (17.4–22.8) | −27.7 % | No identificado |
| | HU08 | 183.6 (183.5–189.4) | 190.2 (183.5–195.6) | +3.6 % | 23.2 (17.8–25.2) | 20.1 (17.6–22.6) | −13.2 % | No identificado |
| | HU11 | 200.1 (188.9–201.0) | 194.1 (191.8–203.9) | −3.0 % | 25.0 (21.6–27.0) | 24.7 (21.6–26.8) | −1.3 % | No identificado |

\* S24 Ultra: el primer valor es la primera pasada después del arranque en frío; entre paréntesis está la pasada siguiente, con el proceso ya caliente, que es la más parecida a la grabación previa. En el P20 los valores son medianas de tres máximos, con el rango entre paréntesis. El tiempo E2E no se midió en ningún dispositivo. 

<img width="100%" alt="Memoria máxima antes y después por HU y dispositivo" src="https://github.com/user-attachments/assets/4d4093f1-05a5-48b8-975a-6ba883a1d6b1" />

*Gráfica 1. Memoria máxima por historia, antes y después. Las tres gráficas comparten el eje vertical para que se vean las diferencias entre dispositivos.*

<img width="100%" alt="Pico de CPU antes y después por HU y dispositivo" src="https://github.com/user-attachments/assets/bfc8bc85-a85f-4b90-a529-1bd83517a68d" /> 

*Gráfica 2. Pico de CPU de la app por historia, antes y después. En el S24 Ultra el círculo blanco marca la pasada siguiente, con el proceso ya caliente.*

<img width="90%" alt="Cambio relativo de memoria y CPU por HU y dispositivo" src="https://github.com/user-attachments/assets/c3e05bcb-c23b-43dd-8b8c-7a8cacede29c" />

*Gráfica 3. Cambio relativo después de optimizar. Azul indica que el valor bajó y rojo que subió.*

### 5.2. Análisis de consumo de memoria

En esta parte se explica cómo cambió la memoria en cada teléfono y qué la explica. La memoria se analiza con el valor Total del Profiler y su desglose por categoría (Java, Native, Graphics, etc.), porque permite ver qué parte de la app ocupa más.

**Dispositivo 1: Redmi Note 13 Pro.** La memoria máxima **subió en las cinco historias**:

- **HU01, HU03 y HU06:** subidas moderadas, de ≈ 198 / 188 / 170 MB a ≈ 212 / 207 / 212 MB.
- **HU08 y HU11:** subidas grandes, de ≈ 200 y ≈ 205–210 MB a ≈ 320 MB en ambas. En los dos casos el pico es **temporal**: coincide con la apertura del formulario, lo impulsa la categoría Graphics y después la memoria baja a 237 MB (HU08) y 247 MB (HU11). No se observó crecimiento continuo al final de las grabaciones.

Hay un factor de contexto que no explica todo el aumento: la sesión posterior arrancó con más memoria acumulada. Las memorias iniciales fueron ≈ 125, 205, 200, 225 y 245–250 MB, frente a ≈ 100, ≈ 188 y ≈ 151 MB al inicio de HU01, HU03 y HU06 en las grabaciones previas (en HU08 y HU11 no se registró el valor inicial). En el punto inspeccionado, Graphics vale 70–101 MB y Java solo 20–26 MB.

Como se trata de una sola ejecución con lectura visual, el resultado **no prueba una fuga ni la descarta**. Es el hallazgo principal pendiente de investigar con Heap Dump (ver § 8).

**Dispositivo 2: Galaxy S24 Ultra.** La memoria máxima **bajó en las cinco historias**: −28.3 MB (HU01), −45.4 MB (HU03), −71.4 MB (HU06), −37.6 MB (HU08) y −44.0 MB (HU11).

- **Graphics** es la categoría dominante: de 197 a 364 MB en los picos de la versión optimizada.
- La reducción sale de **Graphics y Native**. En HU01, HU03 y HU06 Native aporta incluso más que Graphics (por ejemplo, en HU03 baja de 96.1 a 69.0 MB).
- **Java** se mantiene en la misma banda en ambas versiones, con picos de 20.9–28.5 MB.
- HU08 y HU11 siguen siendo los mayores máximos. En ambos, el pico coincide con la hoja del formulario abierta y se libera al cerrarla: la primera hoja de HU08 suelta ≈ 183 MB y la de HU11 ≈ 139 MB, casi todo de Graphics.
- Con la sesión quieta al final, el total se asienta en 386.4 MB, frente a 140.5 MB al arrancar.

<img width="90%" alt="Composición de la memoria en el pico, Galaxy S24 Ultra" src="https://github.com/user-attachments/assets/80b54ed4-ff38-4b98-ac6d-8162fc49c80b" /> 

*Gráfica 4. Galaxy S24 Ultra: composición de la memoria en el punto máximo de cada historia.*

**Dispositivo 3: Huawei P20.** El resultado es **mixto y con cambios pequeños**:

- **Bajan:** HU01 (−2.3 %), HU06 (−4.1 %) y HU11 (−3.0 %).
- **Suben:** HU03 (+0.7 %) y HU08 (+3.6 %).
- Los rangos de las tres repeticiones se solapan en todas las historias, así que ninguna diferencia es concluyente.
- En HU01 la mediana baja, pero el peor caso sube (de 191.9 a 203.6 MB).
- En HU08, dos intentos piloto interrumpidos (excluidos del cálculo) pudieron dejar memoria y caché ocupadas antes de las repeticiones válidas.

**Síntesis.** En los tres teléfonos el consumo lo explican las **imágenes y los buffers gráficos**, no el heap Java. Eso concuerda con que las optimizaciones de memoria se enfocaran en Glide (RequestManager ligado al Fragment, liberación al reciclar filas) y en evitar asignaciones al dibujar. El efecto medido fue claro en el S24 Ultra, nulo o marginal en el P20 y contrario en el Redmi.

### 5.3. Análisis de CPU y tiempos de respuesta

En esta parte se compara el pico de CPU de la app antes y después de optimizar, y se reportan los tiempos de red que quedaron registrados.

**Dispositivo 1: Redmi Note 13 Pro.** El pico de CPU **bajó en las cinco historias**: de ≈ 40 a 27 % (HU01), de ≈ 30 a 18 % (HU03), de ≈ 20 a 18 % (HU06), de ≈ 25 a 20 % (HU08) y de ≈ 20 a 17 % (HU11). Los picos son transitorios y después la CPU vuelve a valores cercanos a 0–1 %. Las mayores reducciones están en las pantallas de listas (catálogo y artistas), cuyo mapeo de filas se movió fuera del hilo principal.

**Dispositivo 2: Galaxy S24 Ultra.** Los picos son bajos en ambas versiones porque el porcentaje se reparte entre 8 núcleos de alto rendimiento. Con la pantalla quieta, la app queda en ≈ 0.6 %.

- La **primera pasada** de cada historia en la versión optimizada queda por encima del máximo previo. La diferencia grande está en HU01 (28.7 % frente a 10.2 %), que es la primera carga del catálogo con el proceso recién creado.
- En las **pasadas siguientes**, con el proceso ya caliente como en la grabación previa, los valores quedan iguales o por debajo: 9.6 frente a 10.2 % (HU01), 13.0 frente a 13.2 % (HU03), 8.7 frente a 11.0 % (HU06), 10.1 frente a 12.6 % (HU08) y 10.3 frente a 14.0 % (HU11).
- Estas dos grabaciones no permiten afirmar una mejora; solo muestran que no hubo empeoramiento con el proceso en caliente.

**Dispositivo 3: Huawei P20.** Las medianas de CPU **bajaron en las cinco historias**. La mayor reducción está en **HU06**: de 27.3 a 19.7 % (−7.6 puntos, −27.7 % relativo), coherente con la carga del detalle y los álbumes del coleccionista mediante `async(ioDispatcher)` y con el reciclaje de la tira de favoritos. En HU03 y HU11 las diferencias son pequeñas (−1.9 % y −1.3 %). En HU01 la mediana baja, pero el peor caso sube de 28.4 a 33.5 %, así que **no se demostró una mejora del peor caso**.

<img width="90%" alt="Huawei P20: cambio relativo de medianas de CPU y memoria" src="https://github.com/user-attachments/assets/8aedd8fc-c3ee-4135-8474-dd7e1047b28c" /> 

<img width="90%" alt="Huawei P20: medianas y rangos de tres repeticiones antes y después" src="https://github.com/user-attachments/assets/e3c00271-f0bb-41d2-8cd3-56c2f049d357" />
 

*Gráficas 5 y 6. Huawei P20: cambio relativo de las medianas, y medianas con rango de las tres repeticiones. Las barras de rango no son intervalos de confianza.*

**Tiempos de respuesta.** No se midió el tiempo E2E en ningún dispositivo. Los únicos tiempos disponibles son de red, registrados por OkHttp en el Redmi:

| HU | Petición | Antes | Después |
|---|---|---:|---:|
| HU08 | POST asociar canción al álbum 103 | — | 537 ms · HTTP 200 |
| HU11 | POST `/collectors/{id}/albums/{albumId}` | 384 ms · HTTP 200 (coleccionista 101) | 661 ms · HTTP 200 (coleccionista 100) |
| HU11 | GET `/collectors/100/albums` (refresco) | — | 107 ms · HTTP 200 |
| HU11 | GET `/collectors/100` (refresco) | — | 163 ms · HTTP 200 |

El aumento del POST de HU11 (384 → 661 ms) **no se atribuye a las optimizaciones**: cambió el coleccionista usado, y estos tiempos dependen de la red y del servidor. Una reducción del pico de CPU tampoco equivale a que la app sea más rápida para el usuario.

### 5.4. Comparación entre dispositivos (fragmentación)

Aquí se comparan los tres teléfonos entre sí con la versión optimizada, para ver cómo influyen el hardware y la versión de Android en el comportamiento de la app:

| Aspecto | Redmi Note 13 Pro (Android 15) | Galaxy S24 Ultra (Android 17) | Huawei P20 (Android 10) |
|---|---|---|---|
| Rango de memoria máxima (después) | ≈ 207–320 MB | 317–503 MB | 158–194 MB |
| Graphics en el pico (después) | 70–101 MB | 197–364 MB | No desglosado |
| Rango de picos de CPU App (después) | ≈ 17–27 % | 8.7–28.7 % | 19.7–25.9 % |
| ANRs o cierres fatales | Ninguno | Ninguno | Ninguno |

- **Memoria.** El S24 Ultra consume entre 1.5 y 2.7 veces más que los otros dos, y la diferencia está casi toda en Graphics. La explicación más probable es la resolución de pantalla: 1440 × 3120 frente a ≈ 1080 × 2300 en los otros dos, lo que agranda los buffers de dibujo y las imágenes decodificadas. Es una **hipótesis**: estas grabaciones no la aíslan. Por el mismo motivo, el teléfono con menos RAM (P20, 4 GB) es el que menos memoria usa: el consumo depende más de la pantalla y de las imágenes que de la RAM disponible.
- **CPU.** El Snapdragon 8 Gen 3 resuelve el mismo trabajo con una fracción menor del CPU disponible. El Helio G99 y el Kirin 970 muestran picos de 17 a 40 %, siempre transitorios.
- **Estabilidad.** La app funcionó sin ANRs ni cierres en tres versiones de Android (API 29, 35 y 37) y tres fabricantes de chip, tanto antes como después de optimizar.
- Como se explica en § 4.4, la comparación entre dispositivos es **cualitativa**, porque mezcla lectura visual, sesiones continuas y medianas de repeticiones.

### 5.5. Análisis de ANRs y estabilidad

En esta parte se revisa si la app tuvo bloqueos o cierres y qué advertencias aparecieron en Logcat durante las pruebas.

En ninguna ejecución, antes o después, se identificaron **ANRs, cierres fatales ni `OutOfMemoryError`** de Vinilos. Sí aparecen advertencias y fallos no fatales:

| Hallazgo | Antes de optimizar | Después de optimizar | Interpretación |
|---|---|---|---|
| `Slow handle traversal` | Redmi: HU03, HU06, HU08, HU11 | Redmi: HU01, HU03, HU06, HU08, HU11. P20: no apareció en el filtro aplicado. | Trabajo de interfaz lento según HyperOS. Persiste en el Redmi. Requiere System Trace para atribuir la causa. |
| `Slow issue draw commands` / `Slow handle animation` | No reportados | Redmi: HU01, HU03 (draw); HU03, HU11 (animation) | Dibujo y animaciones lentas. Mismo tratamiento que el anterior. |
| Glide no pudo cargar una imagen remota | Redmi: HU08, HU11. P20: varias HU | Redmi: HU06 (HTTP 400 de Wikimedia Commons), HU08 (sin conexión, código −1), HU11 (HTTP 400). P20: 15 / 6 / 6 / 3 / 30 mensajes en HU01 / 03 / 06 / 08 / 11 | Las URL de imágenes del backend fallan. No afecta los guardados, que respondieron HTTP 200. |
| `UntaggedSocketViolation` (StrictMode) | Redmi: HU11. P20: varias HU | Redmi: HU11 (persiste). P20: **0 apariciones** | En el P20 desapareció tras etiquetar el tráfico de OkHttp en `NetworkClient.kt`. En el Redmi persiste: puede venir de sockets que no pasan por OkHttp (por ejemplo, las cargas de Glide) o de una build distinta. Por verificar. |
| `DiskReadViolation` (StrictMode), ≈ 65 ms | No reportada | Redmi: HU11 | Lectura de disco en el hilo principal. Es un riesgo de ANR que conviene corregir. |

Antes de optimizar, el S24 Ultra no tenía Logcat asociado a la exportación; después, tampoco. Por eso sus columnas dicen "no identificado en el archivo".

El MainActivity del Redmi registró, antes de optimizar, `onStart took 142ms` y una latencia del Looper de 619 ms durante el arranque. Son advertencias de arranque, no ANRs.

## 6. Optimizaciones implementadas

En esta sección se listan los cambios de código que se hicieron para mejorar el desempeño, con el archivo donde se hizo cada uno. La columna **Tipo** indica si el cambio busca reducir memoria, evitar ANRs o es una micro-optimización.


| HU | Tipo | Cambio | Archivo |
|---|---|---|---|
| HU01 | ANR | Consulta de existencia de caché y mapeo de filas con `defaultDispatcher`, fuera del hilo principal | `AlbumDao.kt` |
| HU01 / HU03 | ANR · robustez | Mapeo de filas fuera de `Main`; respaldo con el backend ante `SQLiteException` | `AlbumRepositoryImpl.kt` |
| HU03 | Memoria | Reutilización de vistas en el listado de artistas | — |
| HU06 | Memoria · ANR | Reciclaje y vinculación en la tira de favoritos; detalle y álbumes cargados con `async(ioDispatcher)` | `CollectorDetailAdapter.kt` |
| HU08 | Micro-optimización | `RectF` reutilizado en la vista de duración, en lugar de crearlo en cada dibujo | `TrackDurationView.kt` |
| HU11 | ANR · memoria | Filtrado del selector en `Dispatchers.Default` con cancelación de búsquedas anteriores; `RequestManager` de Glide ligado al Fragment, `clear()` al reciclar filas y tamaño fijo de lista | `CollectorAlbumPickerFragment.kt` |
| Transversal | StrictMode | Etiquetado de tráfico (`TrafficStats`) del hilo que crea los sockets de OkHttp | `NetworkClient.kt` |

El detalle de las micro-optimizaciones detectadas con Android Lint está en la página [micro-optimizaciones realizadas](Reporte-de-micro-optimizaciones-realizadas-Sprint-2).

### 6.1. Gestión de memoria

Se aplicaron cuatro prácticas:

- Reutilización de objetos al dibujar (`RectF` en HU08).
- Peticiones de imágenes atadas al ciclo de vida del Fragment, con liberación al reciclar filas (HU11).
- Reciclaje de vistas en listas (HU03 y HU06).
- Liberación de referencias de vista en el ciclo de vida.

El efecto se observó en el S24 Ultra (−7 a −16 % de memoria máxima, sobre todo en Graphics y Native). En el P20 fue marginal y en el Redmi no se observó. No se ejecutaron Heap Dump ni grabación de asignaciones, así que no se cuantificaron objetos retenidos ni asignaciones temporales.

### 6.2. Prevención de ANRs

Los ViewModels de catálogos construyen las filas con `defaultDispatcher`. El selector de HU11 procesa las búsquedas en `Dispatchers.Default` y cancela resultados anteriores. El adaptador de coleccionistas carga el detalle y los álbumes con `async(ioDispatcher)`.

Es coherente con la baja de los picos de CPU en el Redmi y en el P20. No se midió el aporte aislado de cada cambio, y la ausencia de ANRs en estas corridas no garantiza su ausencia futura. La `DiskReadViolation` de HU11 en el Redmi muestra que aún queda una lectura de disco en el hilo principal.

### 6.3. Impacto de las optimizaciones

Esta tabla resume, por teléfono, si las optimizaciones mejoraron la CPU y la memoria:

| Dispositivo | CPU | Memoria |
|---|---|---|
| Redmi Note 13 Pro | Mejora en 5/5 historias (−10 a −40 %) | Empeora en 5/5 historias (+7 a +60 %) |
| Galaxy S24 Ultra | Sin empeoramiento en caliente; primera pasada no comparable | Mejora en 5/5 historias (−7 a −16 %) |
| Huawei P20 | Mejora en 5/5 medianas (−1.3 a −27.7 %); la mayor en HU06 | Mixta: 3/5 bajan y 2/5 suben, dentro de ±4 % |

La tabla compara dos versiones de la aplicación. No aísla el efecto de cada commit ni tiene significancia estadística.

## 7. Problemas identificados

Estos son los problemas que aparecieron durante el perfilamiento. Se clasificaron en tres tipos: **defecto** (un error de la app que hay que corregir), **investigación** (un comportamiento que hay que analizar antes de saber si es un error) y **observación** (una advertencia del sistema o un problema externo a la app, que se deja registrado pero no requiere corrección en la app).

| Hallazgo | Dispositivo / HU | Tipo | Severidad | Siguiente paso |
|---|---|---|---|---|
| Glide no carga imágenes remotas (HTTP 400 de Wikimedia Commons, o sin conexión) | Redmi y P20 / todas las HU | Defecto | Media | Revisar las URL de imágenes y agregar `placeholder()` / `error()` en Glide |
| `DiskReadViolation` de ≈ 65 ms en el hilo principal | Redmi / HU11 | Defecto | Media (riesgo de ANR) | Mover la lectura de disco a `Dispatchers.IO` |
| Pico de memoria de ≈ 320 MB al abrir los formularios (+55–60 % frente a la versión previa) | Redmi / HU08, HU11 | Investigación | Media | Analizar con Heap Dump para confirmar o descartar retención de memoria |
| `UntaggedSocketViolation` persiste | Redmi / HU11 | Investigación | Baja | Verificar la build y si el socket viene de Glide |
| `Slow handle traversal`, `Slow issue draw commands` y `Slow handle animation` | Redmi / todas las HU | Observación | Baja | Advertencias de HyperOS; analizar con System Trace si se vuelven frecuentes |
| Secuencia de IDs de álbumes desalineada | Backend local | Observación | Baja | Problema del backend, fuera del alcance de la app |
| Filtro de eliminación de asociaciones selecciona registros incorrectos | Backend local | Observación | Media | Problema del backend, fuera del alcance de la app |

Los intentos piloto de HU08 en el P20, interrumpidos por la autocorrección del teclado al escribir el nombre y la duración por ADB, no se consideran fallos de la app.

## 8. Conclusiones

El perfilamiento de las cinco historias en tres teléfonos físicos, antes y después de optimizar, muestra una aplicación **estable** y una **mejora parcial** del desempeño. La mejora es más clara en el uso de CPU que en el consumo de memoria, y el resultado no es igual en los tres dispositivos. Las cifras deben leerse con las limitaciones de la § 4.4: cada teléfono se midió con un procedimiento distinto y con pocas repeticiones, así que los resultados indican tendencias y no prueban causalidad.

### 8.1. Estabilidad

Vinilos funcionó sin ANRs, cierres fatales ni `OutOfMemoryError` en todas las ejecuciones: tres versiones de Android (10, 15 y 17), procesadores de tres fabricantes y las dos versiones de la app. Los picos de CPU fueron siempre transitorios y la app volvió a ≈ 0–1 % de CPU en reposo. Aun así, los registros dejan advertencias que conviene atender:

- Fallos de carga de imágenes con Glide en todas las historias (URL que responden HTTP 400 o sin conexión). No afectaron los guardados, que respondieron HTTP 200.
- Avisos de interfaz lenta (`Slow handle traversal`, `Slow issue draw commands`) que persisten en el Redmi.
- Una `DiskReadViolation` de ≈ 65 ms en el hilo principal durante HU11, que es un riesgo de ANR.

### 8.2. Efecto de las optimizaciones

Las optimizaciones aplicadas (mapeo de filas y filtros fuera del hilo principal, carga del detalle con `async(ioDispatcher)`, `RequestManager` de Glide ligado al Fragment, reciclaje de vistas y reutilización de objetos al dibujar) tuvieron un efecto visible, pero desigual:

- **CPU:** el pico de CPU bajó en las cinco historias en el Redmi (entre −10 % y −40 %) y en el Huawei P20 (entre −1.3 % y −27.7 %). La mayor mejora del P20 fue en HU06, el detalle de coleccionista. En el S24 Ultra la comparación directa no es válida por el arranque en frío, pero con el proceso caliente no hubo empeoramiento.
- **Memoria:** bajó en las cinco historias en el S24 Ultra (entre −7 % y −16 %, sobre todo en Graphics y Native), tuvo cambios menores a ±4 % en el P20 y subió en el Redmi (entre +7 % y +60 %), con picos de ≈ 320 MB al abrir los formularios de HU08 y HU11.
- **StrictMode:** la violación por sockets sin etiqueta desapareció en el P20 después de etiquetar el tráfico de OkHttp, aunque sigue apareciendo en el Redmi.

En resumen, mover trabajo fuera del hilo principal sí redujo la carga de CPU. La reducción de memoria, en cambio, solo se confirmó en uno de los tres teléfonos.

### 8.3. Diferencias entre dispositivos

La fragmentación se notó sobre todo en la memoria. El consumo depende más de la pantalla y de las imágenes que de la RAM instalada: el S24 Ultra, con la pantalla de mayor resolución, usó entre 1.5 y 2.7 veces la memoria de los otros dos teléfonos, mientras que el P20 de 4 GB fue el que menos usó. En los tres dispositivos se repitió el mismo patrón:

- **Graphics** es la categoría que domina la memoria; el heap Java se mantiene por debajo de 40 MB.
- **HU08 y HU11**, las historias con formularios, son las de mayor pico de memoria.
- Las diferencias de CPU reflejan sobre todo la potencia del procesador: el Snapdragon 8 Gen 3 resuelve el mismo trabajo con una fracción menor del CPU disponible que el Helio G99 y el Kirin 970.

### 8.4. Trabajo siguiente

Para confirmar estas conclusiones y cerrar los hallazgos abiertos, el equipo debería:

1. Ejecutar un **Heap Dump** en el Redmi al abrir varias veces los formularios de HU08 y HU11, para confirmar o descartar retención de memoria.
2. Ejecutar un **System Trace** en las pantallas con avisos de interfaz lenta.
3. Corregir los dos defectos de la § 7: la `DiskReadViolation` y los fallos de carga de imágenes.
4. Repetir las mediciones con el **mismo procedimiento en los tres teléfonos**: tres repeticiones, arranque en frío controlado, mismos datos y una build de release perfilable.
5. Medir el **tiempo E2E** de acción a resultado, en especial en HU08 y HU11.

---

## 9. Evidencias del perfilamiento

En esta sección están las capturas de Live Telemetry de cada historia, en cada teléfono, antes y después de optimizar. Cada captura va acompañada de una observación con los valores más importantes.

### 9.1. Antes de optimizar

#### Dispositivo 1 – Xiaomi Redmi Note 13 Pro (Android 15) · 08/11/2026

| HU | Captura | Observación |
|---|---|---|
| HU01 | <img width="100%" alt="Redmi antes HU01" src="https://github.com/user-attachments/assets/91706fef-010b-4e44-b3a1-29e168cf83b4" /> | Pico de memoria de 198 MB (Graphics 68.6 MB); CPU ≈ 40 %; advertencias de arranque de `MainActivity`. |
| HU03 | <img width="100%" alt="Redmi antes HU03" src="https://github.com/user-attachments/assets/96c80abc-110d-41e7-a351-3f87347f2147" /> | Memoria descendente, de ≈ 188 a 157.3 MB; CPU ≈ 30 %; un `Slow handle traversal`. |
| HU06 | <img width="100%" alt="Redmi antes HU06" src="https://github.com/user-attachments/assets/3625cd92-93dd-44a7-8091-f905ab366a9d" /> | Máximo de 169.9 MB (Java 24.1, Native 45.8, Graphics 29.8 MB); CPU ≈ 20 %. |
| HU08 | <img width="100%" alt="Redmi antes HU08" src="https://github.com/user-attachments/assets/707c3255-5cd9-4621-be5c-31949436ea0f" /> | Memoria ≈ 200 MB; CPU ≈ 25 %; interfaz lenta y fallo de imagen de Glide. |
| HU11 | <img width="100%" alt="Redmi antes HU11" src="https://github.com/user-attachments/assets/7c8d73b5-62db-474c-899f-d652c1bc9094" /> | Memoria ≈ 205–210 MB; CPU ≈ 20 %; POST HTTP 200 en 384 ms; avisos de Glide y StrictMode. |

#### Dispositivo 2 – Samsung Galaxy S24 Ultra (Android 17) · `61535e6`

Cada captura muestra las dos pasadas de la historia. Los valores se calcularon desde la exportación original.

| HU | Captura | Observación |
|---|---|---|
| HU01 | <img width="100%" alt="S24 antes HU01" src="https://github.com/user-attachments/assets/0b11b428-fcf9-4c64-a78b-bdd4b350a67b" /> | De 329.0 a **345.6 MB** (Graphics 207.1, Native 63.9, Java 22.7 MB); CPU 10.2 %. |
| HU03 | <img width="100%" alt="S24 antes HU03" src="https://github.com/user-attachments/assets/e721f55a-ba3e-4626-97c4-531597c5b764" /> | **440.1 MB** al pulsar Artistas, que luego baja a 368.5 MB; CPU 13.2 %. |
| HU06 | <img width="100%" alt="S24 antes HU06" src="https://github.com/user-attachments/assets/c7f8454a-1c71-4545-b7aa-465ea9eb0223" /> | De 427.6 a **438.9 MB** (Graphics 263.8, Native 93.6, Java 29.1 MB); CPU 11.0 %. |
| HU08 | <img width="100%" alt="S24 antes HU08" src="https://github.com/user-attachments/assets/334e5c31-ffa1-4839-9ed7-20364e9d8172" /> | **540.8 MB** con la primera hoja abierta (Graphics 387.8 MB); baja a 350.0 MB al cerrarla; CPU 12.6 %. |
| HU11 | <img width="100%" alt="S24 antes HU11" src="https://github.com/user-attachments/assets/54b24490-2c8c-4e8f-8518-d1da5ece99a8" /> | De 413.1 a **537.2 MB** (Graphics 392.2 MB); vuelve a 424.5 MB; CPU 14.0 %. |

#### Dispositivo 3 – HUAWEI P20 (Android 10) · `61535e6` · 13/11/2026

Cada captura agrupa las tres repeticiones de la historia.

| HU | Captura | Observación |
|---|---|---|
| HU01 | <img width="100%" alt="P20 antes HU01" src="https://github.com/user-attachments/assets/9a4ce28e-5527-4239-ac54-d770d9d03be0" /> | Mediana: 186.3 MB y 27.4 % de CPU. |
| HU03 | <img width="100%" alt="P20 antes HU03" src="https://github.com/user-attachments/assets/1da2d608-574a-4dbe-8f4b-94822af7c890" /> | Mediana: 176.8 MB y 21.7 %. |
| HU06 | <img width="100%" alt="P20 antes HU06" src="https://github.com/user-attachments/assets/b578716d-7e22-46d9-a9bb-572bea459484" /> | Mediana: 165.1 MB y 27.3 %. |
| HU08 | <img width="100%" alt="P20 antes HU08" src="https://github.com/user-attachments/assets/324acbcf-dee3-4b01-a3d2-a01c5d8adf56" /> | Mediana: 183.6 MB y 23.2 %. |
| HU11 | <img width="100%" alt="P20 antes HU11" src="https://github.com/user-attachments/assets/1db243b5-e455-45bc-99c9-ee3bafb11635" /> | Mediana: 200.1 MB y 25.0 %. |

### 9.2. Después de optimizar

#### Dispositivo 1 – Xiaomi Redmi Note 13 Pro (Android 15)


| HU | Captura | Observación |
|---|---|---|
| HU01 | <img width="100%" alt="Redmi después HU01" src="https://github.com/user-attachments/assets/7acdf857-5d22-4636-ab0c-7e7833ea4a79" /> | De ≈ 125 a ≈ 212 MB; se estabiliza en ≈ 203 MB (Graphics 84.8 MB); CPU ≈ 27 %. |
| HU03 | <img width="100%" alt="Redmi después HU03" src="https://github.com/user-attachments/assets/fe4838b9-4c2a-44d2-993b-5e14c67bb8bf" /> | ≈ 205–207 MB; cierra en 206.8 MB (Java 20.1, Native 28.3, Graphics 84.5 MB); CPU ≈ 18 %. |
| HU06 | <img width="100%" alt="Redmi después HU06" src="https://github.com/user-attachments/assets/5c42af92-405b-44f4-98b6-66d894bab46c" /> | Máximo ≈ 212 MB, que baja a 190 MB (Graphics 70.2 MB); CPU ≈ 18 %; Glide HTTP 400. |
| HU08 | <img width="100%" alt="Redmi después HU08" src="https://github.com/user-attachments/assets/68d3ca1d-fc8b-48fb-b19a-447c00e4d2e2" /> | Pico temporal de ≈ 320 MB; cierra en 237 MB (Graphics 98.1 MB); CPU ≈ 20 %; POST HTTP 200 en 537 ms. |
| HU11 | <img width="100%" alt="Redmi después HU11" src="https://github.com/user-attachments/assets/24b44689-cc23-40be-93ed-b8bcc4ba6f2d" /> | Pico temporal de ≈ 320 MB; cierra en 247 MB (Graphics 101.5 MB); CPU ≈ 17 %; POST HTTP 200 en 661 ms; `DiskReadViolation`. |

#### Dispositivo 2 – Samsung Galaxy S24 Ultra (Android 17) · `develop` · 14/11/2026

Las cinco capturas son recortes de una sola sesión continua de ≈ 113 s que incluye el arranque.
 

| HU | Captura | Observación |
|---|---|---|
| HU01 | <img width="100%" alt="S24 después HU01" src="https://github.com/user-attachments/assets/4115fda8-6568-41b0-940e-ae89b260f2da" /> | Arranque en 140.5 MB. Tres entradas al catálogo: 267.9, 300.5 y **317.3 MB** (Graphics 196.8 MB). CPU 28.7 % en la primera carga en frío; 17.0 y 9.6 % en las siguientes. |
| HU03 | <img width="100%" alt="S24 después HU03" src="https://github.com/user-attachments/assets/57fa6fda-ea5b-46ec-ae76-11fd5dcfa87b" /> | Cresta de **394.7 MB** en la segunda visita. Una recolección la baja a 334.3 MB. CPU 18.3 y 13.0 %. |
| HU06 | <img width="100%" alt="S24 después HU06"  src="https://github.com/user-attachments/assets/8c0a8f21-6e0b-427d-9baa-3ab507f9035b" /> | **367.5 MB** con el detalle abierto (Graphics 226.8 MB). CPU 13.2 y 8.7 %. |
| HU08 | <img width="100%" alt="S24 después HU08"  src="https://github.com/user-attachments/assets/8d6e4ff0-1467-4ffb-b8d1-3ed2a7d8a6f9" /> | Hojas de canción: 495.0 MB y luego **503.2 MB**. Al cerrar la primera baja a 311.6 MB. CPU 15.2 y 10.1 %. |
| HU11 | <img width="100%" alt="S24 después HU11" src="https://github.com/user-attachments/assets/1105f846-8b5f-49d4-890c-3035505ab2bf" /> | Asociaciones: **493.2 MB** y luego 472.8 MB. Al cerrar baja a 354.4 y 379.5 MB. CPU 15.8 y 10.3 %. |

El recuadro "App 8 %" de las capturas de HU08 y HU11 es la lectura de un instante en el borde derecho, no el máximo de la historia.

#### Dispositivo 3 – HUAWEI P20 (Android 10) · `f327ed2` · 14/11/2026

Cada captura agrupa tres repeticiones. Exportaciones: `DESPUES-HU0X-P20.asdb`.


| HU | Captura | Observación |
|---|---|---|
| HU01 | <img width="100%" alt="P20 después HU01" src="https://github.com/user-attachments/assets/701e981c-424d-406a-bc89-7d0384b605bb"  /> | Mediana 182.0 MB (177.2–203.6) y 25.9 % (24.7–33.5). |
| HU03 | <img width="100%" alt="P20 después HU03"  src="https://github.com/user-attachments/assets/3bfd1093-5e1a-4ad2-a6aa-8c5d6aeb7371" /> | Mediana 178.1 MB (176.0–181.7) y 21.2 % (18.5–25.6). |
| HU06 | <img width="100%" alt="P20 después HU06"  src="https://github.com/user-attachments/assets/ecebda48-52d2-4010-8486-0175d410883e" /> | Mediana 158.3 MB (151.0–166.3) y 19.7 % (17.4–22.8). |
| HU08 | <img width="100%" alt="P20 después HU08"  src="https://github.com/user-attachments/assets/e1ce0669-a581-46a7-bd27-ca89ff1a28ec" /> | Mediana 190.2 MB (183.5–195.6) y 20.1 % (17.6–22.6). |
| HU11 | <img width="100%" alt="P20 después HU11"   src="https://github.com/user-attachments/assets/9ffdf066-2d6a-48b2-8430-e9bf607cfdd8" /> | Mediana 194.1 MB (191.8–203.9) y 24.7 % (21.6–26.8). |

 
