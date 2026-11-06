  # Planificación y Recursos - Sprint 2

## 1. Duración de la iteración de pruebas

En esta sección se presenta la duración y planificación de las actividades de pruebas correspondientes al Sprint 2 de MobileVynils, el cual tendrá una duración de 2 semanas, desde el 2 de noviembre hasta el 15 de noviembre de 2026.

Durante este periodo, el equipo de cuatro desarrolladores Full Stack se enfocará en el diseño y ejecución de pruebas E2E manuales y automatizadas con Espresso para las nuevas historias de usuario (HU08, HU03, HU04, HU13, HU14, HU05, HU06 y HU11). También ejecutará pruebas de regresión sobre las funcionalidades del Sprint 1 (HU01, HU02 y HU07), para asegurar que no se introduzcan daños colaterales. Además, perfilará el desempeño de la aplicación (CPU, memoria, red y ANRs) en al menos tres dispositivos físicos Android diferentes, desde la versión Android 5.0 (Lollipop).

A continuación, se presenta la distribución de actividades y el tiempo estimado por persona:

| Semana | Fase | Actividad principal | Tipo de prueba | Horas/Persona |
|---|---|---|---|---|
| 1 | Planeación y preparación | Definición de escenarios E2E para las nuevas HU, criterios de aceptación, actualización del dataset de BackVynils (artistas, premios y coleccionistas), configuración de entornos, preparación de los dispositivos físicos y del Android Profiler. | Diseño y preparación de pruebas | 1 h |
| 1 | Pruebas de álbumes y artistas | Validación de HU08 (asociar tracks a un álbum), HU03 (listado de artistas) y HU04 (detalle de artista), verificando formularios, navegación, visualización de información y manejo de errores. | E2E manual y automatizada | 2 h |
| 2 | Pruebas de premios | Validación de HU13 (crear premios) y HU14 (agregar un premio a un artista), verificando campos obligatorios, restricciones por rol y actualización del detalle del artista. | E2E manual y automatizada | 2 h |
| 2 | Pruebas de coleccionistas | Validación de HU05 (listado de coleccionistas), HU06 (detalle de coleccionista) y HU11 (agregar un álbum a un coleccionista), verificando navegación, visualización de información, asociación de álbumes y manejo de errores. | E2E manual y automatizada | 2 h |
| 2 | Perfilamiento de desempeño | Perfilamiento de las historias de usuario de los Sprints 1 y 2 en al menos 3 dispositivos físicos: consumo de CPU, memoria y red, detección de ANRs y fugas de memoria, y verificación de las micro-optimizaciones. | Pruebas de desempeño | 2 h |
| 2 | Regresión y aceptación | Reejecución de la suite E2E de Espresso (HU01, HU02, HU07 y nuevas HU), validación en diferentes versiones de Android, identificación de defectos y verificación de correcciones. | E2E manual, automatizada y regresión | 2 h |
| 2 | Cierre de pruebas | Consolidación de resultados, registro de evidencias, reporte del perfilamiento y elaboración del informe de ejecución de pruebas. | Validación final de escenarios E2E | 1 h |
| **Total** | | | | **12 h/persona** |

Tabla 1. Distribución de Actividades

Las pruebas se ejecutarán progresivamente durante las dos semanas, permitiendo identificar y corregir defectos a medida que se incorporan las funcionalidades. La regresión continua en GitHub Actions se mantiene activa desde el inicio de la ejecución para evitar una regresión tipo big-bang al final del sprint. La distribución detallada del esfuerzo se presentará en la sección 2.5.

## 3. Recursos Humanos

El equipo de MobileVynils está conformado por cuatro desarrolladores Full Stack, quienes asumirán las actividades de diseño, implementación, automatización y ejecución de pruebas, el perfilamiento de desempeño de la aplicación, así como la identificación y seguimiento de defectos.

Dado que todas las actividades de pruebas serán realizadas por el equipo existente, no se contempla la contratación de personal ni la asignación de presupuesto adicional para recursos humanos. La siguiente tabla presenta los integrantes, sus responsabilidades y los costos de contratación contemplados. La distribución del tiempo de trabajo se detallará en la sección 2.5.

