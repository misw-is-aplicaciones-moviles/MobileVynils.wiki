
# Objetivos y Enfoque de Pruebas: Sprint 3

## 1. Introducción

La estrategia de pruebas del Sprint 3 de **MobileVynils** verifica las funcionalidades de escritura que amplían el MVP: comentar álbumes, asociar álbumes a artistas, agregar músicos a bandas y agregar artistas favoritos a coleccionistas. También comprueba que las funcionalidades de los sprints anteriores sigan operando y evalúa la estabilidad, la accesibilidad y el desempeño de la aplicación.

Los objetivos siguen el enfoque **SMART** (específicos, medibles, alcanzables, relevantes y delimitados en el tiempo), para que su cumplimiento pueda verificarse y seguirse durante la iteración.

---

## 2. Objetivos de pruebas

Los objetivos cubren las cuatro historias de usuario del sprint ([FC-12 a FC-15](Contexto-Sprint-3)), la regresión de los sprints anteriores y las pruebas de reconocimiento, accesibilidad y desempeño previstas en la [planificación](Planificacion-y-Recursos-Sprint-3).

| Código | Objetivo | Alcance |
|---|---|---|
| OBJ-01 | Comentar un álbum | HU09 |
| OBJ-02 | Agregar un álbum a un artista | HU15 |
| OBJ-03 | Agregar músicos a una banda | HU12 |
| OBJ-04 | Agregar artistas favoritos a un coleccionista | HU10 |
| OBJ-05 | Componentes transversales y regresión de los Sprints 1 y 2 | Navegación, conexión, almacenamiento, roles y FC-01 a FC-11 |
| OBJ-06 | Ejecutar pruebas de reconocimiento | Toda la aplicación |
| OBJ-07 | Evaluar la accesibilidad | Pantallas de los Sprints 1 a 3 |
| OBJ-08 | Perfilar el desempeño de la aplicación | Historias de usuario de los Sprints 1 a 3 |

### 2.1. OBJ-01: Comentar un álbum

Verificar que el Coleccionista pueda publicar un comentario con autor, valoración y texto, y verlo en el detalle del álbum, mediante el 100 % de los escenarios de HU09.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Validar la publicación con coleccionista, valoración de 1 a 5 y texto; los campos obligatorios; la cancelación sin escritura; el nombre del autor al volver a consultar el álbum; la conservación de la hoja al recrear la pantalla; el error de conexión con reintento; la convivencia con las canciones de HU08 y la ausencia de la acción para el Visitante. |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU09 del [inventario](Inventario-de-Pruebas-Sprint-3), con una tasa de aprobación del 100 % y sin defectos bloqueantes o altos abiertos al cierre. |
| **Alcanzable** | Se cuenta con `POST /albums/:albumId/comments`, `GET /collectors` para identificar al autor y el detalle del álbum de HU02. |
| **Relevante** | Permite registrar la opinión de los coleccionistas sobre los álbumes del catálogo. |
| **Temporal** | Finalizar las pruebas E2E de HU09 a más tardar el 22 de noviembre de 2026. |

### 2.2. OBJ-02: Agregar un álbum a un artista

Verificar que el Coleccionista pueda asociar un álbum disponible a un músico o una banda, y que la asociación se refleje en las pantallas que la muestran, mediante el 100 % de los escenarios de HU15.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Validar la asociación a ambos tipos de artista; el bloqueo de álbumes propios y de otros artistas; la revalidación antes de confirmar; la búsqueda y la selección al recrear la pantalla; la cancelación sin escritura; los errores de carga y de artista inexistente; la actualización del detalle, del listado de Artistas, del catálogo de HU01 y del selector de HU11, y la ausencia de la acción para el Visitante. |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU15 del [inventario](Inventario-de-Pruebas-Sprint-3), con una tasa de aprobación del 100 % y sin defectos bloqueantes o altos abiertos al cierre. |
| **Alcanzable** | Se cuenta con `POST /musicians/:musicianId/albums/:albumId`, `POST /bands/:bandId/albums/:albumId` y el detalle del artista de HU04. |
| **Relevante** | Mantiene completa la relación entre los álbumes y sus intérpretes. |
| **Temporal** | Finalizar las pruebas E2E de HU15 a más tardar el 22 de noviembre de 2026. |

### 2.3. OBJ-03: Agregar músicos a una banda

