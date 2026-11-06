
# Objetivos y Enfoque de Pruebas: Sprint 2

## 1. Introducción

La estrategia de pruebas del Sprint 2 de **MobileVynils** tiene como propósito verificar el correcto funcionamiento de las funcionalidades de consulta de artistas y coleccionistas, de premios y de álbumes de un coleccionista, garantizando el cumplimiento de los criterios de aceptación establecidos para las historias de usuario seleccionadas.

Para orientar las actividades de validación, se definen objetivos bajo el enfoque **SMART** (específicos, medibles, alcanzables, relevantes y delimitados en el tiempo). Estos objetivos permiten establecer criterios verificables, medir los resultados obtenidos y realizar seguimiento al cumplimiento de las pruebas durante la iteración.

El enfoque de pruebas contempla principalmente la ejecución de pruebas funcionales de extremo a extremo (E2E), tanto manuales como automatizadas, complementadas con pruebas unitarias, de integración, aceptación y regresión, y con el perfilamiento de desempeño. De esta manera, se busca verificar el comportamiento de la aplicación desde la interacción del usuario hasta la comunicación con los servicios que soportan sus funcionalidades.

---

## 2. Objetivos de pruebas

Los objetivos definidos para el Sprint 2 se encuentran orientados a validar las siete historias de usuario relacionadas con artistas, premios y coleccionistas, los componentes transversales necesarios para su funcionamiento y el desempeño de la aplicación.

| Código | Objetivo | Alcance |
|---|---|---|
| OBJ-01 | Consultar el listado de artistas | HU03 |
| OBJ-02 | Consultar el detalle de un artista | HU04 |
| OBJ-03 | Consultar el listado de coleccionistas | HU05 |
| OBJ-04 | Consultar el detalle de un coleccionista | HU06 |
| OBJ-05 | Crear premios | HU13 |
| OBJ-06 | Agregar un premio a un artista | HU14 |
| OBJ-07 | Agregar un álbum a un coleccionista | HU11 |
| OBJ-08 | Componentes transversales y regresión del Sprint 1 | Navegación, conexión, almacenamiento, componentes compartidos y HU01, HU02, HU07 y HU08 |
| OBJ-09 | Perfilar el desempeño de la aplicación | Historias de usuario de los Sprints 1 y 2 |

### 2.1. OBJ-01: Consultar el listado de artistas

Verificar que la aplicación permita consultar en una sola lista a los músicos y las bandas, mostrando su información principal y gestionando adecuadamente los filtros por tipo y los problemas de conexión. Asimismo, se busca comprobar que ambos roles vean la misma lista, mediante la ejecución del 100 % de los escenarios de prueba definidos para HU03.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Validar el orden por nombre, el tipo y año de cada artista, la tercera línea con álbumes, integrantes o banda, los filtros Todos, Músicos y Bandas, la conservación del filtro al recrear la pantalla, el error con reintento, la consulta de datos guardados sin conexión, la actualización de la lista, la navegación al detalle y la ausencia de la acción de creación en ambos roles. |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU03 (PE-51 a PE-62), mediante pruebas E2E manuales y automatizadas, alcanzando una tasa de aprobación del 100 % y sin defectos bloqueantes o altos abiertos al cierre. |
| **Alcanzable** | Se cuenta con los endpoints `GET /musicians` y `GET /bands`, datos de prueba creados por cada escenario y el almacenamiento local de la lista. |
| **Relevante** | El listado es el punto de acceso a la información de los artistas y permite llegar a su detalle y a la asignación de premios. |
| **Temporal** | Finalizar las pruebas E2E de HU03 a más tardar el 8 de noviembre de 2026. |

### 2.2. OBJ-02: Consultar el detalle de un artista

Comprobar que la aplicación presente correctamente la información detallada de un músico o una banda, incluyendo sus álbumes, integrantes y premios. Adicionalmente, se busca verificar el manejo de secciones vacías y de artistas inexistentes, y la disponibilidad de acciones según el rol, mediante la ejecución del 100 % de los escenarios definidos para HU04.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Validar los datos de cada tipo de artista, la navegación hacia álbumes e integrantes y el regreso al origen, la conservación del estado al recrear la pantalla, las secciones vacías, el cambio de rol desde el detalle y la respuesta ante un artista eliminado. |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU04 (PE-34 a PE-39), mediante pruebas E2E automatizadas y las manuales que registre el inventario, alcanzando una tasa de aprobación del 100 % y sin defectos bloqueantes o altos abiertos al cierre. |
| **Alcanzable** | Se dispone de los endpoints `GET /musicians/:id` y `GET /bands/:id`, del listado de HU03 y de datos de prueba creados por cada escenario. |
| **Relevante** | Permite ampliar la información de cada artista y constituye la base para la asignación de premios. |
| **Temporal** | Finalizar las pruebas E2E de HU04 a más tardar el 8 de noviembre de 2026. |

