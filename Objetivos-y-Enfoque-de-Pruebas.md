
# Objetivos y Enfoque de Pruebas

## 1. Introducción

La estrategia de pruebas del Sprint 1 de **MobileVynils** tiene como propósito verificar el correcto funcionamiento de las funcionalidades relacionadas con la consulta y gestión de álbumes musicales, garantizando el cumplimiento de los criterios de aceptación establecidos para las historias de usuario seleccionadas.

Para orientar las actividades de validación, se definen objetivos bajo el enfoque **SMART** (específicos, medibles, alcanzables, relevantes y delimitados en el tiempo). Estos objetivos permiten establecer criterios verificables, medir los resultados obtenidos y realizar seguimiento al cumplimiento de las pruebas durante la iteración.

El enfoque de pruebas contempla principalmente la ejecución de pruebas funcionales de extremo a extremo (E2E), tanto manuales como automatizadas, complementadas con pruebas unitarias, de integración, aceptación y regresión. De esta manera, se busca verificar el comportamiento de la aplicación desde la interacción del usuario hasta la comunicación con los servicios que soportan sus funcionalidades.

---

## 2. Objetivos de pruebas

Los objetivos definidos para el Sprint 1 se encuentran orientados a validar las cuatro historias de usuario relacionadas con álbumes y canciones, así como los componentes transversales necesarios para su funcionamiento.

| Código | Objetivo | Alcance |
|---|---|---|
| OBJ-01 | Consultar catálogo de álbumes | HU01 |
| OBJ-02 | Consultar el detalle de un álbum | HU02 |
| OBJ-03 | Crear un álbum | HU07 |
| OBJ-04 | Asociar tracks con un álbum | HU08 |
| OBJ-05 | Componentes transversales | Navegación, conexión, almacenamiento y componentes compartidos |

### 2.1. OBJ-01 — Consultar catálogo de álbumes

Verificar que la aplicación permita consultar correctamente el catálogo de álbumes, mostrando su información principal y gestionando adecuadamente los estados de carga, contenido, vacío y error. Asimismo, se busca garantizar el comportamiento esperado según el rol del usuario y la disponibilidad de conexión, mediante la ejecución del 100 % de los escenarios de prueba definidos para HU01.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Validar la visualización de álbumes con portada, nombre, artista, género y año; la navegación al detalle, el manejo de errores, la consulta de datos almacenados sin conexión y la visibilidad de acciones según el rol. |
| **Medible** | Ejecutar y documentar el 100 % de los 12 escenarios de HU01, mediante pruebas E2E manuales y automatizadas, alcanzando una tasa de aprobación del 100 % y sin defectos bloqueantes o altos abiertos al cierre. |
| **Alcanzable** | Se cuenta con el endpoint `GET /albums`, datos de prueba disponibles y componentes de navegación y visualización definidos para la aplicación. |
| **Relevante** | El catálogo constituye el punto principal de acceso a la información musical y permite acceder a las demás funcionalidades relacionadas con álbumes. |
| **Temporal** | Finalizar las pruebas E2E de HU01 a más tardar el 27 de octubre de 2026. |

### 2.2. OBJ-02 — Consultar el detalle de un álbum

Comprobar que la aplicación presente correctamente la información detallada de un álbum seleccionado, incluyendo sus datos generales, canciones y comentarios asociados. Adicionalmente, se busca verificar el manejo adecuado de errores y la disponibilidad de acciones según el rol del usuario, mediante la ejecución del 100 % de los escenarios definidos para HU02.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Validar la navegación desde el catálogo, la visualización de datos del álbum, canciones y comentarios, el manejo de álbumes inexistentes y la disponibilidad de acciones según el rol. |
| **Medible** | Ejecutar y documentar el 100 % de los 10 escenarios de HU02, verificando mediante pruebas E2E la información presentada y el manejo de errores sin cierres inesperados. |
| **Alcanzable** | Se dispone del endpoint `GET /albums/:id`, del diseño de la pantalla de detalle y de componentes reutilizables del catálogo. |
| **Relevante** | Permite a los usuarios consultar información completa de los álbumes y constituye la base para funcionalidades como la asociación de canciones. |
| **Temporal** | Finalizar las pruebas E2E de HU02 a más tardar el 27 de octubre de 2026. |

### 2.3. OBJ-03 — Crear un álbum

Validar que los usuarios con rol de coleccionista puedan crear álbumes mediante un formulario que verifique los campos obligatorios, los formatos y los valores permitidos. Asimismo, se busca comprobar que los álbumes registrados se reflejen correctamente en el catálogo, mediante la ejecución del 100 % de los escenarios de prueba definidos para HU07.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Verificar las validaciones de los seis campos del formulario, la selección de género y sello discográfico, el formato de fecha, el manejo de errores y la visualización del álbum creado. |
| **Medible** | Ejecutar y documentar el 100 % de los 14 escenarios de HU07, incluyendo las variantes de datos válidos e inválidos, creación exitosa, errores de conexión y restricciones por rol. |
| **Alcanzable** | Se cuenta con el endpoint `POST /albums`, las reglas de validación definidas y los componentes necesarios para la creación de álbumes. |
| **Relevante** | Permite incorporar nuevos álbumes al catálogo y validar los procesos de registro de información dentro de la aplicación. |
| **Temporal** | Finalizar las pruebas E2E de HU07 a más tardar el 30 de octubre de 2026. |

