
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
| **Específico** | Ejecutar Monkey con 2 000 eventos y tres semillas en API 21 y API 37, y la exploración sistemática con RIP sobre el APK de release. |
| **Medible** | Cero cierres inesperados y cero ANR en todas las ejecuciones. Cada hallazgo se registra como issue con la semilla o los pasos para reproducirlo, y la exploración se documenta con su grafo de estados y la cobertura de pantallas. |
| **Alcanzable** | Se cuenta con Monkey en ADB, la herramienta RIP y los emuladores del proyecto. |
| **Relevante** | Encuentra fallos en secuencias de uso que los escenarios definidos no recorren. |
| **Temporal** | Finalizar las pruebas de reconocimiento a más tardar el 28 de noviembre de 2026. |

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