### 2.3. OBJ-03: Consultar el listado de coleccionistas

Verificar que la aplicación permita consultar el listado de coleccionistas con sus datos principales, gestionando adecuadamente la actualización de la información y los fallos de conexión, con y sin datos guardados, mediante la ejecución del 100 % de los escenarios definidos para HU05.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Validar el número de posición, las iniciales, el nombre, el correo y el resumen de álbumes y favoritos, el orden por nombre, la ausencia de la acción de creación en ambos roles, la actualización de la lista, la navegación al detalle y el manejo de errores. |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU05 (PE-45 a PE-50), mediante pruebas E2E automatizadas y las manuales que registre el inventario, alcanzando una tasa de aprobación del 100 % y sin defectos bloqueantes o altos abiertos al cierre. |
| **Alcanzable** | Se cuenta con el endpoint `GET /collectors`, datos de prueba creados por cada escenario y el almacenamiento local de la lista. |
| **Relevante** | El listado es el punto de acceso a la información de los coleccionistas y permite llegar a su detalle. |
| **Temporal** | Finalizar las pruebas E2E de HU05 a más tardar el 8 de noviembre de 2026. |

### 2.4. OBJ-04: Consultar el detalle de un coleccionista

Comprobar que la aplicación presente el contacto, los artistas favoritos y los álbumes de un coleccionista con su precio y estado. Adicionalmente, se busca verificar la diferencia entre roles, las secciones vacías y la recuperación ante un coleccionista inexistente o una falla de conexión, mediante la ejecución del 100 % de los escenarios definidos para HU06.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Validar los datos de contacto, los conteos de favoritos y álbumes, el precio y el estado de cada álbum, la navegación a sus detalles, las secciones vacías, las acciones según el rol, la respuesta ante un coleccionista inexistente, el reintento sin conexión y la conservación del coleccionista al rotar. |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU06 (PE-27 a PE-33), mediante pruebas E2E automatizadas y las manuales que registre el inventario, alcanzando una tasa de aprobación del 100 % y sin defectos bloqueantes o altos abiertos al cierre. |
| **Alcanzable** | Se dispone de los endpoints `GET /collectors/:id` y `GET /collectors/:id/albums`, y del listado de HU05. |
| **Relevante** | Permite conocer los gustos musicales de cada coleccionista y constituye la base para agregarle álbumes. |
| **Temporal** | Finalizar las pruebas E2E de HU06 a más tardar el 15 de noviembre de 2026. |

### 2.5. OBJ-05: Crear premios

Validar que los usuarios con rol de coleccionista puedan crear premios desde la selección de premios de un artista, mediante un formulario que verifique sus campos obligatorios. Asimismo, se busca comprobar que el premio creado quede disponible para asignarlo y que un resultado incierto no permita duplicarlo, mediante la ejecución del 100 % de los escenarios definidos para HU13.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Verificar los errores por campo en nombre, descripción y organización, el tratamiento de los campos con solo espacios, el regreso al selector con el premio seleccionado, la cancelación sin escritura, la apertura de un solo formulario ante toques repetidos, el bloqueo ante un resultado incierto y la continuidad hasta la asignación al artista. |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU13 (PE-63 a PE-69), mediante pruebas E2E manuales y automatizadas, incluyendo las variantes de datos válidos e inválidos, creación exitosa y errores de conexión, alcanzando una tasa de aprobación del 100 % y sin defectos bloqueantes o altos abiertos al cierre. |
| **Alcanzable** | Se cuenta con los endpoints `POST /prizes` y `GET /prizes`, y con la pantalla "Elegir premio" de HU14 como punto de entrada. |
| **Relevante** | Permite incorporar premios que aún no existen en el catálogo y completar su asignación sin abandonar el flujo. |
| **Temporal** | Finalizar las pruebas E2E de HU13 a más tardar el 8 de noviembre de 2026. |

### 2.6. OBJ-06: Agregar un premio a un artista

