# Planificación y Recursos - Sprint 3

## 1. Duración de la iteración de pruebas

En esta sección se presenta la duración y planificación de las actividades de pruebas correspondientes al Sprint 3 de MobileVynils, el cual tendrá una duración de 2 semanas, desde el 16 hasta el 29 de noviembre de 2026.

Durante este periodo, el equipo de cuatro desarrolladores Full Stack se enfocará en el diseño y ejecución de pruebas E2E manuales y automatizadas con Espresso, y en pruebas de API, para validar las historias HU09 (comentar un álbum), HU15 (agregar un álbum a un artista), HU12 (agregar músicos a una banda) y HU10 (agregar artistas favoritos a un coleccionista), que suman 14 puntos de historia. Al ser el último sprint del proyecto, se incluye además una regresión completa sobre todas las historias implementadas, con el fin de verificar que las nuevas funcionalidades no introduzcan daños colaterales en las ya entregadas en los Sprints 1 y 2.

Adicionalmente, en este sprint se realizarán pruebas de reconocimiento (aleatorias y de exploración sistemática), el perfilamiento del desempeño de la aplicación en diferentes dispositivos físicos y una revisión de accesibilidad con Accessibility Scanner. Todas las pruebas se ejecutarán sobre dispositivos y emuladores con Android 5.0 (Lollipop, API 21) o superior.

A continuación, se presenta la distribución de actividades y el tiempo estimado por persona:

| Semana | Fase | Actividad principal | Tipo de prueba | Horas/Persona |
|---|---|---|---|---|
| 1 | Planeación y preparación | Definición de escenarios E2E y criterios de aceptación de HU09, HU15, HU12 y HU10, actualización del inventario de casos de prueba, preparación de datos de prueba en BackVynils y selección de los dispositivos físicos para perfilamiento. | Diseño y preparación de pruebas | 1 h |
| 1 | Pruebas de comentarios y álbumes de artistas | Validación de HU09 (comentar un álbum) y HU15 (agregar un álbum a un artista), verificando formularios, campos obligatorios, calificación, mensajes de confirmación y actualización del detalle del álbum y del artista. | E2E manual y automatizada (Espresso), API | 2 h |
| 2 | Pruebas de asociaciones | Validación de HU12 (agregar músicos a una banda) y HU10 (agregar artistas favoritos a un coleccionista), verificando selección de elementos, restricciones de asociación, prevención de duplicados y actualización de la información en pantalla. | E2E manual y automatizada (Espresso), API | 2 h |
| 2 | Pruebas de reconocimiento | Ejecución de pruebas aleatorias con Monkey y de exploración sistemática de la aplicación, registrando fallos, cierres inesperados y ANRs. | Reconocimiento aleatorio y exploración sistemática | 1 h |
| 2 | Perfilamiento de desempeño | Medición de uso de CPU, memoria y red con Android Studio Profiler en cada historia de usuario, en diferentes dispositivos físicos, para identificar fugas de memoria, ANRs y oportunidades de micro-optimización. | Pruebas de desempeño | 1 h |
| 2 | Revisión de accesibilidad | Análisis de todas las pantallas con Accessibility Scanner y verificación con TalkBack: descripciones de contenido, tamaño de áreas táctiles, contraste de color y etiquetas en formularios. | Pruebas de accesibilidad | 1 h |
| 2 | Regresión final y aceptación | Reejecución de los escenarios E2E de todas las historias implementadas (HU01 a HU15), validación en diferentes versiones de Android desde la 5.0, identificación de defectos y verificación de correcciones. | E2E manual, automatizada y regresión | 3 h |
| 2 | Cierre de pruebas | Consolidación de resultados de E2E, reconocimiento, perfilamiento y accesibilidad, registro de defectos como issues, registro de evidencias y elaboración del informe final de ejecución de pruebas. | Validación final de escenarios E2E | 1 h |
| **Total** | | | | **12 h/persona** |

Tabla 1. Distribución de Actividades

Las pruebas se ejecutarán progresivamente durante las dos semanas, permitiendo identificar y corregir defectos a medida que se incorporan las funcionalidades. La distribución detallada del esfuerzo se presentará en la sección 2.5.

## 2. Recursos Humanos

El equipo de MobileVynils está conformado por cuatro desarrolladores Full Stack, quienes asumirán las actividades de diseño, implementación, automatización y ejecución de pruebas, así como la identificación y seguimiento de defectos.

