# Reporte de Perfilamiento de Desempeño: Sprint 2

**Proyecto:** Vinilos  
**Iteración:** Sprint 2  
**Equipo:** [Nombre del equipo]  
**Fecha de las pruebas del dispositivo 1:** 08/11/2026  
**Fecha de cierre del informe:** [DD/MM/AAAA]  
**Estado del informe:** Dispositivo 1 documentado; dispositivos 2 y 3 pendientes.

---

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
| Marca y modelo | **Xiaomi Redmi Note 13 Pro (4G)** | **HUAWEI MatePad 11** | [Completar] |
| Identificador del modelo | **23117RA68G** | **DBY-W09** | [Completar] |
| Versión de Android | **Android 15 (API 35)** | **Android 12 (API 31), con HarmonyOS 3.0.0** | [Completar] |
| Memoria RAM instalada | **8  GB** | **6 GB** | [Completar] |
| Procesador | **MediaTek Helio G99-Ultra** | **Qualcomm Snapdragon 865** | [Completar] |
| Equipo físico | Sí | Sí | [Confirmar] |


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
| Versión de la aplicación (tag/commit) | [Pendiente] | APK compilado sobre `1911e49` con optimizaciones locales posteriormente guardadas en `aff186a` y `24b9ae2`. SHA-256: `be77ee0961de6b5f4c64e4a248177eee979c0b24d3162764355f671fad3b77a6`. | [Completar] |
| Tipo de compilación | **Debuggable** (observado en Profiler) | **Debuggable**, `versionName=1.0`. Mismo APK durante las 15 ejecuciones. | [Completar] |
| Conexión a internet | Wi-Fi | Backend local mediante USB con `adb reverse tcp:3000 tcp:3000`; URL de la app: `http://127.0.0.1:3000/`. No se registró el tipo de conexión para descargar imágenes remotas. | [Completar] |
| Repeticiones por HU | **1** | **3 por HU**, para un total de **15 ejecuciones**. Una sesión Live Telemetry por repetición. | **1** |
| Caché | Sin vaciado sistemático documentado; [confirmar] | Datos y cachés conservados entre ejecuciones, sin reinstalar la app ni solicitar recolección de basura. No son arranques en frío. | [Completar] |
| Rol / álbum / coleccionista usados | [Registrar datos de prueba] | **Coleccionista** en todas las historias. HU06: **Manolo Bellon**. HU08: álbum **“00 Perfilamiento Huawei HU08”**, con tres canciones distintas de **1:45**. HU11: colección **“Perfil Huawei HU11”**, asociando **“00 Perfilamiento Huawei HU08”**, **“0 Catálogo 1794196133322”** y **“A Day at the Races”**, por **150** y estado **Disponible**. | [Completar] |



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
| **2 – Huawei MatePad 11** | **HU01** | **≈ 190.4 (186.2–192.2)** | **≈ 16.7 (11.0–16.7)** | No medido | No identificado |
| **2 – Huawei MatePad 11** | **HU03** | **≈ 201.1 (185.4–201.8)** | **≈ 15.5 (10.8–17.3)** | No medido | No identificado |
| **2 – Huawei MatePad 11** | **HU06** | **≈ 193.5 (178.6–221.5)** | **≈ 12.1 (6.3–19.6)** | No medido | No identificado |
| **2 – Huawei MatePad 11** | **HU08** | **≈ 289.0 (281.9–297.4)** | **≈ 13.1 (12.7–13.5)** | No medido |  No identificado |
| **2 – Huawei MatePad 11** | **HU11** | **≈ 289.7 (266.9–315.3)** | **≈ 16.6 (14.7–17.3)** | No medido |  No identificado |
| **3 – [Modelo]** | HU01 | — | — | — | — |
| **3 – [Modelo]** | HU03 | — | — | — | — |
| **3 – [Modelo]** | HU06 | — | — | — | — |
| **3 – [Modelo]** | HU08 | — | — | — | — |
| **3 – [Modelo]** | HU11 | — | — | — | — |
 
### 5.2. Análisis de consumo de memoria

**Dispositivo 1: Redmi Note 13 Pro.**