Validar que los usuarios con rol de coleccionista puedan asignar un premio y su fecha de premiación a un músico o una banda, verificando que el detalle del artista se actualice sin duplicar la asignación. Para ello, se contempla la ejecución del 100 % de los escenarios definidos para HU14.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Verificar la búsqueda y selección del premio, el bloqueo de los premios ya asignados al artista, la fecha obligatoria, la asignación a ambos tipos de artista, la actualización del detalle, la conservación de las entradas al recrear la pantalla, la cancelación sin escritura y la recuperación ante un fallo de red. |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU14 (PE-40 a PE-44), mediante pruebas E2E automatizadas y las manuales que registre el inventario, alcanzando una tasa de aprobación del 100 % y sin defectos bloqueantes o altos abiertos al cierre. |
| **Alcanzable** | Se dispone de los endpoints `GET /prizes`, `POST /prizes/:prizeId/musicians/:musicianId` y `POST /prizes/:prizeId/bands/:bandId`, y del detalle del artista de HU04. |
| **Relevante** | Permite actualizar la información de los artistas y verificar la correcta relación entre cada premio y su artista. |
| **Temporal** | Finalizar las pruebas E2E de HU14 a más tardar el 8 de noviembre de 2026. |

### 2.7. OBJ-07: Agregar un álbum a un coleccionista

Validar que los usuarios con rol de coleccionista puedan agregar un álbum a un coleccionista indicando su precio y estado, verificando los valores permitidos y la actualización de sus álbumes. Para ello, se contempla la ejecución del 100 % de los escenarios que se definan para HU11.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Verificar la elección del álbum, la validación del precio y del estado, la asociación al coleccionista correspondiente, la actualización de su detalle, el manejo de errores y las restricciones por rol. |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU11, incluyendo las variantes de datos válidos e inválidos, asociación exitosa y errores de conexión, alcanzando una tasa de aprobación del 100 % y sin defectos bloqueantes o altos abiertos al cierre. |
| **Alcanzable** | Se cuenta con el endpoint `POST /collectors/:collectorId/albums/:albumId` y con el detalle del coleccionista de HU06. |
| **Relevante** | Permite a los coleccionistas registrar los álbumes que desean vender o intercambiar. |
| **Temporal** | Finalizar las pruebas E2E de HU11 a más tardar el 15 de noviembre de 2026. |

### 2.8. OBJ-08: Componentes transversales y regresión del Sprint 1

Validar el correcto funcionamiento de los componentes transversales de MobileVynils, incluyendo la navegación, conexión con servicios, almacenamiento local, componentes compartidos y selección de rol, y comprobar que las funcionalidades entregadas en el Sprint 1 continúen operando después de integrar las nuevas historias, buscando garantizar la ausencia de defectos bloqueantes o altos al cierre de la iteración.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Validar la navegación entre pantallas, selección y cambio de rol, manejo de errores de conexión, almacenamiento local, funcionamiento de componentes compartidos y la regresión de las funcionalidades del Sprint 1. |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios transversales y de los 26 escenarios de regresión del [inventario del Sprint 1](Inventario-de-Pruebas) (PE-01 a PE-26), verificando el funcionamiento de la aplicación en la matriz de dispositivos y la ausencia de cierres inesperados. |
| **Alcanzable** | El equipo cuenta con los componentes técnicos previstos, un entorno de ejecución local, emuladores Android y dispositivos físicos disponibles para realizar las pruebas. |
| **Relevante** | Los componentes transversales soportan las funcionalidades principales y permiten mantener un comportamiento consistente de la aplicación. |
| **Temporal** | Completar la validación E2E y la ejecución en la matriz de dispositivos antes del cierre de la iteración, el 15 de noviembre de 2026. |

### 2.9. OBJ-09: Perfilar el desempeño de la aplicación

Evaluar el consumo de recursos de MobileVynils en sus flujos principales, identificando bloqueos del hilo principal, fugas de memoria y peticiones innecesarias, con el fin de comprobar las mejoras aplicadas y documentar los resultados obtenidos.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Medir CPU, memoria y red, y detectar ANR y fugas de memoria, en las historias de usuario de los Sprints 1 y 2, complementando la medición con el análisis estático de Android Lint. |
| **Medible** | Reportar la mediana de tres repeticiones por escenario y compararla con las metas de la estrategia técnica: arranque en frío menor a 2 s en API 37 y a 3 s en API 21, menos del 5 % de cuadros con jank en el desplazamiento de las listas, menos de 5 MB de diferencia de memoria tras 10 ciclos de lista a detalle, ninguna petición duplicada y APK de release menor a 15 MB. |
| **Alcanzable** | Se cuenta con Android Studio Profiler, Android Lint y los emuladores del proyecto. La disponibilidad de los tres dispositivos físicos previstos en la [planificación](Planificacion-y-Recursos-Sprint-2) está por confirmar. |
| **Relevante** | El desempeño es el tema central de la iteración y evita bloqueos, cierres y consumos excesivos que afectan la experiencia de uso. |
| **Temporal** | Finalizar el perfilamiento y publicar sus resultados antes del cierre de la iteración, el 15 de noviembre de 2026. |