Dado que todas las actividades de pruebas serán realizadas por el equipo existente, no se contempla la contratación de personal ni la asignación de presupuesto adicional para recursos humanos. La siguiente tabla presenta los integrantes, sus responsabilidades y los costos de contratación contemplados. La distribución del tiempo de trabajo se detallará en la sección 2.5.

| Integrante | Perfil | Responsabilidades | Disponibilidad | Costo de contratación (USD) |
|---|---|---|---|---|
| Yoimar Moreno Bertel | Desarrollador Full Stack | Coordinación y ejecución de pruebas | Disponible | 0 |
| Manfred Ariel Martínez Bastos | Desarrollador Full Stack | Pruebas funcionales y validación de API | Disponible | 0 |
| Daniela Mesa | Desarrolladora Full Stack | Automatización y configuración de entornos de pruebas | Disponible | 0 |
| Jhon Jairo Rincón | Desarrollador Full Stack | Pruebas funcionales y validación de componentes | Disponible | 0 |
| **Total** | 4 desarrolladores | Equipo de pruebas | 4 disponibles | **0 USD** |

Tabla 2. Roles, experiencia y responsabilidades

## 3. Recursos Computacionales

Para la ejecución de la estrategia de pruebas de MobileVynils se utilizarán los computadores personales de los cuatro integrantes, dispositivos móviles Android y herramientas gratuitas de desarrollo, automatización y gestión de pruebas.

Las pruebas se realizarán principalmente en entornos locales, utilizando emuladores y dispositivos físicos para validar el funcionamiento de la aplicación en diferentes versiones de Android, desde Android 5.0 (API 21). Asimismo, se utilizarán herramientas para ejecutar pruebas unitarias, funcionales, de API, E2E, de reconocimiento, de desempeño y de accesibilidad, junto con GitHub para la gestión del código y seguimiento de defectos.

A continuación, se presentan los recursos computacionales contemplados:

| Recurso | Cantidad | Uso en pruebas | Presupuesto (USD) |
|---|---|---|---|
| Computadores personales | 4 | Desarrollo, ejecución y depuración de pruebas | 0 |
| Dispositivos móviles Android | Según disponibilidad | Ejecución de pruebas manuales, perfilamiento de desempeño y revisión de accesibilidad en dispositivos físicos | 0 |
| Android Studio y emuladores | 4 instalaciones | Desarrollo y ejecución de pruebas en diferentes versiones de Android, desde la 5.0 (API 21) | 0 |
| Docker y BackVynils | Entorno local | Ejecución del backend y base de datos de pruebas | 0 |
| Herramientas de pruebas unitarias | Según necesidad | Validación de componentes y lógica de la aplicación | 0 |
| Espresso | Según necesidad | Automatización de flujos E2E de la aplicación móvil y suite de regresión | 0 |
| Herramientas de pruebas de API | Según necesidad | Validación de peticiones, respuestas y servicios REST | 0 |
| Monkey (ADB) | Según necesidad | Pruebas de reconocimiento aleatorias | 0 |
| Herramienta de exploración sistemática | Según necesidad | Pruebas de reconocimiento por exploración sistemática de las pantallas de la aplicación | 0 |
| Android Studio Profiler | 4 instalaciones | Perfilamiento de CPU, memoria y red en dispositivos físicos | 0 |
| Accessibility Scanner y TalkBack | Según disponibilidad | Revisión de accesibilidad de las pantallas de la aplicación | 0 |
| GitHub y GitHub Actions | 1 repositorio | Control de versiones, integración continua y automatización de pruebas | 0 |
| GitHub Issues y Wiki | 1 repositorio | Registro de defectos, resultados y evidencias de pruebas | 0 |
| **Total** | | | **0 USD** |

Tabla 3. Recursos Computacionales

## 4. Distribución de Esfuerzo

