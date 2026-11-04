
# Objetivos y Enfoque de Pruebas: Sprint 2

## 1. Introducción

La estrategia de pruebas del Sprint 2 de **MobileVynils** tiene como propósito verificar el correcto funcionamiento de las funcionalidades de consulta de artistas y coleccionistas, de premios y de álbumes de un coleccionista, garantizando el cumplimiento de los criterios de aceptación establecidos para las historias de usuario seleccionadas.

Para orientar las actividades de validación, se definen objetivos bajo el enfoque **SMART** (específicos, medibles, alcanzables, relevantes y delimitados en el tiempo). Estos objetivos permiten establecer criterios verificables, medir los resultados obtenidos y realizar seguimiento al cumplimiento de las pruebas durante la iteración.

El enfoque de pruebas contempla principalmente la ejecución de pruebas funcionales de extremo a extremo (E2E), tanto manuales como automatizadas, complementadas con pruebas unitarias, de integración, aceptación y regresión. De esta manera, se busca verificar el comportamiento de la aplicación desde la interacción del usuario hasta la comunicación con los servicios que soportan sus funcionalidades.

---

## 2. Objetivos de pruebas

Los objetivos definidos para el Sprint 2 se encuentran orientados a validar las siete historias de usuario relacionadas con artistas, premios y coleccionistas, así como los componentes transversales necesarios para su funcionamiento.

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

### 2.1. OBJ-01: Consultar el listado de artistas

_Por completar: descripción del objetivo._

| Criterio SMART | Descripción |
|---|---|
| **Específico** | _Por completar._ |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU03, mediante pruebas E2E manuales y automatizadas, alcanzando una tasa de aprobación del 100 % y sin defectos bloqueantes o altos abiertos al cierre. |
| **Alcanzable** | Se cuenta con los endpoints `GET /musicians` y `GET /bands`. _Por completar._ |
| **Relevante** | _Por completar._ |
| **Temporal** | Finalizar las pruebas E2E de HU03 a más tardar el _dd_ de noviembre de 2026. |

### 2.2. OBJ-02: Consultar el detalle de un artista

_Por completar: descripción del objetivo._

| Criterio SMART | Descripción |
|---|---|
| **Específico** | _Por completar._ |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU04. _Por completar._ |
| **Alcanzable** | Se dispone de los endpoints `GET /musicians/:id` y `GET /bands/:id`. _Por completar._ |
| **Relevante** | _Por completar._ |
| **Temporal** | Finalizar las pruebas E2E de HU04 a más tardar el _dd_ de noviembre de 2026. |

### 2.3. OBJ-03: Consultar el listado de coleccionistas

_Por completar: descripción del objetivo._

| Criterio SMART | Descripción |
|---|---|
| **Específico** | _Por completar._ |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU05. _Por completar._ |
| **Alcanzable** | Se cuenta con el endpoint `GET /collectors`. _Por completar._ |
| **Relevante** | _Por completar._ |
| **Temporal** | Finalizar las pruebas E2E de HU05 a más tardar el _dd_ de noviembre de 2026. |

### 2.4. OBJ-04: Consultar el detalle de un coleccionista

_Por completar: descripción del objetivo._

| Criterio SMART | Descripción |
|---|---|
| **Específico** | _Por completar._ |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU06. _Por completar._ |
| **Alcanzable** | Se dispone de los endpoints `GET /collectors/:id` y `GET /collectors/:id/albums`. _Por completar._ |
| **Relevante** | _Por completar._ |
| **Temporal** | Finalizar las pruebas E2E de HU06 a más tardar el _dd_ de noviembre de 2026. |

### 2.5. OBJ-05: Crear premios

_Por completar: descripción del objetivo._

| Criterio SMART | Descripción |
|---|---|
| **Específico** | _Por completar._ |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU13. _Por completar._ |
| **Alcanzable** | Se cuenta con el endpoint `POST /prizes`. _Por completar._ |
| **Relevante** | _Por completar._ |
| **Temporal** | Finalizar las pruebas E2E de HU13 a más tardar el _dd_ de noviembre de 2026. |

