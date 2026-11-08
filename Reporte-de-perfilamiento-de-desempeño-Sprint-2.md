
# Reporte de Perfilamiento de Desempeño: Sprint 2

**Proyecto:** Vinilos  
**Iteración:** Sprint 2  
**Equipo:** [Nombre del equipo]  
**Fecha:** [DD/MM/AAAA]   

---

## 1. Objetivo

Evaluar el desempeño de la aplicación Vinilos durante la ejecución de las cinco historias de usuario implementadas en los sprints 1 y 2.

El perfilamiento busca analizar el consumo de memoria, la utilización de CPU, los tiempos de respuesta y la presencia de posibles bloqueos o errores ANR (Application Not Responding).

Las pruebas se realizan en tres dispositivos Android físicos diferentes, con el propósito de identificar variaciones de rendimiento asociadas a las características de hardware y software.

## 2. Historias de usuario evaluadas

Las siguientes historias de usuario forman parte del alcance del perfilamiento:

| ID | Historia de usuario | Escenario evaluado |
|---|---|---|
| HU01 | [Nombre de la HU] | [Acciones realizadas] |
| HU02 | [Nombre de la HU] | [Acciones realizadas] |
| HU03 | [Nombre de la HU] | [Acciones realizadas] |
| HU04 | [Nombre de la HU] | [Acciones realizadas] |
| HU05 | [Nombre de la HU] | [Acciones realizadas] |

Cada historia será evaluada en los tres dispositivos físicos definidos para las pruebas.

## 3. Entorno de pruebas

### 3.1. Dispositivos utilizados

| Característica | Dispositivo 1 | Dispositivo 2 | Dispositivo 3 |
|---|---|---|---|
| Marca y modelo | [Completar] | [Completar] | [Completar] |
| Versión de Android | [Completar] | [Completar] | [Completar] |
| Memoria RAM | [Completar] | [Completar] | [Completar] |
| Procesador | [Completar] | [Completar] | [Completar] |
| Responsable | [Integrante] | [Integrante] | [Integrante] |

**Nota:** Todos los dispositivos utilizados corresponden a equipos físicos y no a emuladores.

### 3.2. Herramientas utilizadas

| Herramienta | Propósito |
|---|---|
| Android Studio Memory Profiler | Medición del consumo de memoria |
| Android Studio CPU Profiler | Análisis del uso de CPU |
| Android Studio System Trace | Identificación de bloqueos y operaciones costosas |
| Logcat | Identificación de errores y posibles ANRs |

> Ajustar la lista de acuerdo con las herramientas realmente utilizadas.

## 4. Metodología de perfilamiento

Para cada dispositivo se ejecutaron los escenarios correspondientes a las cinco historias de usuario.

### Procedimiento

1. Instalar y ejecutar la versión de Vinilos seleccionada.
2. Conectar el dispositivo físico a Android Studio.
3. Iniciar el perfilamiento de memoria y CPU.
4. Ejecutar las acciones correspondientes a cada historia de usuario.
5. Registrar el consumo máximo de memoria, uso de CPU y tiempo de respuesta.
6. Verificar si se presentan bloqueos, cierres inesperados o ANRs.
7. Guardar las capturas y resultados obtenidos.

### Condiciones de ejecución

| Condición | Configuración |
|---|---|
| Versión de la aplicación | [Completar] |
| Tipo de compilación | [Debug / Release / Profileable] |
| Conexión a internet | [Wi-Fi / Datos móviles] |
| Repeticiones por escenario | [Número] |
| Estado inicial | [Inicio en frío / caliente] |
| Estado de caché | [Completar] |

### Métricas evaluadas

- **Memoria:** consumo máximo de memoria de la aplicación (MB).
- **CPU:** porcentaje máximo de utilización durante la ejecución.
- **Tiempo de respuesta:** tiempo necesario para completar la acción evaluada (ms).
- **ANR:** presencia o ausencia de bloqueos que generen errores Application Not Responding.

**Criterio de medición:** [Indicar el tipo de memoria, cómo se calcula el porcentaje de CPU y cómo se mide el tiempo de respuesta. Mantener el mismo criterio en todos los dispositivos.]

## 5. Resultados del perfilamiento

A continuación se presentan los resultados de las cinco historias de usuario en los tres dispositivos.

### 5.1. Resultados por dispositivo e historia

