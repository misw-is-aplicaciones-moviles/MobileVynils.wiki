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

La ejecución de los casos de cada funcionalidad la realiza una sola persona: la responsable de esa historia en los issues del repositorio. HU03 y HU13 corresponden a Yoimar, HU05 a Daniela, HU04 y HU14 a Manfred, y HU06 y HU11 a Jhon. La regresión del Sprint 1 sigue el mismo criterio: HU01 Yoimar, HU07 Daniela, HU02 Manfred y HU08 Jhon. El perfilamiento en emuladores y el cierre no dependen de una historia: Daniela concentra esas horas para equilibrar el esfuerzo. La semana 1 (2–8 de noviembre de 2026) cubre la planeación y las historias con límite el 8 de noviembre. La semana 2 (9–15 de noviembre) cubre HU06, HU11, el perfilamiento, la regresión y el cierre. El 2 de noviembre es el setup de las cuatro personas. Yoimar ejecuta FC-05 el 3 de noviembre y FC-09 el 6 de noviembre. Manfred ejecuta FC-06 el 4 de noviembre y FC-10 el 7 de noviembre. Daniela ejecuta FC-07 el 5 de noviembre. Esos objetivos cierran el 8 de noviembre. Jhon ejecuta FC-08 el 9 y el 10 de noviembre y FC-11 el 11 de noviembre. Daniela perfila en emuladores el 12 de noviembre y Jhon mide en dispositivo físico el mismo día. Cada persona reejecuta su historia del Sprint 1 el 13 y el 14 de noviembre, con la suite de Espresso en GitHub Actions desde el 3 de noviembre. El cierre es el 15 de noviembre de 2026. 

Convenciones: I1=Yoimar, I2=Daniela, I3=Manfred, I4=Jhon. 

Cada persona: 12 h. Total: 4 × 12 h = 48 h.