Verificar que el Coleccionista pueda agregar un músico a una banda respetando que un músico pertenezca a una sola banda, mediante el 100 % de los escenarios de HU12.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Validar la incorporación, incluido el primer integrante de una banda vacía; el bloqueo de los integrantes actuales y el aviso para músicos de otra banda; la actualización del detalle y del listado de Artistas; la búsqueda y la selección al recrear la pantalla; el cierre sin escritura; los errores y el resultado incierto, y la ausencia de la acción para el Visitante y en el detalle de un músico. |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU12 del [inventario](Inventario-de-Pruebas-Sprint-3), con una tasa de aprobación del 100 % y sin defectos bloqueantes o altos abiertos al cierre. |
| **Alcanzable** | Se cuenta con `POST /bands/:bandId/musicians/:musicianId`, `GET /musicians` y el detalle de banda de HU04. |
| **Relevante** | Mantiene actualizada la composición de las bandas. |
| **Temporal** | Finalizar las pruebas E2E de HU12 a más tardar el 26 de noviembre de 2026. |

### 2.4. OBJ-04: Agregar artistas favoritos a un coleccionista

Verificar que el Coleccionista pueda agregar un músico o una banda a los favoritos de un coleccionista y verlo en su detalle, mediante el 100 % de los escenarios de HU10.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Validar la búsqueda y la selección de ambos tipos de artista; el bloqueo de los favoritos actuales; la actualización de "Artistas favoritos · N" y la conservación de los favoritos y álbumes anteriores; la cancelación sin escritura; los errores sin anunciar una asociación no confirmada, y la ausencia de la acción para el Visitante. |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU10 del [inventario](Inventario-de-Pruebas-Sprint-3), con una tasa de aprobación del 100 % y sin defectos bloqueantes o altos abiertos al cierre. |
| **Alcanzable** | Se cuenta con `POST /collectors/:collectorId/musicians/:musicianId`, `POST /collectors/:collectorId/bands/:bandId` y el detalle del coleccionista de HU06. |
| **Relevante** | Permite registrar los gustos musicales de cada coleccionista. |
| **Temporal** | Finalizar las pruebas E2E de HU10 a más tardar el 26 de noviembre de 2026. |

### 2.5. OBJ-05: Componentes transversales y regresión de los Sprints 1 y 2

Comprobar que las funcionalidades FC-01 a FC-11 sigan operando después de integrar las historias del Sprint 3, y que las operaciones combinadas conserven ambos resultados.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Validar la navegación, la selección y el cambio de rol, el manejo de errores de conexión y el almacenamiento local, y las combinaciones HU08 + HU09, HU12 + HU15, HU15 con HU01, HU03 y HU11, y HU10 con HU05 y HU06. |
| **Medible** | Ejecutar la suite E2E automatizada completa en API 21 y API 37 después de cada integración en `develop` y sobre la versión candidata, con una tasa de aprobación del 100 % y sin cierres inesperados. Cada ejecución registra el commit del APK utilizado. |
| **Alcanzable** | Se cuenta con la suite E2E de los sprints anteriores, BackVynils local con su semilla y los emuladores del proyecto. |
| **Relevante** | Evita que las nuevas escrituras alteren la consulta, la creación o la navegación ya entregadas. |
| **Temporal** | Completar la regresión sobre la versión candidata antes del cierre de la iteración, el 28 de noviembre de 2026. |

### 2.6. OBJ-06: Ejecutar pruebas de reconocimiento

Detectar cierres inesperados y ANR mediante pruebas aleatorias y de exploración sistemática de la aplicación.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Ejecutar Monkey con 2 000 eventos y tres semillas en API 21 y API 37, y la exploración sistemática con Firebase Robo sobre el APK candidato de entrega, identificando versión, hash y commit. |
| **Medible** | Cero cierres inesperados y cero ANR en todas las ejecuciones. Cada hallazgo se registra como issue con la semilla o los pasos para reproducirlo, y la exploración se documenta con su grafo de estados y la cobertura de pantallas. |
| **Alcanzable** | Se cuenta con Monkey en ADB, Firebase Test Lab para Robo y los emuladores del proyecto. |
| **Relevante** | Encuentra fallos en secuencias de uso que los escenarios definidos no recorren. |
| **Temporal** | Finalizar las pruebas de reconocimiento a más tardar el 28 de noviembre de 2026. |

**Seguimiento de ejecución:** el [reporte de Firebase Robo](Reporte-de-exploracion-sistematica-Sprint-3) documenta la exploración de **3.0.0**, completada con **SUCCESS** el 23/11/2026 en Pixel 5 / API 30, con mapa, capturas y registros publicados. Se conserva la ejecución 2.0.0 como antecedente. Las pruebas aleatorias conservan su seguimiento independiente.