### 2.6. OBJ-06: Agregar un premio a un artista

_Por completar: descripción del objetivo._

| Criterio SMART | Descripción |
|---|---|
| **Específico** | _Por completar._ |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU14. _Por completar._ |
| **Alcanzable** | Se dispone de los endpoints `POST /prizes/:prizeId/musicians/:musicianId` y `POST /prizes/:prizeId/bands/:bandId`. _Por completar._ |
| **Relevante** | _Por completar._ |
| **Temporal** | Finalizar las pruebas E2E de HU14 a más tardar el _dd_ de noviembre de 2026. |

### 2.7. OBJ-07: Agregar un álbum a un coleccionista

_Por completar: descripción del objetivo._

| Criterio SMART | Descripción |
|---|---|
| **Específico** | _Por completar._ |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios de HU11. _Por completar._ |
| **Alcanzable** | Se cuenta con el endpoint `POST /collectors/:collectorId/albums/:albumId`. _Por completar._ |
| **Relevante** | _Por completar._ |
| **Temporal** | Finalizar las pruebas E2E de HU11 a más tardar el _dd_ de noviembre de 2026. |

### 2.8. OBJ-08: Componentes transversales y regresión del Sprint 1

_Por completar: descripción del objetivo y número de escenarios transversales._

| Criterio SMART | Descripción |
|---|---|
| **Específico** | Validar la navegación entre pantallas, selección y cambio de rol, manejo de errores de conexión, almacenamiento local, funcionamiento de componentes compartidos y la regresión de las funcionalidades del Sprint 1. |
| **Medible** | Ejecutar y documentar el 100 % de los escenarios transversales y de regresión, verificando el funcionamiento de la aplicación en la matriz de dispositivos y la ausencia de cierres inesperados. |
| **Alcanzable** | El equipo cuenta con los componentes técnicos previstos, un entorno de ejecución local, emuladores Android y dispositivos físicos disponibles para realizar las pruebas. |
| **Relevante** | Los componentes transversales soportan las funcionalidades principales y permiten mantener un comportamiento consistente de la aplicación. |
| **Temporal** | Completar la validación E2E y la ejecución en la matriz de dispositivos antes del cierre de la iteración, el 15 de noviembre de 2026. |

---

## 3. Enfoque de pruebas

El enfoque de pruebas del Sprint 2 se concentra en la **validación funcional** de las historias de usuario HU03, HU04, HU05, HU06, HU13, HU14 y HU11, considerando tanto el comportamiento esperado de las funcionalidades como el tratamiento de errores de conexión, respuestas vacías y restricciones de acceso según el rol del usuario.

Las pruebas se desarrollarán principalmente en el nivel de sistema, mediante la ejecución de escenarios E2E manuales y automatizados que permitan verificar los recorridos completos desde la interfaz de usuario hasta la interacción con los servicios del backend. En el nivel de aceptación se comprobará el cumplimiento de los criterios establecidos para cada historia de usuario.

De manera complementaria, se contemplan pruebas unitarias y pruebas de integración para comprobar la comunicación entre la aplicación móvil y la API REST. Asimismo, se realizarán pruebas de regresión después de integrar cambios, con el propósito de identificar posibles afectaciones sobre funcionalidades previamente verificadas.

### 3.1. Técnicas de pruebas

La selección de técnicas considera los objetivos establecidos, los criterios de aceptación de las historias de usuario y los recursos disponibles durante la iteración.

**Pruebas manuales basadas en escenarios.** Permiten verificar los flujos funcionales de la aplicación mediante la ejecución de acciones desde la interfaz de usuario, comprobando los resultados visibles y el manejo adecuado de errores.

**Listas de verificación de aceptación.** Se utilizan para comprobar que las funcionalidades implementadas satisfagan los criterios de aceptación definidos para las historias de usuario seleccionadas.