| Integrante | Perfil | Responsabilidades | Disponibilidad | Costo de contratación (USD) |
|---|---|---|---|---|
| Yoimar Moreno Bertel | Desarrollador Full Stack | Coordinación y ejecución de pruebas, pipeline de CI/CD y métricas de regresión | Disponible | 0 |
| Manfred Ariel Martínez Bastos | Desarrollador Full Stack | Pruebas funcionales, validación de API y dataset de pruebas | Disponible | 0 |
| Daniela Mesa | Desarrolladora Full Stack | Automatización con Espresso y configuración de entornos de pruebas | Disponible | 0 |
| Jhon Jairo Rincón | Desarrollador Full Stack | Pruebas funcionales, validación de componentes y perfilamiento en dispositivos físicos | Disponible | 0 |
| **Total** | 4 desarrolladores | Equipo de pruebas | 4 disponibles | **0 USD** |

Tabla 3. Roles, experiencia y responsabilidades

## 4. Recursos Computacionales

Para la ejecución de la estrategia de pruebas de MobileVynils en el Sprint 2 se utilizarán los computadores personales de los cuatro integrantes, al menos tres dispositivos móviles Android físicos diferentes y herramientas gratuitas de desarrollo, automatización, análisis estático, perfilamiento y gestión de pruebas.

Las pruebas se realizarán principalmente en entornos locales, utilizando emuladores y dispositivos físicos para validar el funcionamiento de la aplicación en diferentes versiones de Android, desde Android 5.0 (Lollipop). Asimismo, se utilizarán herramientas para ejecutar pruebas unitarias, funcionales, de API, E2E y de desempeño, junto con GitHub para la gestión del código y el seguimiento de defectos.

A continuación, se presentan los recursos computacionales contemplados, separados en hardware y software/servicios:

**Hardware**

| Recurso | Cantidad | Uso en pruebas | Presupuesto (USD) |
|---|---|---|---|
| Computadores personales | 4 | Desarrollo, ejecución y depuración de pruebas | 0 |
| Dispositivos móviles Android físicos | 3 (mínimo) | Ejecución de pruebas manuales y perfilamiento de desempeño en dispositivos con diferentes versiones de Android y capacidades de hardware | 0 |
| Emuladores Android (AVD) | Según versión a validar | Ejecución de pruebas en diferentes versiones de Android, desde Android 5.0 (API 21) | 0 |
| **Subtotal** | | | **0 USD** |

Tabla 4. Recursos computacionales de hardware

**Software y servicios**

| Recurso | Cantidad | Uso en pruebas | Presupuesto (USD) |
|---|---|---|---|
| Android Studio | 4 instalaciones | Entorno de desarrollo y ejecución de las pruebas | 0 |
| JUnit | Incluido en el proyecto Android | Pruebas unitarias de ViewModels, repositorios, validaciones y lógica de la aplicación | 0 |
| Espresso | Incluido en el proyecto Android | Pruebas E2E automatizadas de los flujos de las historias de usuario y regresión | 0 |
| Android Profiler | Incluido en Android Studio | Perfilamiento de CPU, memoria, red y energía de las historias de usuario | 0 |
| Android Lint | Incluido en Android Studio | Análisis estático y detección de oportunidades de micro-optimización | 0 |
| Docker y BackVynils | Entorno local | Ejecución del backend (API REST) y de la base de datos de pruebas | 0 |
| GitHub y GitHub Actions | 1 repositorio | Control de versiones, integración continua y ejecución automática de las pruebas | 0 |
| GitHub Issues y Wiki | 1 repositorio | Registro de defectos, resultados, evidencias y reportes de perfilamiento | 0 |
| **Subtotal** | | | **0 USD** |

Tabla 5. Recursos computacionales de software y servicios

**Total recursos computacionales: 0 USD**

## 5. Recursos Económicos para la contratación de servicios/personal