### 2.7. OBJ-07: Evaluar la accesibilidad

Comprobar que las pantallas puedan usarse con lectores de pantalla y que cumplan las pautas de etiquetas, contraste y áreas táctiles.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Revisar cada pantalla con Accessibility Scanner y recorrer con TalkBack el flujo principal de cada historia del Sprint 3, verificando etiquetas, orden del foco, contraste y áreas táctiles de al menos 48 dp. |
| **Medible** | El 100 % de las pantallas revisadas, cada hallazgo registrado con su corrección o justificación, y cero hallazgos sin resolver en etiquetas y áreas táctiles al cierre. |
| **Alcanzable** | Se cuenta con Accessibility Scanner, TalkBack y los dispositivos y emuladores del proyecto. |
| **Relevante** | Permite que la aplicación sea utilizable por personas con discapacidad visual o motriz. |
| **Temporal** | Finalizar la revisión de accesibilidad a más tardar el 28 de noviembre de 2026. |

### 2.8. OBJ-08: Perfilar el desempeño de la aplicación

Medir el consumo de recursos en los flujos de las tres iteraciones y verificar que las nuevas historias no lo degraden.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Medir CPU, memoria y red con Android Studio Profiler, y detectar ANR y fugas de memoria, en las historias de los Sprints 1 a 3 sobre dispositivos físicos. |
| **Medible** | Reportar la mediana de tres repeticiones por escenario y compararla con las metas del [Sprint 2](Objetivos-y-Enfoque-de-Pruebas-Sprint-2): arranque en frío menor a 2 s en API 37 y a 3 s en API 21, menos del 5 % de cuadros con jank en las listas, menos de 5 MB de diferencia de memoria tras 10 ciclos de lista a detalle, ninguna petición duplicada y APK de release menor a 15 MB. |
| **Alcanzable** | Se cuenta con Android Studio Profiler, Android Lint y los dispositivos físicos indicados en la [planificación](Planificacion-y-Recursos-Sprint-3). |
| **Relevante** | Evita que las nuevas escrituras introduzcan bloqueos, fugas o consumos excesivos. |
| **Temporal** | Finalizar el perfilamiento y publicar sus resultados antes del cierre de la iteración, el 28 de noviembre de 2026. |

## 3. Enfoque de pruebas

El enfoque de pruebas del Sprint 3 se concentra en la validación funcional de HU09, HU15, HU12 y HU10: comentar álbumes, agregar álbumes a artistas, incorporar músicos a bandas y agregar artistas favoritos a coleccionistas. Se comprueban los flujos exitosos, las entradas inválidas, las restricciones por rol, la conservación del estado, los errores de conexión y la consistencia de los datos después de las operaciones de escritura.

Las pruebas siguen la pirámide de pruebas: la lógica se verifica mediante pruebas unitarias; la comunicación entre componentes, la persistencia y los contratos HTTP se comprueban mediante pruebas de integración; y los recorridos completos se validan con Espresso y comprobaciones manuales. La aceptación se determina contrastando los resultados con los criterios de cada historia.

La regresión incluye las funcionalidades de los sprints anteriores y las combinaciones HU08 + HU09, HU12 + HU15, la actualización de HU01, HU03 y HU11 después de HU15, y la consistencia de HU05 y HU06 después de HU10.

Como complemento, se contemplan pruebas de reconocimiento aleatorio con Android Monkey, exploración sistemática con Firebase Robo Test, revisión de accesibilidad y análisis de desempeño. La estrategia describe las actividades seleccionadas; su ejecución y cumplimiento se acreditan mediante los reportes correspondientes.

### 3.1. Técnicas de pruebas