---

## 3. Enfoque de pruebas

El enfoque de pruebas del Sprint 2 se concentra en la **validación funcional** de las historias de usuario HU03, HU04, HU05, HU06, HU13, HU14 y HU11, considerando tanto el comportamiento esperado de las funcionalidades como el tratamiento de entradas inválidas, errores de conexión, respuestas vacías y restricciones de acceso según el rol del usuario.

Las pruebas se organizan según la pirámide de pruebas: se concentran en el nivel unitario, continúan con las de integración y mantienen en el nivel de sistema los escenarios E2E manuales y automatizados que permiten verificar los recorridos completos desde la interfaz de usuario hasta la interacción con los servicios del backend. En el nivel de aceptación se comprobará el cumplimiento de los criterios establecidos para cada historia de usuario.

De manera complementaria, se contemplan pruebas de integración para comprobar la comunicación entre la aplicación móvil y la API REST. Asimismo, se realizarán pruebas de regresión después de integrar cambios, con el propósito de identificar posibles afectaciones sobre funcionalidades previamente verificadas, y el perfilamiento de desempeño de las historias de usuario de los Sprints 1 y 2.

### 3.1. Técnicas de pruebas

La selección de técnicas considera los objetivos establecidos, los criterios de aceptación de las historias de usuario y los recursos disponibles durante la iteración.

**Pruebas manuales basadas en escenarios.** Permiten verificar los flujos funcionales de la aplicación mediante la ejecución de acciones desde la interfaz de usuario, comprobando los resultados visibles y el manejo adecuado de errores.

**Listas de verificación de aceptación.** Se utilizan para comprobar que las funcionalidades implementadas satisfagan los criterios de aceptación definidos para las historias de usuario seleccionadas.

**Particiones de equivalencia.** Permiten organizar los datos de entrada en grupos válidos e inválidos, principalmente para verificar los campos del formulario de creación de premios (con texto, vacíos o con solo espacios), la elección de premio y fecha al asignarlo a un artista, y el precio y el estado al agregar un álbum a un coleccionista.

**Análisis de valores límite.** Se utiliza para verificar el precio al agregar un álbum a un coleccionista y los conteos de cero y un elemento en las listas y los detalles. No aplica a los campos de texto de la creación de premios, que no definen una longitud máxima.

**Pruebas E2E automatizadas con Espresso.** Permiten automatizar escenarios funcionales desde la interfaz de la aplicación Android, verificando los resultados esperados en los principales flujos de usuario.

**Reejecución de escenarios de regresión.** Consiste en ejecutar nuevamente escenarios previamente verificados después de integrar cambios o corregir defectos, con el fin de comprobar que las funcionalidades continúan operando correctamente.

**Perfilamiento y análisis estático.** Permiten medir el consumo de CPU, memoria y red con Android Studio Profiler, y detectar oportunidades de mejora con Android Lint.

### 3.2. Niveles de pruebas

La estrategia contempla los siguientes niveles de prueba, organizados según el alcance de las validaciones:

| Nivel | Descripción |
|---|---|
| **Unitario** | Verificación de ViewModels, repositorios, adaptadores de servicio, mappers y reglas de validación de las historias de usuario seleccionadas. |
| **Integración** | Validación de las solicitudes, respuestas y manejo de errores en la comunicación entre la aplicación Android y la API REST, con respuestas simuladas a partir de las reales del backend. |
| **Sistema** | Evaluación de los flujos completos de usuario mediante pruebas E2E manuales y automatizadas, y del desempeño de la aplicación. |
| **Aceptación** | Comprobación del cumplimiento de los criterios de aceptación establecidos para las historias de usuario. |

### 3.3. Tipos de pruebas

Las pruebas seleccionadas son principalmente de tipo funcional y contemplan escenarios positivos, negativos y de regresión. De forma complementaria, se realizan pruebas no funcionales de desempeño.

Las **pruebas positivas** permiten verificar que las funcionalidades produzcan los resultados esperados cuando se utilizan datos válidos y se cumplen las condiciones definidas. Por su parte, las **pruebas negativas** permiten comprobar el comportamiento de la aplicación ante datos inválidos, campos incompletos, restricciones de acceso y situaciones de error.