### 2.4. OBJ-04 — Asociar tracks con un álbum

Validar que los usuarios con rol de coleccionista puedan agregar canciones a un álbum existente, verificando los campos obligatorios, el formato de duración y la actualización correcta de la lista y cantidad de canciones asociadas. Para ello, se contempla la ejecución del 100 % de los escenarios definidos para HU08.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Verificar la apertura del formulario de nueva canción, la validación de nombre y duración, la asociación al álbum correspondiente, la actualización del detalle, el manejo de errores y las restricciones por rol. |
| **Medible** | Ejecutar y documentar el 100 % de los 13 escenarios de HU08, incluyendo las variantes de duración válida e inválida, asociación exitosa, errores de conexión y actualización del conteo de canciones. |
| **Alcanzable** | Se dispone del endpoint `POST /albums/:albumId/tracks`, de la pantalla de detalle y de los componentes de formulario necesarios para agregar canciones. |
| **Relevante** | Permite actualizar el contenido musical de los álbumes y verificar la correcta relación entre las canciones registradas y su álbum correspondiente. |
| **Temporal** | Finalizar las pruebas E2E de HU08 a más tardar el 30 de octubre de 2026. |

### 2.5. OBJ-05 — Componentes transversales

Validar el correcto funcionamiento de los componentes transversales de MobileVynils, incluyendo la navegación, conexión con servicios, almacenamiento local, componentes compartidos y selección de rol. La validación contempla la ejecución del 100 % de los 13 escenarios definidos, buscando alcanzar una tasa de aprobación del 100 % y garantizar la ausencia de defectos bloqueantes o altos al cierre de la iteración.

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Validar la navegación entre pantallas, selección y cambio de rol, manejo de errores de conexión, almacenamiento local y funcionamiento de componentes compartidos. |
| **Medible** | Ejecutar y documentar el 100 % de los 13 escenarios transversales, verificando el funcionamiento de la aplicación en la matriz de dispositivos y la ausencia de cierres inesperados. |
| **Alcanzable** | El equipo cuenta con los componentes técnicos previstos, un entorno de ejecución local, emuladores Android y dispositivos físicos disponibles para realizar las pruebas. |
| **Relevante** | Los componentes transversales soportan las funcionalidades principales y permiten mantener un comportamiento consistente de la aplicación. |
| **Temporal** | Completar la validación E2E y la ejecución en la matriz de dispositivos antes del cierre de la iteración, el 1 de noviembre de 2026. |

---

## 3. Enfoque de pruebas

El enfoque de pruebas del Sprint 1 se concentra en la **validación funcional** de las historias de usuario HU01, HU02, HU07 y HU08, considerando tanto el comportamiento esperado de las funcionalidades como el tratamiento de entradas inválidas, errores de conexión y restricciones de acceso según el rol del usuario.

Las pruebas se desarrollarán principalmente en el nivel de sistema, mediante la ejecución de escenarios E2E manuales y automatizados que permitan verificar los recorridos completos desde la interfaz de usuario hasta la interacción con los servicios del backend. En el nivel de aceptación se comprobará el cumplimiento de los criterios establecidos para cada historia de usuario.

De manera complementaria, se contemplan pruebas unitarias para verificar las reglas de validación y pruebas de integración para comprobar la comunicación entre la aplicación móvil y la API REST. Asimismo, se realizarán pruebas de regresión después de integrar cambios, con el propósito de identificar posibles afectaciones sobre funcionalidades previamente verificadas.

### 3.1. Técnicas de pruebas

La selección de técnicas considera los objetivos establecidos, los criterios de aceptación de las historias de usuario y los recursos disponibles durante la iteración.

**Pruebas manuales basadas en escenarios.** Permiten verificar los flujos funcionales de la aplicación mediante la ejecución de acciones desde la interfaz de usuario, comprobando los resultados visibles y el manejo adecuado de errores.

**Listas de verificación de aceptación.** Se utilizan para comprobar que las funcionalidades implementadas satisfagan los criterios de aceptación definidos para las historias de usuario seleccionadas.

**Particiones de equivalencia.** Permiten organizar los datos de entrada en grupos válidos e inválidos, principalmente para verificar las reglas de validación de los formularios de creación de álbumes y asociación de canciones.

**Análisis de valores límite.** Se utiliza para verificar el comportamiento de los campos de entrada frente a valores cercanos a los límites establecidos por las reglas de validación.

**Pruebas E2E automatizadas con Espresso.** Permiten automatizar escenarios funcionales desde la interfaz de la aplicación Android, verificando los resultados esperados en los principales flujos de usuario.

**Reejecución de escenarios de regresión.** Consiste en ejecutar nuevamente escenarios previamente verificados después de integrar cambios o corregir defectos, con el fin de comprobar que las funcionalidades continúan operando correctamente.

