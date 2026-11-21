# Reporte de perfilamiento de desempeño: Sprint 3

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
- [9. Evidencias del perfilamiento](#9-evidencias-del-perfilamiento)
   - [9.1. Antes de optimizar](#91-antes-de-optimizar)
   - [9.2. Después de optimizar](#92-después-de-optimizar)

## 1. Objetivo

Evaluar el desempeño de Vinilos durante diez historias de usuario de los sprints 1, 2 y 3. Se observaron el **consumo de memoria**, la **utilización de CPU**, los **tiempos de respuesta disponibles** y la presencia de **errores o indicios de ANR**. El objetivo fue doble:

1. Comparar el comportamiento en tres teléfonos y un emulador con Android 5.0 (API 21), con hardware y versiones de Android distintas (fragmentación).
2. Comparar cada dispositivo consigo mismo antes y después de aplicar las optimizaciones de memoria, de ANRs y las micro-optimizaciones.

**Alcance:** diez historias de usuario (HU02, HU04, HU05, HU07, HU09, HU10, HU12, HU13, HU14 y HU15), tres teléfonos Android físicos, un emulador con Android 5.0 (API 21) y dos versiones de la aplicación. La versión previa es el commit `[COMPLETAR]` de la rama `[COMPLETAR]`. La versión optimizada es la rama `[COMPLETAR]`, commit `[COMPLETAR]`.

## 2. Historias de usuario evaluadas

Estas son las diez historias de usuario que se perfilaron y sobre las que se aplicaron las optimizaciones (micro-optimizaciones, buenas prácticas de memoria y prevención de ANRs). La tabla describe el recorrido de cada historia: desde qué pantalla se parte, qué acción se realiza y en qué pantalla termina. Esos pasos se repitieron igual en los cuatro dispositivos, para que las mediciones fueran comparables entre sí.

| ID | Historia de usuario | Inicio del escenario | Acción realizada | Fin del escenario |
|---|---|---|---|---|
| **HU02** | Consultar el detalle de un álbum | Catálogo de álbumes cargado | Seleccionar un álbum | Detalle del álbum visible (portada, canciones y comentarios) |
| **HU04** | Consultar el detalle de un artista | Listado de artistas cargado | Seleccionar un músico o una banda | Detalle del artista visible (álbumes, premios e integrantes si es banda) |
| **HU05** | Consultar el listado de coleccionistas | Catálogo de álbumes cargado | Pulsar **Coleccionistas** | Listado de coleccionistas cargado |
| **HU07** | Crear un álbum | Catálogo de álbumes cargado (rol Coleccionista) | Pulsar **Crear álbum**, llenar nombre, URL de portada, fecha, descripción, género y sello, y pulsar **Crear álbum** | Confirmación «Álbum creado» |
| **HU09** | Comentar un álbum | Detalle del álbum cargado | Pulsar **Comentar**, elegir quién comenta, dar valoración (0 a 5), escribir el comentario y pulsar **Publicar comentario** | Confirmación «Comentario publicado» |
| **HU10** | Agregar artistas favoritos a un coleccionista | Detalle de un coleccionista cargado | Pulsar **Agregar favorito**, seleccionar un artista y pulsar **Agregar «…» a favoritos** | Confirmación «Artista favorito agregado» |
| **HU12** | Agregar músicos a una banda | Detalle de una banda cargado | Pulsar **Agregar integrante**, seleccionar un músico y pulsar **Agregar a «banda»** | Confirmación «Integrante agregado a la banda» |
| **HU13** | Crear premios | Selector de premios abierto desde el detalle de un artista | Pulsar **Crear un premio nuevo**, escribir nombre, descripción y organización, y pulsar **Crear premio** | Confirmación «Premio creado» |
| **HU14** | Agregar un premio a un artista | Detalle de un artista cargado | Pulsar **Agregar premio**, seleccionar un premio, **Continuar con «…»**, elegir la fecha y pulsar **Asignar premio** | Confirmación «Premio asignado al artista» |
| **HU15** | Agregar un álbum a un artista | Detalle de un artista cargado | Pulsar **Agregar álbum**, seleccionar un álbum y pulsar **Agregar «…»** | Confirmación «Álbum agregado al artista» |

Las mediciones de CPU y memoria de las historias con formulario o selector (HU07, HU09, HU10, HU12, HU13, HU14 y HU15) cubren **todo el flujo**, incluida la escritura y la selección. No miden solamente el intervalo botón final → confirmación.

## 3. Entorno de pruebas

En esta sección se describen los dispositivos y las herramientas con los que se hicieron las mediciones.

### 3.1. Dispositivos utilizados

Se utilizaron tres dispositivos físicos y un emulador. Se eligieron teléfonos de distinta gama, fabricante y versión de Android, para ver cómo se comporta la app en entornos diferentes. El emulador se añadió para cubrir Android 5.0 (API 21), la versión mínima que soporta la app (`minSdk 21`), porque ningún teléfono disponible tiene esa versión:

| Característica | Dispositivo 1 | Dispositivo 2 | Dispositivo 3 | Dispositivo 4 |
|---|---|---|---|---|
| Marca y modelo | **Xiaomi Redmi Note 13 Pro (4G)** | **Samsung Galaxy S24 Ultra** | **HUAWEI P20** | **Emulador Android (AVD `Vinilos_API_21`), perfil Google Pixel 4** |
| Identificador del modelo | 23117RA68G | SM-S928B | EML-L09 | Imagen de sistema `android-21` · `default` · `x86_64`, sin Play Store |
| Versión de Android | **Android 15 (API 35)** | **Android 17 (API 37)** | **Android 10 (API 29)** | **Android 5.0 (API 21)** |
| Memoria RAM | 8 GB | 12 GB | 4 GB | 2 GB (asignada al emulador) |
| Procesador | MediaTek Helio G99-Ultra (8 núcleos) | Qualcomm Snapdragon 8 Gen 3 (8 núcleos) | Kirin 970 (8 núcleos) | x86_64 virtual (4 núcleos) |
| Resolución de pantalla | 1080 × 2400 | 1440 × 3120 (600 dpi) | 1080 × 2244 (densidad 480, override 408) | 1080 × 2280 (densidad 440) |
| Gama | Media | Alta | Media-baja (2018) | Virtual; versión mínima soportada |
| Equipo físico | Sí | Sí | Sí | No |

Los tres teléfonos cubren **tres generaciones de Android** (10, 15 y 17), **tres fabricantes de chip** (MediaTek, Qualcomm y HiSilicon) y **tres tamaños de RAM** (4, 8 y 12 GB). Esa variedad es la que permite observar el efecto de la fragmentación. El emulador añade la **versión mínima, Android 5.0**. Sus valores dependen del equipo anfitrión y no se comparan directamente con los de los teléfonos físicos.

### 3.2. Herramientas utilizadas

Las herramientas utilizadas fueron las siguientes. Para cada una se indica para qué se usó en estas pruebas:

| Herramienta | Uso en estas pruebas |
|---|---|
| Android Studio → **View Live Telemetry** | CPU (serie `App`) y memoria Total del proceso, con su desglose por categoría (Java, Native, Graphics, Stack, Code, Others). Exportación `.asdb` y capturas. |
| **Logcat** / `adb logcat` | Advertencias de rendimiento, errores, posibles ANRs, avisos de StrictMode y peticiones HTTP de OkHttp. [COMPLETAR: marcadores START–END u otros filtros usados] |
| Lectura de las exportaciones `.asdb` | [COMPLETAR: en qué dispositivos se extrajeron los valores de `CPU_USAGE` y `MEMORY_USAGE`] |
| Lecturas del backend | [COMPLETAR: p. ej. verificar que álbumes, comentarios, premios, favoritos e integrantes quedaran creados] |
| System Trace / Heap Dump | [COMPLETAR: ejecutado o no. En el Sprint 2 quedaron como siguiente paso para el pico de memoria del Redmi y los avisos `Slow handle traversal`] |

## 4. Metodología de perfilamiento

La metodología fue la misma para las dos versiones de la app: instalar la versión en cada dispositivo, recorrer las diez historias de usuario con Live Telemetry grabando, y registrar el máximo de memoria y de CPU de cada historia junto con los avisos de Logcat. Después se compararon los valores de antes y de después en el mismo dispositivo. En esta sección se detallan las versiones comparadas, las condiciones de ejecución, cómo se tomó cada medida y qué limita la comparación.

### 4.1. Versiones comparadas

Esta tabla indica qué versión de la app se midió antes y después de optimizar en cada dispositivo, y cuántas veces se repitió cada historia:

| Dispositivo | Versión antes de optimizar | Versión después de optimizar | Repeticiones por HU |
|---|---|---|---|
| 1 – Redmi Note 13 Pro | `[COMPLETAR rama]` · `[COMPLETAR commit]` ([COMPLETAR fecha]) | `[COMPLETAR rama]` · `[COMPLETAR commit]` ([COMPLETAR fecha]) | [COMPLETAR] antes · [COMPLETAR] después |
| 2 – Galaxy S24 Ultra | `[COMPLETAR rama]` · `[COMPLETAR commit]` (`[COMPLETAR].asdb`, [COMPLETAR fecha y hora]) | `[COMPLETAR rama]` · `[COMPLETAR commit]` (`[COMPLETAR].asdb`, [COMPLETAR fecha y hora]) | [COMPLETAR] |
| 3 – Huawei P20 | `[COMPLETAR rama]` · `[COMPLETAR commit]` ([COMPLETAR fecha]) | `[COMPLETAR rama]` · `[COMPLETAR commit]` ([COMPLETAR fecha]) | [COMPLETAR] antes · [COMPLETAR] después |
| 4 – Emulador API 21 | `[COMPLETAR rama]` · `[COMPLETAR commit]` ([COMPLETAR fecha]) | `[COMPLETAR rama]` · `[COMPLETAR commit]` ([COMPLETAR fecha]) | [COMPLETAR] antes · [COMPLETAR] después |

En todos los casos se usó un APK **debuggable** perfilado con Live Telemetry. [COMPLETAR: SHA-256 del APK instalado, si se verificó.]

### 4.2. Condiciones de ejecución

Estas son las condiciones en las que se ejecutó la app en cada dispositivo: cómo se conectó al backend, en qué estado estaba el proceso y qué datos se usaron:

| Condición | Dispositivo 1 | Dispositivo 2 | Dispositivo 3 | Dispositivo 4 |
|---|---|---|---|---|
| Conexión | [COMPLETAR: Wi-Fi / `adb reverse tcp:3000 tcp:3000`] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR: p. ej. `10.0.2.2:3000` desde el emulador] |
| Estado del proceso | [COMPLETAR: frío / caliente; si se conservó entre historias; GC manual sí/no] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| Datos de prueba | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

### 4.3. Criterio de medición

Para que los valores significaran lo mismo en todos los casos, cada métrica se tomó así:

- **Memoria máxima (MB):** valor **Total** del gráfico `MEMORY` de Live Telemetry (Java + Native + Graphics + Stack + Code + Others).
- **CPU máxima (%):** máximo de la serie verde **App** de `LIVE_CPU`, sin sumar Others. Es la fracción del tiempo de CPU disponible en los 8 núcleos, no la carga de un solo núcleo.
- **Cómo se obtuvo cada valor:**
  - Redmi: [COMPLETAR: estimación visual (≈) o exportación].
  - S24 Ultra: [COMPLETAR].
  - P20: [COMPLETAR: p. ej. mediana de los máximos de tres repeticiones, con el rango mínimo–máximo, en ventanas alineadas con los eventos táctiles].
  - Emulador API 21: [COMPLETAR].
- **Ventanas de medición:** [COMPLETAR: duración por HU, p. ej. HU02/HU04/HU05 = __ s; HU07 = __ s; HU09 = __ s; HU10 = __ s; HU12 = __ s; HU13 = __ s; HU14 = __ s; HU15 = __ s].
- **Tiempo de respuesta E2E (ms):** desde la acción del usuario hasta que la pantalla carga o confirma. [COMPLETAR: medido o no, y cómo.]
- **Tiempo HTTP (ms):** solo cuando aparece en los registros de OkHttp en Logcat. **No equivale** al tiempo E2E.
- **ANR y estabilidad:** eventos observados en pantalla o en Logcat dentro del intervalo examinado. "No identificado" no asegura su ausencia en otras ejecuciones.

### 4.4. Comparabilidad y limitaciones

Estas condiciones limitan lo que se puede concluir y deben tenerse en cuenta al leer los resultados:

1. **Procedimientos por dispositivo.** [COMPLETAR: si los cuatro dispositivos usaron el mismo método o no. Si no, la comparación entre dispositivos es cualitativa.]
2. **Estado previo del proceso.** [COMPLETAR: si el proceso se reinició o no entre historias.]
3. **Arranque en frío vs. caliente.** [COMPLETAR: qué grabaciones parten en frío y cuáles en caliente.]
4. **Datos de prueba no idénticos.** [COMPLETAR]
5. **Varios cambios acumulados.** La comparación mide dos versiones de la app, no el efecto aislado de cada optimización.
6. **Build debuggable bajo Profiler.** Los valores absolutos son más altos que en una build de release.
7. **Cobertura de versiones.** Los dispositivos físicos cubren Android 10 a 17. Android 5.0 (API 21), la versión mínima de la app, se perfiló solo en emulador. Las versiones de Android 5.1 a 9 no se perfilaron.
8. **Emulador.** Los valores del Dispositivo 4 dependen del equipo anfitrión y de la CPU virtual x86_64. Se comparan antes y después en el mismo emulador, no directamente con los teléfonos físicos.

## 5. Resultados del perfilamiento

En esta sección se presentan los resultados obtenidos. Primero se muestra una tabla con todas las mediciones y tres gráficas que las resumen. Después se analizan por separado la memoria, la CPU, la comparación entre dispositivos y la estabilidad.

### 5.1. Resultados consolidados antes y después

La siguiente tabla reúne todas las mediciones. Cada fila es una historia de usuario en un dispositivo. Para cada una se muestra la memoria máxima y el pico de CPU antes y después de optimizar, y la columna **Δ** indica cuánto cambió en porcentaje: un valor negativo significa que bajó (mejoró) y uno positivo que subió.

| Dispositivo | HU | Memoria antes (MB) | Memoria después (MB) | Δ memoria | CPU App antes (%) | CPU App después (%) | Δ CPU | ANR |
|---|---|---:|---:|---:|---:|---:|---:|---|
| **1 – Redmi Note 13 Pro** | HU02 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU04 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU05 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU07 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU09 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU10 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU12 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU13 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU14 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU15 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| **2 – Galaxy S24 Ultra** | HU02 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU04 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU05 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU07 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU09 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU10 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU12 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU13 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU14 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU15 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| **3 – Huawei P20** | HU02 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU04 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU05 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU07 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU09 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU10 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU12 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU13 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU14 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU15 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| **4 – Emulador API 21** | HU02 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU04 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU05 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU07 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU09 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU10 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU12 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU13 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU14 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| | HU15 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

[COMPLETAR: notas al pie de la tabla. P. ej.: qué significa el valor entre paréntesis, qué valores son medianas, si se midió o no el tiempo E2E.]

<img width="100%" alt="Memoria máxima antes y después por HU y dispositivo" src="[COMPLETAR URL]" />

*Gráfica 1. Memoria máxima por historia, antes y después. Las tres gráficas comparten el eje vertical para que se vean las diferencias entre dispositivos.*

<img width="100%" alt="Pico de CPU antes y después por HU y dispositivo" src="[COMPLETAR URL]" />

*Gráfica 2. Pico de CPU de la app por historia, antes y después.*

<img width="90%" alt="Cambio relativo de memoria y CPU por HU y dispositivo" src="[COMPLETAR URL]" />

*Gráfica 3. Cambio relativo después de optimizar. Azul indica que el valor bajó y rojo que subió.*

### 5.2. Análisis de consumo de memoria

En esta parte se explica cómo cambió la memoria en cada dispositivo y qué la explica. La memoria se analiza con el valor Total del Profiler y su desglose por categoría (Java, Native, Graphics, etc.), porque permite ver qué parte de la app ocupa más.

**Dispositivo 1: Redmi Note 13 Pro.** [COMPLETAR: la memoria máxima subió / bajó / fue mixta en X de 10 historias.]

- **Historias de consulta (HU02, HU04, HU05):** [COMPLETAR]
- **Historias con formulario (HU07, HU09, HU13):** [COMPLETAR]
- **Historias con selector (HU10, HU12, HU14, HU15):** [COMPLETAR]
- [COMPLETAR: memoria inicial de cada grabación, categoría dominante en el pico (Graphics / Native / Java).]

**Dispositivo 2: Galaxy S24 Ultra.** [COMPLETAR]

- **Graphics:** [COMPLETAR: rango en los picos]
- **Native:** [COMPLETAR]
- **Java:** [COMPLETAR]
- [COMPLETAR: memoria al arrancar y al final con la sesión quieta]

<img width="90%" alt="Composición de la memoria en el pico, Galaxy S24 Ultra" src="[COMPLETAR URL]" />

*Gráfica 4. Galaxy S24 Ultra: composición de la memoria en el punto máximo de cada historia.*

**Dispositivo 3: Huawei P20.** [COMPLETAR]

- **Bajan:** [COMPLETAR]
- **Suben:** [COMPLETAR]
- [COMPLETAR: si los rangos de las repeticiones se solapan y si alguna diferencia es concluyente]

**Dispositivo 4: Emulador API 21.** [COMPLETAR]

**Síntesis.** [COMPLETAR: qué explica el consumo en los cuatro dispositivos (imágenes, buffers gráficos, heap Java) y si concuerda con las optimizaciones de memoria aplicadas.]

### 5.3. Análisis de CPU y tiempos de respuesta

En esta parte se compara el pico de CPU de la app antes y después de optimizar, y se reportan los tiempos de red que quedaron registrados.

**Dispositivo 1: Redmi Note 13 Pro.** [COMPLETAR]

**Dispositivo 2: Galaxy S24 Ultra.** [COMPLETAR]

- [COMPLETAR: primera pasada vs. pasadas siguientes, si aplica]

**Dispositivo 3: Huawei P20.** [COMPLETAR: medianas, mayor reducción y si se demostró mejora del peor caso.]

<img width="90%" alt="Huawei P20: cambio relativo de medianas de CPU y memoria" src="[COMPLETAR URL]" />

<img width="90%" alt="Huawei P20: medianas y rangos de las repeticiones antes y después" src="[COMPLETAR URL]" />

*Gráficas 5 y 6. Huawei P20: cambio relativo de las medianas, y medianas con rango de las repeticiones. Las barras de rango no son intervalos de confianza.*

**Dispositivo 4: Emulador API 21.** [COMPLETAR]

**Tiempos de respuesta.** [COMPLETAR: si se midió el tiempo E2E. Si no, aclarar que los únicos tiempos son los de OkHttp.]

| HU | Petición | Antes | Después |
|---|---|---:|---:|
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

Estos tiempos dependen de la red y del servidor, por lo que un cambio entre antes y después **no se atribuye a las optimizaciones** sin más evidencia. Una reducción del pico de CPU tampoco equivale a que la app sea más rápida para el usuario.

### 5.4. Comparación entre dispositivos (fragmentación)

Aquí se comparan los cuatro dispositivos entre sí con la versión optimizada, para ver cómo influyen el hardware y la versión de Android en el comportamiento de la app:

| Aspecto | Redmi Note 13 Pro (Android 15) | Galaxy S24 Ultra (Android 17) | Huawei P20 (Android 10) | Emulador API 21 (Android 5.0) |
|---|---|---|---|---|
| Rango de memoria máxima (después) | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| Graphics en el pico (después) | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| Rango de picos de CPU App (después) | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| ANRs o cierres fatales | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

- **Memoria.** [COMPLETAR]
- **CPU.** [COMPLETAR]
- **Estabilidad.** [COMPLETAR]
- [COMPLETAR: recordar si la comparación entre dispositivos es cualitativa (§ 4.4).]

### 5.5. Análisis de ANRs y estabilidad

En esta parte se revisa si la app tuvo bloqueos o cierres y qué advertencias aparecieron en Logcat durante las pruebas.

[COMPLETAR: si se identificaron ANRs, cierres fatales u `OutOfMemoryError` de Vinilos.]

| Hallazgo | Antes de optimizar | Después de optimizar | Interpretación |
|---|---|---|---|
| `Slow handle traversal` | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| `Slow issue draw commands` / `Slow handle animation` | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| Glide no pudo cargar una imagen remota | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| `UntaggedSocketViolation` (StrictMode) | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| `DiskReadViolation` (StrictMode) | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| [COMPLETAR: otros] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

## 6. Optimizaciones implementadas

En esta sección se listan los cambios de código que se hicieron para mejorar el desempeño, con el archivo donde se hizo cada uno. La columna **Tipo** indica si el cambio busca reducir memoria, evitar ANRs o es una micro-optimización.

| HU | Tipo | Cambio | Archivo |
|---|---|---|---|
| HU02 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| HU04 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| HU05 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| HU07 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| HU09 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| HU10 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| HU12 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| HU13 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| HU14 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| HU15 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| Transversal | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

El detalle de las micro-optimizaciones detectadas con Android Lint está en la página [micro-optimizaciones realizadas](Reporte-de-micro-optimizaciones-realizadas-Sprint-3).

### 6.1. Gestión de memoria

Se aplicaron [COMPLETAR] prácticas:

- [COMPLETAR]
- [COMPLETAR]

[COMPLETAR: en qué dispositivos se observó el efecto y si se ejecutó Heap Dump o grabación de asignaciones.]

### 6.2. Prevención de ANRs

[COMPLETAR: qué trabajo se movió fuera del hilo principal (dispatchers usados, cancelación de búsquedas, carga en paralelo) y en qué pantallas.]

[COMPLETAR: si es coherente con los picos de CPU medidos y qué riesgos de ANR quedan.]

### 6.3. Impacto de las optimizaciones

Esta tabla resume, por dispositivo, si las optimizaciones mejoraron la CPU y la memoria:

| Dispositivo | CPU | Memoria |
|---|---|---|
| Redmi Note 13 Pro | [COMPLETAR: p. ej. mejora en X/10 historias (rango %)] | [COMPLETAR] |
| Galaxy S24 Ultra | [COMPLETAR] | [COMPLETAR] |
| Huawei P20 | [COMPLETAR] | [COMPLETAR] |
| Emulador API 21 | [COMPLETAR] | [COMPLETAR] |

La tabla compara dos versiones de la aplicación. No aísla el efecto de cada commit ni tiene significancia estadística.

## 7. Problemas identificados

Estos son los problemas que aparecieron durante el perfilamiento. Se clasificaron en tres tipos: **defecto** (un error de la app que hay que corregir), **investigación** (un comportamiento que hay que analizar antes de saber si es un error) y **observación** (una advertencia del sistema o un problema externo a la app, que se deja registrado pero no requiere corrección en la app).

| Hallazgo | Dispositivo / HU | Tipo | Severidad | Siguiente paso |
|---|---|---|---|---|
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

[COMPLETAR: intentos fallidos o interrumpidos que se excluyeron del cálculo y por qué no se consideran fallos de la app.]

## 8. Conclusiones

[COMPLETAR: párrafo de síntesis. Estabilidad general, si hubo mejora y en qué métrica fue más clara, y si el resultado fue igual en los cuatro dispositivos. Recordar las limitaciones de la § 4.4.]

### 8.1. Estabilidad

[COMPLETAR: ANRs, cierres fatales u `OutOfMemoryError`; comportamiento de la CPU en reposo.] Aun así, los registros dejan advertencias que conviene atender:

- [COMPLETAR]
- [COMPLETAR]

### 8.2. Efecto de las optimizaciones

Las optimizaciones aplicadas ([COMPLETAR: resumen en una línea]) tuvieron el siguiente efecto:

- **CPU:** [COMPLETAR]
- **Memoria:** [COMPLETAR]
- **StrictMode:** [COMPLETAR]

En resumen, [COMPLETAR].

### 8.3. Diferencias entre dispositivos

[COMPLETAR: dónde se notó más la fragmentación.] En los cuatro dispositivos se repitió el mismo patrón:

- [COMPLETAR: categoría dominante de la memoria]
- [COMPLETAR: historias con mayor pico]
- [COMPLETAR: diferencias de CPU por procesador]

---

## 9. Evidencias del perfilamiento

En esta sección están las capturas de Live Telemetry de cada historia, en cada dispositivo, antes y después de optimizar. Cada captura va acompañada de una observación con los valores más importantes.

### 9.1. Antes de optimizar

#### Dispositivo 1 – Xiaomi Redmi Note 13 Pro (Android 15) · `[COMPLETAR commit]` · [COMPLETAR fecha]

| HU | Captura | Observación |
|---|---|---|
| HU02 | <img width="100%" alt="Redmi antes HU02" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU04 | <img width="100%" alt="Redmi antes HU04" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU05 | <img width="100%" alt="Redmi antes HU05" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU07 | <img width="100%" alt="Redmi antes HU07" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU09 | <img width="100%" alt="Redmi antes HU09" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU10 | <img width="100%" alt="Redmi antes HU10" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU12 | <img width="100%" alt="Redmi antes HU12" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU13 | <img width="100%" alt="Redmi antes HU13" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU14 | <img width="100%" alt="Redmi antes HU14" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU15 | <img width="100%" alt="Redmi antes HU15" src="[COMPLETAR URL]" /> | [COMPLETAR] |

#### Dispositivo 2 – Samsung Galaxy S24 Ultra (Android 17) · `[COMPLETAR commit]` · [COMPLETAR fecha]

| HU | Captura | Observación |
|---|---|---|
| HU02 | <img width="100%" alt="S24 antes HU02" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU04 | <img width="100%" alt="S24 antes HU04" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU05 | <img width="100%" alt="S24 antes HU05" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU07 | <img width="100%" alt="S24 antes HU07" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU09 | <img width="100%" alt="S24 antes HU09" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU10 | <img width="100%" alt="S24 antes HU10" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU12 | <img width="100%" alt="S24 antes HU12" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU13 | <img width="100%" alt="S24 antes HU13" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU14 | <img width="100%" alt="S24 antes HU14" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU15 | <img width="100%" alt="S24 antes HU15" src="[COMPLETAR URL]" /> | [COMPLETAR] |

#### Dispositivo 3 – HUAWEI P20 (Android 10) · `[COMPLETAR commit]` · [COMPLETAR fecha]

| HU | Captura | Observación |
|---|---|---|
| HU02 | <img width="100%" alt="P20 antes HU02" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU04 | <img width="100%" alt="P20 antes HU04" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU05 | <img width="100%" alt="P20 antes HU05" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU07 | <img width="100%" alt="P20 antes HU07" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU09 | <img width="100%" alt="P20 antes HU09" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU10 | <img width="100%" alt="P20 antes HU10" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU12 | <img width="100%" alt="P20 antes HU12" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU13 | <img width="100%" alt="P20 antes HU13" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU14 | <img width="100%" alt="P20 antes HU14" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU15 | <img width="100%" alt="P20 antes HU15" src="[COMPLETAR URL]" /> | [COMPLETAR] |

#### Dispositivo 4 – Emulador Android API 21 (Android 5.0) · `[COMPLETAR commit]` · [COMPLETAR fecha]

| HU | Captura | Observación |
|---|---|---|
| HU02 | <img width="100%" alt="Emulador API 21 antes HU02" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU04 | <img width="100%" alt="Emulador API 21 antes HU04" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU05 | <img width="100%" alt="Emulador API 21 antes HU05" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU07 | <img width="100%" alt="Emulador API 21 antes HU07" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU09 | <img width="100%" alt="Emulador API 21 antes HU09" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU10 | <img width="100%" alt="Emulador API 21 antes HU10" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU12 | <img width="100%" alt="Emulador API 21 antes HU12" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU13 | <img width="100%" alt="Emulador API 21 antes HU13" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU14 | <img width="100%" alt="Emulador API 21 antes HU14" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU15 | <img width="100%" alt="Emulador API 21 antes HU15" src="[COMPLETAR URL]" /> | [COMPLETAR] |

### 9.2. Después de optimizar

#### Dispositivo 1 – Xiaomi Redmi Note 13 Pro (Android 15) · `[COMPLETAR commit]` · [COMPLETAR fecha]

| HU | Captura | Observación |
|---|---|---|
| HU02 | <img width="100%" alt="Redmi después HU02" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU04 | <img width="100%" alt="Redmi después HU04" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU05 | <img width="100%" alt="Redmi después HU05" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU07 | <img width="100%" alt="Redmi después HU07" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU09 | <img width="100%" alt="Redmi después HU09" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU10 | <img width="100%" alt="Redmi después HU10" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU12 | <img width="100%" alt="Redmi después HU12" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU13 | <img width="100%" alt="Redmi después HU13" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU14 | <img width="100%" alt="Redmi después HU14" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU15 | <img width="100%" alt="Redmi después HU15" src="[COMPLETAR URL]" /> | [COMPLETAR] |

#### Dispositivo 2 – Samsung Galaxy S24 Ultra (Android 17) · `[COMPLETAR commit]` · [COMPLETAR fecha]

| HU | Captura | Observación |
|---|---|---|
| HU02 | <img width="100%" alt="S24 después HU02" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU04 | <img width="100%" alt="S24 después HU04" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU05 | <img width="100%" alt="S24 después HU05" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU07 | <img width="100%" alt="S24 después HU07" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU09 | <img width="100%" alt="S24 después HU09" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU10 | <img width="100%" alt="S24 después HU10" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU12 | <img width="100%" alt="S24 después HU12" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU13 | <img width="100%" alt="S24 después HU13" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU14 | <img width="100%" alt="S24 después HU14" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU15 | <img width="100%" alt="S24 después HU15" src="[COMPLETAR URL]" /> | [COMPLETAR] |

#### Dispositivo 3 – HUAWEI P20 (Android 10) · `[COMPLETAR commit]` · [COMPLETAR fecha]

| HU | Captura | Observación |
|---|---|---|
| HU02 | <img width="100%" alt="P20 después HU02" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU04 | <img width="100%" alt="P20 después HU04" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU05 | <img width="100%" alt="P20 después HU05" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU07 | <img width="100%" alt="P20 después HU07" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU09 | <img width="100%" alt="P20 después HU09" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU10 | <img width="100%" alt="P20 después HU10" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU12 | <img width="100%" alt="P20 después HU12" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU13 | <img width="100%" alt="P20 después HU13" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU14 | <img width="100%" alt="P20 después HU14" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU15 | <img width="100%" alt="P20 después HU15" src="[COMPLETAR URL]" /> | [COMPLETAR] |

#### Dispositivo 4 – Emulador Android API 21 (Android 5.0) · `[COMPLETAR commit]` · [COMPLETAR fecha]

| HU | Captura | Observación |
|---|---|---|
| HU02 | <img width="100%" alt="Emulador API 21 después HU02" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU04 | <img width="100%" alt="Emulador API 21 después HU04" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU05 | <img width="100%" alt="Emulador API 21 después HU05" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU07 | <img width="100%" alt="Emulador API 21 después HU07" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU09 | <img width="100%" alt="Emulador API 21 después HU09" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU10 | <img width="100%" alt="Emulador API 21 después HU10" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU12 | <img width="100%" alt="Emulador API 21 después HU12" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU13 | <img width="100%" alt="Emulador API 21 después HU13" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU14 | <img width="100%" alt="Emulador API 21 después HU14" src="[COMPLETAR URL]" /> | [COMPLETAR] |
| HU15 | <img width="100%" alt="Emulador API 21 después HU15" src="[COMPLETAR URL]" /> | [COMPLETAR] |