- Pruebas manuales basadas en escenarios. Permiten comprobar los resultados visibles, la navegación y el comportamiento ante errores mediante recorridos definidos desde la interfaz.
- Listas de verificación de aceptación. Relacionan los criterios de cada historia con sus escenarios, resultados y evidencias, permitiendo identificar condiciones pendientes.
- Particiones de equivalencia. Organizan las entradas y estados en grupos válidos e inválidos: comentarios completos o incompletos; valoraciones válidas o fuera del rango; álbumes libres, propios o de otro artista; músicos libres, integrantes actuales o pertenecientes a otra banda; y artistas ya agregados o disponibles como favoritos.
- Análisis de valores límite. Comprueba las valoraciones de HU09 en los extremos del rango de 1 a 5 y su rechazo fuera de ese intervalo en la capa correspondiente. También verifica listas y secciones con cero, uno y varios elementos. No se presuponen límites de longitud de texto que no estén definidos en los requisitos.
- Transiciones de estado y secuencias de interacción. Verifican carga, selección, confirmación, cancelación, error, reintento y resultado incierto. Incluyen recreación de la actividad, cambios de rol, confirmaciones repetidas y cambios de disponibilidad entre la selección y el envío.
- Pruebas automatizadas con fakes y MockWebServer. Permiten controlar respuestas exitosas, errores HTTP, datos inválidos y fallos de transporte, comprobando las solicitudes enviadas y evitando reenvíos automáticos que puedan duplicar operaciones.
- Pruebas E2E automatizadas con Espresso. Validan los recorridos completos desde la interfaz. Cuando corresponde, se consulta el backend para contrastar las relaciones almacenadas con lo mostrado en pantalla.
- Reejecución de escenarios de regresión. Comprueba las funcionalidades existentes después de integrar cambios o corregir defectos, incluyendo la convivencia de operaciones sobre una misma entidad.
- Reconocimiento aleatorio con Android Monkey. Genera eventos pseudoaleatorios desde puntos de inicio definidos. Se conservan semillas, configuración, eventos informados y registros para analizar interrupciones, cierres y ANR.
- Exploración sistemática con Firebase Robo Test. Recorre la interfaz automáticamente y permite analizar las pantallas y acciones alcanzadas mediante los artefactos generados. La cobertura de historias se determina revisando esos resultados.
- Revisión de accesibilidad. Combina recorridos con TalkBack, análisis con Accessibility Scanner y comprobaciones de etiquetas, foco, contraste, selección perceptible y áreas táctiles.
- Perfilamiento y análisis estático. Utiliza Android Studio Profiler para observar los recursos disponibles y Android Lint para identificar problemas del código y los recursos. Las mediciones de arranque, jank o retención de memoria requieren procedimientos específicos adicionales.

### 3.3. Tipos de pruebas

Las pruebas funcionales contemplan escenarios positivos, negativos y de recuperación.

Las positivas verifican que los comentarios y las asociaciones válidas se registren y se reflejen en las pantallas relacionadas. Las negativas comprueban campos incompletos, restricciones por rol, elementos no disponibles, identidades inexistentes y fallos de conexión. Los escenarios mixtos verifican la transición entre un error y su recuperación, sin anunciar resultados no confirmados ni duplicar escrituras.

Las pruebas de regresión comprueban que las funcionalidades de los sprints anteriores y las nuevas operaciones combinadas conserven sus resultados después de los cambios.

Las pruebas de reconocimiento buscan problemas de estabilidad y navegación mediante secuencias aleatorias y exploración sistemática. Sus resultados no sustituyen las comprobaciones funcionales de Espresso.

Las pruebas no funcionales incluyen accesibilidad y desempeño, relacionadas con OBJ-07 y OBJ-08. La ausencia de errores en una ejecución no demuestra ausencia de ANR, fugas de memoria o problemas de accesibilidad en otras condiciones.

<h2>4. Matriz TNT: Técnicas, Niveles y Tipos</h2>