- **HU01:** al cargar el catálogo de álbumes, la memoria crece desde alrededor de 100 MB hasta una **lectura de 198 MB** cercana al segundo 11. La categoría **Graphics alcanza 68.6 MB** en ese punto; las imágenes y recursos de interfaz podrían contribuir al incremento. Posteriormente se observa alrededor de **189.7 MB**.
- **HU03:** la grabación comienza con memoria relativamente alta (aproximadamente **188 MB**) y muestra una reducción hacia **157.3 MB**. El máximo puede incluir recursos de la pantalla de álbumes que ya estaba cargada antes de pulsar Artistas.
- **HU06:** el consumo parte de aproximadamente **151 MB**, aumenta temporalmente a una **lectura de 169.9 MB** en el segundo 13.592 y retorna cerca de **151.2 MB**. En el punto inspeccionado se registraron 24.1 MB Java, 45.8 MB Native y 29.8 MB Graphics, entre otras categorías.
- **HU08:** durante el flujo de agregar una canción, la memoria oscila y presenta un máximo **visual aproximado de 200 MB**; la lectura de cierre visible es **174.6 MB**.
- **HU11:** durante la asociación de un álbum se observan varias oscilaciones, con un máximo estimado de **205–210 MB** y una lectura final de **185.4 MB**.

**Hallazgo preliminar:** HU11 registra el mayor máximo de memoria estimado, seguido de HU08 y HU01. Sin embargo, cada escenario parte de pantallas diferentes y puede retener datos anteriores. **Ninguna de estas gráficas, por sí sola, demuestra una fuga de memoria**. Se recomienda analizar objetos retenidos con Heap Dump si el consumo crece al repetir la navegación.

**Dispositivo 2: HUAWEI MatePad 11.**

- **HU01:** máximos entre **186,2 y 192,2 MB**; mediana **190,4 MB**. El proceso y su caché ya existían: no es una medición de arranque limpio.
- **HU03:** máximos entre **185,4 y 201,8 MB**; mediana **201,1 MB**. El proceso conserva recursos de las pantallas anteriores.
- **HU06:** máximos entre **178,6 y 221,5 MB**; mediana **193,5 MB**. En la primera repetición se ve un pico y una caída posterior; eso no demuestra por sí solo una fuga ni una optimización.
- **HU08:** máximos entre **281,9 y 297,4 MB**; mediana **289,0 MB**. La memoria aumenta durante el formulario y disminuye al cerrarlo; el álbum pasa de cero a tres canciones entre repeticiones.
- **HU11:** máximos entre **266,9 y 315,3 MB**; mediana **289,7 MB**. El mayor pico individual de esta tablet aparece en HU11; la colección pasa de cero a tres álbumes.

Los formularios de HU08 y HU11 concentran los mayores máximos observados en la tablet. Estas sesiones no incluyen GC normalizado ni análisis de objetos retenidos: **no prueban fuga ni ahorro de memoria causado por las optimizaciones**.

**Dispositivo 3:** [Añadir observaciones y comparación.]  
**Comparación entre dispositivos:** [Completar cuando existan los tres conjuntos.]

### 5.3. Análisis de CPU y tiempos de respuesta

En el dispositivo 1 se estimaron picos de CPU de **≈ 40% (HU01), ≈ 30% (HU03), ≈ 20% (HU06), ≈ 25% (HU08) y ≈ 20% (HU11)**. Son picos **transitorios** del área `App` en Live Telemetry; las gráficas muestran descensos después de la actividad. No se atribuyen a métodos concretos porque no se realizó una traza de métodos o System Trace.

Los picos de **HU08** y **HU11** representan el flujo completo del formulario (apertura, escritura, selección y guardado), no exclusivamente el tiempo de la acción Guardar.

**Dispositivo 2:** las medianas de los máximos de CPU App son **16,7 % en HU01**, **15,5 % en HU03**, **12,1 % en HU06**, **13,1 % en HU08** y **16,6 % en HU11**. Proceden de las muestras de los `.asdb`, sin sumar Others ni hilos. No representan promedios de CPU ni tiempo exclusivo del hilo principal; el Profiler agrega carga al proceso. Sin System Trace o traza de métodos en estas sesiones no se atribuyen los picos a métodos concretos. Las tres canciones y las tres asociaciones se confirmaron en la app y en el backend; **no se midió tiempo E2E**.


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

### 6.2. Dispositivo 2 – HUAWEI MatePad 11
 
**Android:** 12 (API 31), HarmonyOS 3.0.0  
**Modelo:** DBY-W09  
**Fecha:** 09/11/2026

Las capturas muestran la repetición 2 de cada historia. Los valores de las observaciones son la mediana de los máximos de las tres repeticiones, extraídos de las exportaciones originales de Live Telemetry.