Las **pruebas de regresión** permiten verificar que las funcionalidades previamente validadas continúen operando correctamente después de introducir cambios en la aplicación. En conjunto, estos tipos de prueba contribuyen a comprobar tanto los flujos principales como el manejo de situaciones excepcionales.

Las **pruebas de desempeño** permiten comparar el consumo de recursos de la aplicación con las metas definidas en el objetivo OBJ-09.

---

## 4. Matriz TNT (Técnicas, Niveles y Tipos)

La siguiente matriz presenta las combinaciones de técnicas, niveles y tipos de pruebas seleccionadas para el Sprint 2, relacionándolas con las funcionalidades que serán objeto de validación.

| Nivel | Tipo | Técnica | Alcance de validación |
|---|---|---|---|
| **Unitario** | Funcional, mixto | Particiones de equivalencia y análisis de valores límite | Verificar la lógica de presentación y de datos, y las reglas de validación de los datos utilizados para crear premios, asignarlos y agregar álbumes, incluyendo entradas válidas, inválidas y valores límite. **HU03, HU04, HU05, HU06, HU13, HU14 y HU11.** |
| **Integración** | Funcional, mixto | Pruebas automatizadas de interacción con la API REST | Verificar las solicitudes y respuestas entre la aplicación y el backend para consultar artistas y coleccionistas, crear y asignar premios y agregar álbumes a un coleccionista, incluyendo el manejo de errores. **HU03, HU04, HU05, HU06, HU13, HU14 y HU11.** |
| **Sistema** | Funcional, mixto | Pruebas E2E manuales basadas en escenarios | Recorrer las funcionalidades desde la interfaz hasta el backend y comprobar los resultados visibles y el manejo de errores. **HU03 y HU13, y las demás historias cuando el inventario registre escenarios manuales.** |
| **Sistema** | Funcional, positivo | Pruebas E2E automatizadas con Espresso | Implementar y ejecutar al menos un escenario automatizado del flujo principal de cada historia, verificando el resultado esperado en la interfaz. **HU03, HU04, HU05, HU06, HU13, HU14 y HU11.** |
| **Aceptación** | Funcional, mixto | Pruebas manuales guiadas por checklist de criterios de aceptación | Comprobar el cumplimiento de los criterios de aceptación de las historias seleccionadas. **HU03, HU04, HU05, HU06, HU13, HU14 y HU11.** |
| **Sistema** | Funcional, positivo, regresión | Reejecución de escenarios E2E automatizados | Verificar que los flujos principales continúen funcionando después de integrar cambios y en la versión candidata a entrega. **HU01, HU02, HU07 y HU08, y las historias del Sprint 2 ya integradas.** |
| **Sistema** | Funcional, negativo, regresión | Reejecución manual de escenarios de validación y manejo de errores | Comprobar que se mantenga el rechazo de entradas inválidas y el manejo de errores definidos para la creación de álbumes y la asociación de tracks. **HU07 y HU08.** |
| **Sistema** | No funcional, desempeño | Perfilamiento con Android Studio Profiler y análisis estático con Android Lint | Medir CPU, memoria y red, detectar ANR y fugas de memoria, y comparar los resultados con las metas definidas. **Historias de usuario de los Sprints 1 y 2.** |

> **Nota:** El término *mixto* se utiliza para identificar las pruebas que contemplan tanto escenarios positivos como negativos.

---

## 5. Registro y seguimiento de resultados

Los resultados de las pruebas se documentarán en el repositorio del proyecto, permitiendo mantener la trazabilidad de las validaciones realizadas y las evidencias obtenidas durante el Sprint 2.

Los defectos identificados se reportarán mediante **GitHub Issues**, indicando la historia de usuario afectada, los pasos necesarios para reproducir el problema y las evidencias correspondientes. Este registro permitirá realizar seguimiento a las correcciones y verificar posteriormente su efectividad mediante la reejecución de los escenarios afectados.

De esta manera, la estrategia busca facilitar la identificación temprana de defectos, el seguimiento del cumplimiento de los objetivos y la validación del funcionamiento de la aplicación antes del cierre de la iteración.

---

## 6. Documentación relacionada

- [Contexto](Contexto-Sprint-2): descripción de la aplicación, funcionalidades principales y alcance del Sprint 2.
- [Arquitectura](Arquitectura-Sprint-2): diagramas de clases, componentes y paquetes.
- [Planificación y recursos](Planificacion-y-Recursos-Sprint-2): duración, cronograma, recursos, presupuesto y distribución del esfuerzo.