| Sem | Fase | Actividades principales | TNT aplicado | Horas (48 h) |
|---|---|---|---|---|
| 1 | Planeación y setup | Inventario de escenarios de FC-05 a FC-11, criterios de aceptación y preparación del entorno de cada responsable. Android Studio, emuladores API 21 y API 37, dispositivos físicos, Docker con BackVynils y dataset de músicos, bandas, premios y coleccionistas. Pipeline de GitHub Actions para unitarias y para la regresión de Espresso del Sprint 1. | Generación de datos | I1: 1 h (pipeline CI/CD).<br>I2: 1 h (entorno Espresso y emuladores).<br>I3: 1 h (dataset BackVynils).<br>I4: 1 h (dispositivos físicos).<br>4 h. |
| 1 | Ejec. FC-05 | FC-05 Consultar el listado de artistas (HU03, PE-51 a PE-62, 12 escenarios). Yoimar ejecuta orden por nombre, tipo y año, tercera línea, filtros Todos, Músicos y Bandas, conservación del filtro, error con reintento, datos guardados sin conexión y la misma lista para ambos roles. Integración `GET /musicians` y `GET /bands`. | PE, AVL, Unitario, E2E manual y Espresso, Integración API → OBJ-01 | I1: 4 h (unitarias, API y E2E de HU03).<br>I2: 0 h.<br>I3: 0 h.<br>I4: 0 h.<br>4 h. |
| 1 | Ejec. FC-06 | FC-06 Consultar el detalle de un artista (HU04, PE-34 a PE-39, 6 escenarios). Manfred ejecuta los datos de músico y de banda, álbumes, integrantes y premios, navegación y regreso, secciones vacías, cambio de rol y artista eliminado. Integración `GET /musicians/:id` y `GET /bands/:id`. | PE, Unitario, E2E Espresso, Integración API → OBJ-02 | I1: 0 h.<br>I2: 0 h.<br>I3: 4 h (unitarias, API y E2E de HU04).<br>I4: 0 h.<br>4 h. |
| 1 | Ejec. FC-07 | FC-07 Consultar el listado de coleccionistas (HU05, PE-45 a PE-50, 6 escenarios). Daniela ejecuta posición, iniciales, nombre, correo, resumen de álbumes y favoritos, orden, actualización, navegación al detalle y fallo de conexión con y sin datos guardados. Integración `GET /collectors`. | PE, AVL, Unitario, E2E Espresso, Integración API → OBJ-03 | I1: 0 h.<br>I2: 4 h (unitarias, API y E2E de HU05).<br>I3: 0 h.<br>I4: 0 h.<br>4 h. |
| 1 | Ejec. FC-09 | FC-09 Crear premios (HU13, PE-63 a PE-69, 7 escenarios). Yoimar ejecuta nombre, descripción y organización, campos con solo espacios, regreso al selector con el premio elegido, cancelación, un solo formulario ante toques repetidos y bloqueo si el resultado es incierto. Integración `POST /prizes` y `GET /prizes`. | PE, Unitario, E2E manual y Espresso, Integración API → OBJ-05 | I1: 4 h (unitarias, API y E2E de HU13).<br>I2: 0 h.<br>I3: 0 h.<br>I4: 0 h.<br>4 h. |
| 1 | Ejec. FC-10 | FC-10 Agregar un premio a un artista (HU14, PE-40 a PE-44, 5 escenarios). Manfred ejecuta búsqueda y selección, premios ya asignados, fecha obligatoria, asignación a músico y a banda, actualización del detalle, conservación al recrear la pantalla, cancelación y fallo de red. Integración `GET /prizes`, `POST /prizes/:prizeId/musicians/:musicianId` y `POST /prizes/:prizeId/bands/:bandId`. | PE, Unitario, E2E Espresso, Integración API → OBJ-06 | I1: 0 h.<br>I2: 0 h.<br>I3: 4 h (unitarias, API y E2E de HU14).<br>I4: 0 h.<br>4 h. |
| 2 | Ejec. FC-08 | FC-08 Consultar el detalle de un coleccionista (HU06, PE-27 a PE-33, 7 escenarios). Jhon ejecuta contacto, conteos, precio y estado de cada álbum, navegación, secciones vacías, acciones según el rol, coleccionista inexistente, reintento sin conexión y conservación al rotar. Integración `GET /collectors/:id` y `GET /collectors/:id/albums`. | PE, Unitario, E2E Espresso, Integración API → OBJ-04 | I1: 0 h.<br>I2: 0 h.<br>I3: 0 h.<br>I4: 4 h (unitarias, API y E2E de HU06).<br>4 h. |
| 2 | Ejec. FC-11 | FC-11 Agregar un álbum a un coleccionista (HU11). Jhon ejecuta la elección del álbum, el precio y el estado, la asociación al coleccionista correspondiente, la actualización del detalle, el error de conexión y la restricción del rol visitante. Integración `POST /collectors/:collectorId/albums/:albumId`. | PE, AVL, Unitario, E2E Espresso, Integración API → OBJ-07 | I1: 0 h.<br>I2: 0 h.<br>I3: 0 h.<br>I4: 4 h (unitarias, API y E2E de HU11).<br>4 h. |
| 2 | Perfilamiento | OBJ-09 sobre las historias de los Sprints 1 y 2: CPU, memoria y red, ANR, fugas tras ciclos de lista a detalle, peticiones duplicadas y Android Lint. Metas: arranque en frío menor a 2 s en API 37 y a 3 s en API 21, menos del 5 % de cuadros con jank, menos de 5 MB tras 10 ciclos y APK de release menor a 15 MB. Mediana de tres repeticiones. Daniela cubre los flujos de las siete historias y del Sprint 1 en emuladores. Jhon repite la medición en dispositivo físico. | Perfilamiento y análisis estático → OBJ-09 | I1: 0 h.<br>I2: 3 h (Profiler en emuladores API 21 y API 37, red y Lint).<br>I3: 0 h.<br>I4: 1 h (Profiler en dispositivo físico).<br>4 h. |
| 2 | Aceptación y regresión | Cada responsable reejecuta la historia que tiene asignada del Sprint 1 y confirma el checklist de las historias nuevas que ejecutó. Yoimar reejecuta HU01. Daniela reejecuta HU07. Manfred reejecuta HU02. Jhon reejecuta HU08. La suite E2E de Espresso corre en GitHub Actions. Se cubren los 26 escenarios PE-01 a PE-26, la regresión manual de validaciones y errores de HU07 y HU08, y los escenarios transversales de navegación, rol, conexión, almacenamiento y componentes compartidos. | Checklist de aceptación, Regresión E2E Espresso, Regresión manual → OBJ-08 | I1: 2 h (HU01 y checklist de HU03 y HU13).<br>I2: 2 h (HU07 y checklist de HU05).<br>I3: 2 h (HU02 y checklist de HU04 y HU14).<br>I4: 2 h (HU08 y checklist de HU06 y HU11).<br>8 h. |
| 2 | Cierre | Consolidación de métricas: escenarios ejecutados, tasa de aprobación y defectos abiertos por severidad. Informe de ejecución del Sprint 2 y reporte de perfilamiento. Registro de evidencias. Matriz de trazabilidad entre objetivos, historias y casos. | N/A | I1: 1 h (métricas).<br>I2: 2 h (informe, evidencias de Espresso y CI, y reporte de perfilamiento).<br>I3: 1 h (informe de incidencias de API).<br>I4: 0 h.<br>4 h. |
| **Total** | | Semana 1: 24 h. Semana 2: 24 h. Cada persona cierra la iteración con 12 h. | OBJ-01 a OBJ-09 | I1: 12 h.<br>I2: 12 h.<br>I3: 12 h.<br>I4: 12 h.<br>48 h. |

Tabla 7. Distribución de esfuerzo

Teniendo en cuenta la anterior tabla se genera un diagrama de GANTT con las actividades para ver de una manera gráfica la progresión a lo largo del Sprint 2 para esta estrategia de pruebas:

<p align="center">

   
<img width="1280" height="720" alt="gantt-sprint2" src="https://github.com/user-attachments/assets/3b151b74-6051-409c-84c5-8e910ed7a6a5" />
  <em>Figura 1. Diagrama de GANTT Sprint 2.</em>
</p>