**Particiones de equivalencia.** _Por completar: dónde se aplican en el Sprint 2._

**Análisis de valores límite.** _Por completar: dónde se aplican en el Sprint 2._

**Pruebas E2E automatizadas con Espresso.** Permiten automatizar escenarios funcionales desde la interfaz de la aplicación Android, verificando los resultados esperados en los principales flujos de usuario.

**Reejecución de escenarios de regresión.** Consiste en ejecutar nuevamente escenarios previamente verificados después de integrar cambios o corregir defectos, con el fin de comprobar que las funcionalidades continúan operando correctamente.

### 3.2. Niveles de pruebas

La estrategia contempla los siguientes niveles de prueba, organizados según el alcance de las validaciones:

| Nivel | Descripción |
|---|---|
| **Unitario** | _Por completar._ |
| **Integración** | Validación de las solicitudes, respuestas y manejo de errores en la comunicación entre la aplicación Android y la API REST. |
| **Sistema** | Evaluación de los flujos completos de usuario mediante pruebas E2E manuales y automatizadas. |
| **Aceptación** | Comprobación del cumplimiento de los criterios de aceptación establecidos para las historias de usuario. |

### 3.3. Tipos de pruebas

Las pruebas seleccionadas son principalmente de tipo funcional y contemplan escenarios positivos, negativos y de regresión.

Las **pruebas positivas** permiten verificar que las funcionalidades produzcan los resultados esperados cuando se utilizan datos válidos y se cumplen las condiciones definidas. Por su parte, las **pruebas negativas** permiten comprobar el comportamiento de la aplicación ante datos inválidos, restricciones de acceso y situaciones de error.

Las **pruebas de regresión** permiten verificar que las funcionalidades previamente validadas continúen operando correctamente después de introducir cambios en la aplicación. En conjunto, estos tipos de prueba contribuyen a comprobar tanto los flujos principales como el manejo de situaciones excepcionales.

---

## 4. Matriz TNT (Técnicas, Niveles y Tipos)

La siguiente matriz presenta las combinaciones de técnicas, niveles y tipos de pruebas seleccionadas para el Sprint 2, relacionándolas con las funcionalidades que serán objeto de validación.

| Nivel | Tipo | Técnica | Alcance de validación |
|---|---|---|---|
| **Unitario** | _Por completar_ | _Por completar_ | _Por completar._ **HU03, HU04, HU05, HU06, HU13, HU14 y HU11.** |
| **Integración** | Funcional, mixto | Pruebas automatizadas de interacción con la API REST | Verificar las solicitudes y respuestas entre la aplicación y el backend para consultar artistas y coleccionistas, crear y asignar premios y agregar álbumes a un coleccionista, incluyendo el manejo de errores. **HU03, HU04, HU05, HU06, HU13, HU14 y HU11.** |
| **Sistema** | Funcional, mixto | Pruebas E2E manuales basadas en escenarios | Recorrer las funcionalidades desde la interfaz hasta el backend y comprobar los resultados visibles y el manejo de errores. **HU03, HU04, HU05, HU06, HU13, HU14 y HU11.** |
| **Sistema** | Funcional, positivo | Pruebas E2E automatizadas con Espresso | Implementar y ejecutar al menos un escenario automatizado del flujo principal de cada historia, verificando el resultado esperado en la interfaz. **HU03, HU04, HU05, HU06, HU13, HU14 y HU11.** |
| **Aceptación** | Funcional, mixto | Pruebas manuales guiadas por checklist de criterios de aceptación | Comprobar el cumplimiento de los criterios de aceptación de las historias seleccionadas. **HU03, HU04, HU05, HU06, HU13, HU14 y HU11.** |
| **Sistema** | Funcional, positivo, regresión | Reejecución de escenarios E2E automatizados | Verificar que los flujos principales continúen funcionando después de integrar cambios y en la versión candidata a entrega. **HU01 a HU08 del MVP.** |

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