La ejecución de los casos de cada funcionalidad la realiza una sola persona: la responsable de esa historia. HU09 corresponde a Yoimar, HU12 a Daniela, HU15 a Manfred y HU10 a Jhon. La regresión del Sprint 2 sigue el mismo criterio: HU03 y HU13 Yoimar, HU05 Daniela, HU04 y HU14 Manfred, y HU06 y HU11 Jhon. El perfilamiento, la accesibilidad, Monkey, RIP y el cierre no dependen de una sola historia y se reparten para que cada persona cierre en 12 h. La semana 1 (16–22 de noviembre de 2026) cubre el setup y las cuatro historias del sprint. La semana 2 (23–29 de noviembre) cubre el perfilamiento, la accesibilidad, las pruebas aleatorias y sistemáticas, la regresión y el cierre. El 16 de noviembre es el setup de las cuatro personas. Entre el 17 y el 20 de noviembre cada responsable ejecuta su historia, en paralelo. Yoimar incluye en HU09 la combinación con HU08 en los dos órdenes (CP-HU09-07). Daniela recorre primero el integrante y después el álbum. Manfred recorre primero el álbum y después el integrante. El 23 de noviembre es el perfilamiento. El 24 es la accesibilidad. El 25 son Monkey y RIP. El 26 y el 27 es la regresión del Sprint 2. El cierre es el 29 de noviembre de 2026.

Convenciones: I1=Yoimar, I2=Daniela, I3=Manfred, I4=Jhon.

Cada persona: 12 h. Total: 4 × 12 h = 48 h.