### 3.2. Niveles de pruebas

La estrategia contempla los siguientes niveles de prueba, organizados según el alcance de las validaciones:

| Nivel | Descripción |
|---|---|
| **Unitario** | Verificación de las reglas de validación de los datos utilizados en la creación de álbumes y asociación de canciones. |
| **Integración** | Validación de las solicitudes, respuestas y manejo de errores en la comunicación entre la aplicación Android y la API REST. |
| **Sistema** | Evaluación de los flujos completos de usuario mediante pruebas E2E manuales y automatizadas. |
| **Aceptación** | Comprobación del cumplimiento de los criterios de aceptación establecidos para las historias de usuario. |

### 3.3. Tipos de pruebas

Las pruebas seleccionadas son principalmente de tipo funcional y contemplan escenarios positivos, negativos y de regresión.

Las **pruebas positivas** permiten verificar que las funcionalidades produzcan los resultados esperados cuando se utilizan datos válidos y se cumplen las condiciones definidas. Por su parte, las **pruebas negativas** permiten comprobar el comportamiento de la aplicación ante datos inválidos, campos incompletos, restricciones de acceso y situaciones de error.

Las **pruebas de regresión** permiten verificar que las funcionalidades previamente validadas continúen operando correctamente después de introducir cambios en la aplicación. En conjunto, estos tipos de prueba contribuyen a comprobar tanto los flujos principales como el manejo de situaciones excepcionales.

---

## 4. Matriz TNT (Técnicas, Niveles y Tipos)

La siguiente matriz presenta las combinaciones de técnicas, niveles y tipos de pruebas seleccionadas para el Sprint 1, relacionándolas con las funcionalidades que serán objeto de validación.

| Nivel | Tipo | Técnica | Alcance de validación |
|---|---|---|---|
| **Unitario** | Funcional, mixto | Particiones de equivalencia y análisis de valores límite | Verificar las reglas de validación de los datos utilizados para crear álbumes y asociar tracks, incluyendo entradas válidas, inválidas y valores límite. **HU07 y HU08.** |
| **Integración** | Funcional, mixto | Pruebas automatizadas de interacción con la API REST | Verificar las solicitudes y respuestas entre la aplicación y el backend para consultar álbumes, obtener su detalle, crear álbumes y asociar tracks, incluyendo el manejo de errores. **HU01, HU02, HU07 y HU08.** |
| **Sistema** | Funcional, mixto | Pruebas E2E manuales basadas en escenarios | Recorrer las funcionalidades desde la interfaz hasta el backend y comprobar los resultados visibles, las validaciones y el manejo de errores. **HU01, HU02, HU07 y HU08.** |
| **Sistema** | Funcional, positivo | Pruebas E2E automatizadas con Espresso | Implementar y ejecutar al menos un escenario automatizado del flujo principal de cada historia, verificando el resultado esperado en la interfaz. **HU01, HU02, HU07 y HU08.** |
| **Aceptación** | Funcional, mixto | Pruebas manuales guiadas por checklist de criterios de aceptación | Comprobar el cumplimiento de los criterios de aceptación de las historias seleccionadas, incluyendo las condiciones de validación correspondientes. **HU01, HU02, HU07 y HU08.** |
| **Sistema** | Funcional, positivo, regresión | Reejecución de escenarios E2E automatizados | Verificar que los flujos principales continúen funcionando después de integrar cambios y en la versión candidata a entrega. **HU01, HU02, HU07 y HU08.** |
| **Sistema** | Funcional, negativo, regresión | Reejecución manual de escenarios de validación y manejo de errores | Comprobar que se mantenga el rechazo de entradas inválidas y el manejo de errores definidos para la creación de álbumes y asociación de tracks. **HU07 y HU08.** |

> **Nota:** El término *mixto* se utiliza para identificar las pruebas que contemplan tanto escenarios positivos como negativos.

---

## 5. Registro y seguimiento de resultados

Los resultados de las pruebas se documentarán en el repositorio del proyecto, permitiendo mantener la trazabilidad de las validaciones realizadas y las evidencias obtenidas durante el Sprint 1.

Los defectos identificados se reportarán mediante **GitHub Issues**, indicando la historia de usuario afectada, los pasos necesarios para reproducir el problema y las evidencias correspondientes. Este registro permitirá realizar seguimiento a las correcciones y verificar posteriormente su efectividad mediante la reejecución de los escenarios afectados.

De esta manera, la estrategia busca facilitar la identificación temprana de defectos, el seguimiento del cumplimiento de los objetivos y la validación del funcionamiento de la aplicación antes del cierre de la iteración.

---

## 6. Documentación relacionada

- [Contexto](Contexto): descripción de la aplicación, funcionalidades principales y alcance del Sprint 1.
- [Arquitectura](Arquitectura): diagramas de clases, componentes y paquetes.
- [Planificación y recursos](Planificacion-y-Recursos): duración, cronograma, recursos, presupuesto y distribución del esfuerzo.
