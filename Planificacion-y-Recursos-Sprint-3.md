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