| Sem | Fase | Actividades principales | TNT aplicado | I1 Yoimar | I2 Daniela | I3 Manfred | I4 Jhon | Total |
|---|---|---|---|---|---|---|---|---|
| 1 | Planeación y setup | Inventario de CP-HU09, CP-HU15, CP-HU12 y CP-HU10, criterios de aceptación y preparación del entorno de cada responsable. Android Studio, emuladores API 21 y API 37, dispositivo físico, Docker con BackVynils y dataset de álbumes, comentarios, músicos, bandas y coleccionistas. Pipeline de GitHub Actions para unitarias, detekt y la regresión ya integrada. | Generación de datos | 1 h. Pipeline CI/CD. | 1 h. Entorno Espresso y emuladores. | 1 h. Dataset BackVynils. | 1 h. Dispositivo físico. | 4 h |
| 1 | Ejec. HU09 | HU09 Comentar un álbum (CP-HU09-01 a CP-HU09-08, 8 escenarios E2E). Yoimar ejecuta publicación con autor, campos obligatorios, texto en blanco, cancelar y cerrar, fallo de red con un solo reintento, visitante sin botón, recreación de la hoja, comentario y canción en los dos órdenes, y el nombre del autor al volver a entrar. Unitarias y contrato de POST /albums/:id/comments, coleccionista inexistente y rating fuera de rango. | PE, Unitario, E2E Espresso, Integración API | 5 h. Unitarias, API y E2E de HU09. | 0 h | 0 h | 0 h | 5 h |
| 1 | Ejec. HU12 | HU12 Agregar músicos a una banda (CP-HU12-46 a CP-HU12-59, 14 escenarios E2E). Daniela ejecuta el alta del integrante, la persistencia al reabrir, integrantes no elegibles, músico de otra banda, búsqueda, cierre sin escribir, visitante, detalle de músico, banda vacía, recreación, cambio de rol, reintento de carga, corte de red al agregar y músico borrado durante la elección. Al cerrar, agrega el álbum de esa banda (orden HU12 y luego HU15). Integración POST /bands/:bandId/musicians/:musicianId. | PE, Unitario, E2E Espresso, Integración API | 0 h | 5 h. Unitarias, API y E2E de HU12. | 0 h | 0 h | 5 h |
| 1 | Ejec. HU15 | HU15 Agregar un álbum a un artista (CP-HU15-01 a CP-HU15-10, 8 escenarios E2E). Manfred ejecuta la asociación a músico y a banda, álbumes propios y ajenos bloqueados, búsqueda, recreación y cierre sin escribir, visitante, álbum ocupado por otro artista, artista eliminado y reintento de carga. Al cerrar, agrega un integrante a esa banda (orden HU15 y luego HU12). Integración POST /musicians/:id/albums/:albumId y POST /bands/:id/albums/:albumId. | PE, Unitario, E2E Espresso, Integración API | 0 h | 0 h | 5 h. Unitarias, API y E2E de HU15. | 0 h | 5 h |
| 1 | Ejec. HU10 | HU10 Agregar artistas favoritos a un coleccionista (PE-87 a PE-91, CP-HU10-01 a CP-HU10-05). Jhon ejecuta músico y banda en el mismo coleccionista, favorito ya agregado, búsqueda sin coincidencias y cierre, fallo de red con un solo reintento, y error al abrir el selector con la selección conservada tras recrear. Contrato de los dos POST, incluido repetir el mismo par. Integración POST /collectors/:collectorId/musicians/:musicianId y POST /collectors/:collectorId/bands/:bandId. | PE, Unitario, E2E Espresso, Integración API | 0 h | 0 h | 0 h | 5 h. Unitarias, API y E2E de HU10. | 5 h |
| 2 | Perfilamiento | CPU, memoria y red de HU09, HU15, HU12 y HU10, con la misma semilla y sin reiniciar el proceso entre historias. Mediana de tres repeticiones. Metas: arranque en frío menor a 2 s en API 37 y a 3 s en API 21, menos del 5 % de cuadros con jank, menos de 5 MB tras 10 ciclos de lista a detalle y APK de release menor a 15 MB. Daniela mide en emuladores API 21 y API 37. Manfred mide las peticiones de las dos asociaciones. Jhon repite la medición en dispositivo físico. | Perfilamiento y análisis estático | 0 h | 2 h. Profiler en emuladores API 21 y API 37. | 1 h. Red de HU15 y HU12. | 1 h. Profiler en dispositivo físico. | 4 h |
| 2 | Accesibilidad | Accessibility Scanner en las pantallas nuevas de cada historia. Recorrido con TalkBack del flujo de comentar, agregar álbum, agregar integrante y agregar favorito. AccessibilityChecks.enable() en la suite Espresso, con espresso-accessibility en el catálogo. | Scanner, TalkBack y AccessibilityChecks | 1 h. AccessibilityChecks y Scanner/TalkBack de HU09. | 1 h. Scanner y TalkBack de HU12. | 1 h. Scanner y TalkBack de HU15. | 1 h. Scanner y TalkBack de HU10. | 4 h |
| 2 | Aleatorias y sistemáticas | Monkey con tres semillas en API 21 y en API 37: adb shell monkey -p co.edu.uniandes.vinilos --throttle 200 -v 2000. Cualquier crash o ANR queda como defecto. RIP sobre el APK de release, con el grafo de estados y la cobertura de pantallas. | Monkey y RIP | 1 h. Script y registro de crashes. | 1 h. Monkey en emuladores API 21 y API 37. | 1 h. RIP y grafo de estados. | 1 h. Monkey en dispositivo físico. | 4 h |
| 2 | Aceptación y regresión | Cada responsable reejecuta las historias que tuvo en el Sprint 2 y confirma el checklist de la historia nueva que ejecutó. Yoimar reejecuta HU03 y HU13. Daniela reejecuta HU05. Manfred reejecuta HU04 y HU14. Jhon reejecuta HU06 y HU11. La suite de unitarias corre en GitHub Actions. Las E2E se reejecutan en API 21 y API 37. | Checklist de aceptación y regresión E2E | 2 h. HU03, HU13 y checklist de HU09. | 1 h. HU05 y checklist de HU12. | 2 h. HU04, HU14 y checklist de HU15. | 2 h. HU06, HU11 y checklist de HU10. | 7 h |
| 2 | Cierre | Consolidación de métricas: escenarios ejecutados, tasa de aprobación y defectos abiertos por severidad. Informe de ejecución del Sprint 3, reporte de perfilamiento, evidencias de accesibilidad y resultado de Monkey y RIP. Matriz de trazabilidad entre historias y casos. | N/A | 2 h. Métricas y matriz. | 1 h. Evidencias de Espresso y CI. | 1 h. Incidencias de API. | 1 h. Reporte de perfilamiento en dispositivo físico. | 5 h |
| **Total** | | Semana 1: 24 h. Semana 2: 24 h. Cada persona cierra la iteración con 12 h. | HU09, HU15, HU12, HU10, perfilamiento, accesibilidad, Monkey/RIP y regresión | 12 h | 12 h | 12 h | 12 h | 48 h |

Tabla 4. Distribución de esfuerzo

Con esta tabla se arma el diagrama de Gantt del Sprint 3. Cada fila es una barra, con el setup el 16 de noviembre, las cuatro historias entre el 17 y el 20, el perfilamiento el 23, la accesibilidad el 24, Monkey y RIP el 25, la regresión el 26 y el 27, y el cierre el 29.

<img width="90%" alt="gantt-sprint3" src="https://github.com/user-attachments/assets/f5901bc4-d0f3-48df-9ddc-f4622d525617" />

<em>Figura 1. Diagrama de GANTT Sprint 3.</em>