Para la estrategia de pruebas, no está permitido contratar servicios de outsourcing para ningún tipo de prueba, ya sea exploratoria, regresión, ejecución o diseño. Toda la definición, implementación y ejecución de pruebas será realizada exclusivamente por el equipo interno compuesto por 4 ingenieros.

| Concepto | Monto (USD) |
|---|---|
| Outsourcing (regresión / exploratoria) | 0 |

Tabla 6. Recursos Económicos

## 6. Distribución de Esfuerzo

_Por completar: patrón de carga de las dos semanas (2 al 8 y 9 al 15 de noviembre de 2026), fechas límite por funcionalidad y horas por persona._ Convenciones: I1=Yoimar, I2=Daniela, I3=Manfred, I4=Jhon.

| Sem | Fase | Actividades principales | TNT aplicado | Horas |
|---|---|---|---|---|
| 1 | Planeación y setup | _Por completar._ | _Por completar_ | I1: _h_.<br>I2: _h_.<br>I3: _h_.<br>I4: _h_. |
| _N_ | Ejec. FC-05 | FC-05 Consultar el listado de artistas (HU03). _Por completar._ | _Por completar_ → OBJ-01 | I1: _h_.<br>I2: _h_.<br>I3: _h_.<br>I4: _h_. |
| _N_ | Ejec. FC-06 | FC-06 Consultar el detalle de un artista (HU04). _Por completar._ | _Por completar_ → OBJ-02 | I1: _h_.<br>I2: _h_.<br>I3: _h_.<br>I4: _h_. |
| _N_ | Ejec. FC-07 | FC-07 Consultar el listado de coleccionistas (HU05). _Por completar._ | _Por completar_ → OBJ-03 | I1: _h_.<br>I2: _h_.<br>I3: _h_.<br>I4: _h_. |
| _N_ | Ejec. FC-08 | FC-08 Consultar el detalle de un coleccionista (HU06). _Por completar._ | _Por completar_ → OBJ-04 | I1: _h_.<br>I2: _h_.<br>I3: _h_.<br>I4: _h_. |
| _N_ | Ejec. FC-09 | FC-09 Crear premios (HU13). _Por completar._ | _Por completar_ → OBJ-05 | I1: _h_.<br>I2: _h_.<br>I3: _h_.<br>I4: _h_. |
| _N_ | Ejec. FC-10 | FC-10 Agregar un premio a un artista (HU14). _Por completar._ | _Por completar_ → OBJ-06 | I1: _h_.<br>I2: _h_.<br>I3: _h_.<br>I4: _h_. |
| _N_ | Ejec. FC-11 | FC-11 Agregar un álbum a un coleccionista (HU11). _Por completar._ | _Por completar_ → OBJ-07 | I1: _h_.<br>I2: _h_.<br>I3: _h_.<br>I4: _h_. |
| 2 | Aceptación y regresión | Reejecución de la suite E2E de Espresso. Checklist de aceptación de HU03, HU04, HU05, HU06, HU13, HU14 y HU11. Regresión de HU01, HU02, HU07 y HU08. Ejecución en la matriz de emuladores y dispositivo físico. Cierre de incidencias. | Checklist de aceptación, Regresión E2E Espresso, Regresión manual → OBJ-01 a OBJ-08 | I1: _h_.<br>I2: _h_.<br>I3: _h_.<br>I4: _h_. |
| 2 | Cierre | Consolidación de métricas: escenarios ejecutados, tasa de aprobación y defectos abiertos por severidad. Informe de ejecución del Sprint 2. Registro de evidencias. Matriz de trazabilidad entre objetivos, historias y casos. | N/A | I1: _h_.<br>I2: _h_.<br>I3: _h_.<br>I4: _h_. |
| **Total** | | _Por completar._ | OBJ-01 a OBJ-08 | I1: _h_.<br>I2: _h_.<br>I3: _h_.<br>I4: _h_. |

Tabla 7. Distribución de esfuerzo

_Por completar: diagrama de GANTT del Sprint 2._

<p align="center">
  <em>Figura 1. Diagrama de GANTT Sprint 2.</em>
</p>