Nivel | Tipo | Técnica | Alcance de validación
-- | -- | -- | --
Unitario | Funcional: positivo, negativo y mixto | Particiones de equivalencia y valores límite | Validar los datos del comentario, la valoración, las identidades y las reglas de disponibilidad de álbumes, músicos y favoritos. HU09, HU15, HU12 y HU10.
Unitario | Funcional: positivo, negativo y mixto | Transiciones de estado con dependencias controladas | Comprobar selección, búsqueda, restauración, cancelación, roles, confirmaciones repetidas, reintentos y resultados inciertos. HU09, HU15, HU12 y HU10.
Integración | Funcional: positivo y negativo | Contratos HTTP con MockWebServer | Verificar rutas, métodos, cuerpos, respuestas, errores HTTP, respuestas inválidas y fallos de transporte de las nuevas operaciones. HU09, HU15, HU12 y HU10.
Integración | Funcional: positivo y negativo | Pruebas seleccionadas contra BackVynils real | Contrastar los contratos y las relaciones almacenadas mediante fixtures propios en un entorno de pruebas. El alcance se identifica por clase y ejecución.
Integración | Funcional y regresión | Pruebas de Room, migraciones y consistencia de caché | Comprobar persistencia, autores de comentarios, conservación de datos y actualización o invalidación de resúmenes después de las escrituras.
Sistema | Funcional: positivo, negativo y mixto | E2E automatizadas con Espresso | Ejecutar los escenarios del inventario de HU09, HU15, HU12 y HU10, verificando interfaz y, cuando corresponda, datos del backend.
Sistema | Funcional: positivo, negativo y mixto | Recorridos manuales basados en escenarios | Complementar los escenarios automatizados con verificaciones visuales y condiciones de uso registradas en el inventario.
Aceptación | Funcional: positivo y negativo | Checklist de criterios de aceptación | Relacionar los criterios de HU09, HU15, HU12 y HU10 con sus escenarios, resultados y evidencias.
Sistema | Regresión funcional | Reejecución de escenarios automatizados y manuales | Comprobar las historias de los Sprints 1 y 2 y las nuevas funcionalidades integradas, en las configuraciones Android seleccionadas.
Sistema | Regresión e interacción entre funcionalidades | Escenarios combinados con Espresso | Verificar HU08 + HU09, HU12 + HU15, HU15 con HU01, HU03 y HU11, y HU10 con HU05 y HU06. Registrar el orden de las operaciones probado.
Sistema | Reconocimiento aleatorio y estabilidad | Android Monkey | Explorar secuencias pseudoaleatorias desde distintos roles y pantallas. Registrar semilla, eventos, configuración, cierres, ANR e interrupciones del entorno.
Sistema | Reconocimiento sistemático y navegación | Firebase Robo Test | Explorar la interfaz y documentar pantallas, acciones y transiciones alcanzadas a partir de los reportes, capturas y videos disponibles.
Sistema | No funcional: accesibilidad | TalkBack, Accessibility Scanner y checklist manual | Revisar etiquetas, orden del foco, contraste, áreas táctiles, fuente ampliada y percepción de estados en las pantallas seleccionadas.
Sistema | No funcional: desempeño | Perfilamiento y mediciones específicas | Registrar CPU, memoria y las demás métricas efectivamente medidas, indicando dispositivo, escenario, repeticiones y método. Comparar únicamente mediciones equivalentes con OBJ-08.
Componentes y recursos | Análisis estático complementario | Android Lint y detekt | Identificar problemas de código y recursos. Sus resultados complementan las pruebas dinámicas y no acreditan por sí solos accesibilidad, ausencia de ANR o ausencia de fugas.


<p><strong>Nota:</strong> positivo y negativo describen las condiciones de los escenarios. Se utiliza <strong>mixto</strong> para los que combinan error y recuperación. La selección de una técnica en esta matriz no significa que todas sus ejecuciones estén completadas.</p>

## 5. Registro y seguimiento de resultados

Los resultados se documentan en el repositorio y se enlazan desde la Wiki, manteniendo trazabilidad entre historia de usuario, escenario, script, ejecución y evidencia.

Cada ejecución registra, según corresponda:

- Fecha, commit y versión o identificación del APK.
- Dispositivo, versión de Android y configuración del backend.
- Clases o escenarios ejecutados.
- Pruebas exitosas, fallidas y omitidas, diferenciando los resultados de una historia de los de la suite completa.
- Reportes originales de Gradle, XML, salidas de instrumentación, logs, capturas y videos.
- Para Monkey, semilla, punto de inicio, configuración y eventos solicitados e informados.
- Para Robo, configuración de la ejecución y pantallas o historias alcanzadas según los artefactos disponibles.
- Para accesibilidad y desempeño, procedimiento, condiciones, resultados y limitaciones.

Los defectos de la aplicación se registran como GitHub Issues, incluyendo comportamiento esperado y observado, pasos o configuración de reproducción, evidencias y entorno. Los fallos del backend, del emulador o de la infraestructura se distinguen de los defectos de Vinilos.

Después de una corrección se repiten los escenarios afectados y la regresión pertinente. Los intentos fallidos o interrumpidos se conservan junto con sus repeticiones; una ejecución omitida o inconclusa no se presenta como exitosa.

Los archivos almacenados únicamente en carpetas locales no se consideran evidencias publicadas. Antes del cierre se verifica que los enlaces de la Wiki sean accesibles para el equipo y los evaluadores.

## 6. Documentación relacionada

- Contexto del Sprint 3: descripción de la aplicación y alcance funcional.
- Arquitectura del Sprint 3: diagramas de clases, componentes y paquetes.
- Inventario de pruebas del Sprint 3: escenarios y trazabilidad por historia.
- Planificación y recursos del Sprint 3: cronograma, recursos y distribución del esfuerzo.
- Reportes y scripts de pruebas del Sprint 3: scripts, resultados y evidencias de ejecución.