#### HU01 – Catálogo de álbumes
<img width="70%" alt="Live Telemetry HU01, Huawei MatePad 11, repetición 2" src="https://github.com/user-attachments/assets/77e84174-5c5a-481e-9b85-77667942e154" />

**Observación:** memoria máxima de 190,4 MB y CPU App máxima de 16,7 % (medianas de tres repeticiones); sin ANR identificado en los registros conservados. La primera repetición tiene cobertura de Logcat limitada.

#### HU03 – Listado de artistas

<img width="70%" alt="Live Telemetry HU03, Huawei MatePad 11, repetición 2" src="https://github.com/user-attachments/assets/d93b4a30-55f0-45e5-ba9b-1cb65cc476f6" />

**Observación:** memoria máxima de 201,1 MB y CPU App máxima de 15,5 % (medianas de tres repeticiones); advertencias de carga de imágenes y StrictMode, sin ANR identificado en los registros conservados.

#### HU06 – Detalle de coleccionista

<img width="70%" alt="Live Telemetry HU06, Huawei MatePad 11, repetición 2" src="https://github.com/user-attachments/assets/dba80aee-f155-4d55-ac3c-bd53500a175e" />

**Observación:** memoria máxima de 193,5 MB y CPU App máxima de 12,1 % (medianas de tres repeticiones); se confirmó el contacto y las secciones de Manolo Bellon. Se registraron advertencias de imágenes y StrictMode, sin ANR identificado en los registros conservados.

#### HU08 – Asociar canción
<img width="70%" alt="Live Telemetry HU08, Huawei MatePad 11, repetición 2" src="https://github.com/user-attachments/assets/5c5541d4-fa62-4b56-a38b-59a36d4c8a1e" />

**Observación:** memoria máxima de 289,0 MB y CPU App máxima de 13,1 % (medianas de tres repeticiones); las tres canciones se confirmaron en la app y el backend. Glide registró un modelo nulo después del guardado; tiempo E2E no medido.

#### HU11 – Agregar álbum a coleccionista
<img width="70%" alt="Live Telemetry HU11, Huawei MatePad 11, repetición 2" src="https://github.com/user-attachments/assets/39e7ebfc-e14b-4908-baab-73bc9c1533d9" />

**Observación:** memoria máxima de 289,7 MB y CPU App máxima de 16,6 % (medianas de tres repeticiones); las tres asociaciones por 150 y estado Disponible se confirmaron en la app y el backend. Se registraron advertencias de imágenes y StrictMode; tiempo E2E no medido.

### 6.3. Dispositivo 3 – [Modelo]
 
**Android/API:** Android 12 / API 31; HarmonyOS 3.0.0.  
**Fecha y versión de Vinilos:** 09/11/2026; APK debug sobre base `1911e49` más cambios locales, identificado por SHA-256 en 4.1.

| HU | Enlace a captura de CPU/memoria | Enlace a Logcat | Enlace a `.asdb` | Observaciones |
|---|---|---|---|---|
| HU01 | [Agregar] | [Agregar] | [Agregar] | [Completar] |
| HU03 | [Agregar] | [Agregar] | [Agregar] | [Completar] |
| HU06 | [Agregar] | [Agregar] | [Agregar] | [Completar] |
| HU08 | [Agregar] | [Agregar] | [Agregar] | [Completar] |
| HU11 | [Agregar] | [Agregar] | [Agregar] | [Completar] |

> **A los compañeros:** guardar nuevas imágenes en `evidencias/[Nombre-del-dispositivo]/` y enlazarlas desde esta sección. Cambiar los textos `[Agregar]` por rutas relativas reales; no es necesario modificar las secciones de los demás.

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
| `UntaggedSocketViolation` con trazas por Glide / HttpURLConnection | Huawei MatePad 11 / HU01, HU03, HU06, HU11 | [Crear tras revisar el transporte de imágenes] | Por revisar |
| `LeakedClosableViolation` con trazas por Inflater / GzipSource / Glide | Huawei MatePad 11 / HU01, HU03, HU06, HU11 | [Crear tras reproducir y confirmar causa] | En investigación |
| Fallos de carga de Glide; `Received null model` después de guardar canciones | Huawei MatePad 11 / varias HU; modelo nulo en las tres HU08 | [Crear si se reproduce defecto visual] | Por verificar |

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