| Dispositivo | Historia | Memoria máxima (MB) | CPU máxima (%) | Tiempo (ms) | ANR |
|---|---|---|---|---|---|
| Dispositivo 1 | HU01 | - | - | - | - |
| Dispositivo 1 | HU02 | - | - | - | - |
| Dispositivo 1 | HU03 | - | - | - | - |
| Dispositivo 1 | HU04 | - | - | - | - |
| Dispositivo 1 | HU05 | - | - | - | - |
| Dispositivo 2 | HU01 | - | - | - | - |
| Dispositivo 2 | HU02 | - | - | - | - |
| Dispositivo 2 | HU03 | - | - | - | - |
| Dispositivo 2 | HU04 | - | - | - | - |
| Dispositivo 2 | HU05 | - | - | - | - |
| Dispositivo 3 | HU01 | - | - | - | - |
| Dispositivo 3 | HU02 | - | - | - | - |
| Dispositivo 3 | HU03 | - | - | - | - |
| Dispositivo 3 | HU04 | - | - | - | - |
| Dispositivo 3 | HU05 | - | - | - | - |

### 5.2. Análisis de consumo de memoria

[Describir los resultados observados. Identificar qué historias presentaron mayor consumo, diferencias entre dispositivos y posibles incrementos anormales de memoria.]

### 5.3. Análisis de CPU y tiempos de respuesta

[Explicar qué funcionalidades generaron mayores picos de CPU o tiempos de respuesta y qué diferencias se presentaron entre los dispositivos.]

### 5.4. Análisis de ANRs y estabilidad

[Indicar si se observaron bloqueos del hilo principal, ANRs, cierres inesperados u otros problemas de estabilidad.]

## 6. Evidencias del perfilamiento

Se adjuntan capturas y/o trazas obtenidas durante las pruebas realizadas en cada dispositivo.

### 6.1. Dispositivo 1 – [Modelo]

**Responsable:** [Integrante]

**Evidencia de memoria:**

![Memoria dispositivo 1](URL_IMAGEN)

**Evidencia de CPU:**

![CPU dispositivo 1](URL_IMAGEN)

**Observaciones:**

[Resumen del comportamiento de la aplicación al ejecutar las cinco historias de usuario.]

### 6.2. Dispositivo 2 – [Modelo]

**Responsable:** [Integrante]

**Evidencia de memoria:**

![Memoria dispositivo 2](URL_IMAGEN)

**Evidencia de CPU:**

![CPU dispositivo 2](URL_IMAGEN)

**Observaciones:**

[Resumen del comportamiento de la aplicación al ejecutar las cinco historias de usuario.]

### 6.3. Dispositivo 3 – [Modelo]

**Responsable:** [Integrante]

**Evidencia de memoria:**

![Memoria dispositivo 3](URL_IMAGEN)

**Evidencia de CPU:**

![CPU dispositivo 3](URL_IMAGEN)

**Observaciones:**

[Resumen del comportamiento de la aplicación al ejecutar las cinco historias de usuario.]

> Se pueden adjuntar capturas adicionales o enlaces a trazas para respaldar los resultados de cada HU.

## 7. Optimizaciones y mejoras de desempeño

Durante el desarrollo de los sprints 1 y 2 se aplicaron las siguientes prácticas para mejorar el rendimiento de la aplicación.

| HU | Problema u oportunidad | Optimización implementada | Evidencia (PR / Código) |
|---|---|---|---|
| [HU] | [Descripción] | [Mejora realizada] | [Enlace] |
| [HU] | [Descripción] | [Mejora realizada] | [Enlace] |
| [HU] | [Descripción] | [Mejora realizada] | [Enlace] |

### 7.1. Gestión de memoria

[Describir cómo se optimizó el uso de memoria. Por ejemplo, gestión eficiente de imágenes, liberación de recursos o uso adecuado del ciclo de vida de Android.]

### 7.2. Prevención de ANRs

[Explicar qué mecanismos se utilizaron para evitar operaciones costosas en el hilo principal, como corrutinas, Dispatchers o procesamiento asíncrono.]

### 7.3. Impacto de las optimizaciones

[Describir si las optimizaciones mejoraron el comportamiento de la aplicación. Incluir mediciones antes y después si están disponibles.]

## 8. Problemas identificados

Registrar cualquier defecto o comportamiento inesperado encontrado durante el perfilamiento.

| Problema | Dispositivo / HU | Issue de GitHub | Estado |
|---|---|---|---|
| [Descripción] | [Modelo / HU] | [Enlace] | [Estado] |
| [Descripción] | [Modelo / HU] | [Enlace] | [Estado] |

Si no se identificaron defectos, indicar que no se observaron problemas durante las pruebas ejecutadas.

## 9. Conclusiones

### Comportamiento general

[Describir cómo se comportó la aplicación durante las pruebas en los tres dispositivos.]

### Diferencias entre dispositivos

[Explicar las diferencias de memoria, CPU y tiempos de respuesta observadas. Relacionarlas con las características de hardware cuando exista evidencia suficiente.]

### Estabilidad y optimizaciones

[Indicar si se presentaron ANRs, qué prácticas de optimización se implementaron y qué resultados se observaron.]

### Conclusión final

[Resumir los principales hallazgos del perfilamiento y las oportunidades de mejora identificadas para futuras iteraciones.]
