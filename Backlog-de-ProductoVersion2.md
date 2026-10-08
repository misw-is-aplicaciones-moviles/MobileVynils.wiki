## Tabla de contenidos

- [Resumen](#resumen)
- [Historias, estimación y sprint](#historias-estimación-y-sprint)
- [Tipos de tarea](#tipos-de-tarea)
- [Sprint 1 · HU01, HU02, HU07 y HU08 (16 puntos)](#sprint-1--hu01-hu02-hu07-y-hu08-16-puntos)
  - [HU01 · Consultar catálogo de álbumes](#hu01--consultar-catálogo-de-álbumes)
  - [HU02 · Consultar el detalle de un álbum](#hu02--consultar-el-detalle-de-un-álbum)
  - [HU07 · Crear un álbum](#hu07--crear-un-álbum)
  - [HU08 · Asociar tracks con un álbum](#hu08--asociar-tracks-con-un-álbum)
- [Sprint 2 · HU03, HU04, HU05 y HU06 (18 puntos)](#sprint-2--hu03-hu04-hu05-y-hu06-18-puntos)
  - [HU03 · Consultar el listado de artistas](#hu03--consultar-el-listado-de-artistas)
  - [HU04 · Consultar el detalle de un artista](#hu04--consultar-el-detalle-de-un-artista)
  - [HU05 · Consultar el listado de coleccionistas](#hu05--consultar-el-listado-de-coleccionistas)
  - [HU06 · Consultar el detalle de un coleccionista](#hu06--consultar-el-detalle-de-un-coleccionista)
- [Sprint 3 · HU09, HU15, HU12 y HU10 (14 puntos)](#sprint-3--hu09-hu15-hu12-y-hu10-14-puntos)
  - [HU09 · Comentar un álbum](#hu09--comentar-un-álbum)
  - [HU15 · Agregar un álbum a un artista](#hu15--agregar-un-álbum-a-un-artista)
  - [HU12 · Agregar músicos a una banda](#hu12--agregar-músicos-a-una-banda)
  - [HU10 · Agregar artistas favoritos a un coleccionista](#hu10--agregar-artistas-favoritos-a-un-coleccionista)
- [Backlog alterno](#backlog-alterno)
- [Pendientes](#pendientes)

<br>

## Resumen

El backlog de App Vinilos contiene las historias HU01 a HU08, que forman el MVP, y cuatro historias extra (HU09, HU15, HU12 y HU10). Son 12 historias que suman 48 puntos y se distribuyen en tres sprints de dos semanas, con 4 historias por sprint: el MVP queda completo al cierre del Sprint 2 y el Sprint 3 se dedica a las historias extra. Las historias HU13, HU14 y HU11 quedan como backlog alterno, que se toma solo si el avance lo permite.

<br>

## Historias, estimación y sprint

Estimación en puntos de historia con escala Fibonacci (1, 2, 3, 5, 8). La referencia es HU08 (3 puntos).

| Prioridad | HU | Historia | Puntos | Sprint |
|---|---|---|---|---|
| 1 | HU01 | Consultar catálogo de álbumes | 5 | 1 |
| 2 | HU02 | Consultar el detalle de un álbum | 3 | 1 |
| 3 | HU07 | Crear un álbum | 5 | 1 |
| 4 | HU08 | Asociar tracks con un álbum | 3 | 1 |
| 5 | HU03 | Consultar el listado de artistas | 5 | 2 |
| 6 | HU04 | Consultar el detalle de un artista | 5 | 2 |
| 7 | HU05 | Consultar el listado de coleccionistas | 3 | 2 |
| 8 | HU06 | Consultar el detalle de un coleccionista | 5 | 2 |
| 9 | HU09 | Comentar un álbum | 5 | 3 |
| 10 | HU15 | Agregar un álbum a un artista | 3 | 3 |
| 11 | HU12 | Agregar músicos a una banda | 3 | 3 |
| 12 | HU10 | Agregar artistas favoritos a un coleccionista | 3 | 3 |

| Sprint | Historias | Puntos | Historias acumuladas |
|---|---|---|---|
| 1 | HU01, HU02, HU07, HU08 | 16 | 4 |
| 2 | HU03, HU04, HU05, HU06 | 18 | 8 (MVP completo) |
| 3 | HU09, HU15, HU12, HU10 | 14 | 12 |
| **Total** | **12 historias** | **48** | |

<br>

## Tipos de tarea

Cada historia se divide en seis tareas; cada tarea es un issue del tablero. El número final del ID indica el tipo de tarea (por ejemplo, HU01-05 es la tarea de pruebas E2E de HU01).

| ID | Tipo | Qué incluye |
|---|---|---|
| -01 | Diseño técnico | Diagrama de clases o componentes y flujo de datos de la funcionalidad |
| -02 | Datos | DTO, endpoint, Service Adapter, entidad y DAO de Room, Repository |
| -03 | UI | ViewModel, pantalla según el prototipo y navegación |
| -04 | Pruebas unitarias | ViewModel, Repository, validaciones y mappers |
| -05 | Pruebas E2E | Flujos de la historia en la app, con sus casos en el inventario |
| -06 | Pruebas de API | Verificación de los endpoints que usa la historia |

<br>

## Sprint 1 · HU01, HU02, HU07 y HU08 (16 puntos)

### Tareas transversales

| ID | Tarea | Responsable |
|---|---|---|
| TR-01 | Crear el proyecto Android, tema visual y navegación inferior con tres pestañas (Álbumes, Artistas, Coleccionistas) | Integrante 3 |
| TR-02 | Capa de red base: cliente HTTP, URL base configurable, manejo de errores; backend corriendo en local con Docker | Integrante 2 |
| TR-03 | Base de datos Room e inyección de dependencias | Integrante 1 |
| TR-04 | Componentes compartidos: barra superior, tarjeta de lista, estados de carga, error y vacío | Integrante 4 |
| TR-05 | Configurar el entorno de pruebas: unitarias, E2E y de API | Integrante 4 |

<br>

### HU01 · Consultar catálogo de álbumes

![puntos 5](https://img.shields.io/badge/puntos-5-1f6feb) ![sprint 1](https://img.shields.io/badge/sprint-1-8250df) ![alcance MVP](https://img.shields.io/badge/alcance-MVP-2da44e)

> Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan.

**Endpoint:** `GET /albums`

<details>
<summary><b>Ver tareas (6)</b></summary>

| ID | Tarea | Responsable |
|---|---|---|
| HU01-01 | Diseño técnico del catálogo (clases y flujo de datos) | Integrante 1 |
| HU01-02 | DTO, endpoint, Service Adapter, entidad, DAO y Repository de álbumes (Room como caché) | Integrante 1 |
| HU01-03 | ViewModel con estado y reintento; pantalla de catálogo con carátula, nombre y artista; ruta al detalle | Integrante 3 |
| HU01-04 | Pruebas unitarias de ViewModel, Repository y mappers | Integrante 2 |
| HU01-05 | Pruebas E2E: listado con red, sin red (caché) y con error; casos CP-HU01 | Integrante 4 |
| HU01-06 | Pruebas de API de `GET /albums` | Integrante 2 |

</details>

<br>

### HU02 · Consultar el detalle de un álbum

![puntos 3](https://img.shields.io/badge/puntos-3-1f6feb) ![sprint 1](https://img.shields.io/badge/sprint-1-8250df) ![alcance MVP](https://img.shields.io/badge/alcance-MVP-2da44e)

> Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él.

**Endpoint:** `GET /albums/:id` (incluye tracks, artistas y comentarios)

<details>
<summary><b>Ver tareas (6)</b></summary>

| ID | Tarea | Responsable |
|---|---|---|
| HU02-01 | Diseño técnico del detalle de álbum | Integrante 2 |
| HU02-02 | Consulta de un álbum en Service Adapter y Repository | Integrante 2 |
| HU02-03 | ViewModel y pantalla de detalle (carátula, fecha, género, sello, descripción, tracks, comentarios); navegación desde el catálogo | Integrante 1 |
| HU02-04 | Pruebas unitarias del ViewModel (álbum existente e inexistente) | Integrante 4 |
| HU02-05 | Pruebas E2E: navegación catálogo → detalle; casos CP-HU02 | Integrante 3 |
| HU02-06 | Pruebas de API de `GET /albums/:id`, incluido el caso de álbum inexistente | Integrante 4 |

</details>

<br>

### HU07 · Crear un álbum

![puntos 5](https://img.shields.io/badge/puntos-5-1f6feb) ![sprint 1](https://img.shields.io/badge/sprint-1-8250df) ![alcance MVP](https://img.shields.io/badge/alcance-MVP-2da44e)

> Como coleccionista quiero agregar un álbum al listado.

**Endpoint:** `POST /albums` (`genre`: Classical, Salsa, Rock, Folk · `recordLabel`: Sony Music, EMI, Discos Fuentes, Elektra, Fania Records)

<details>
<summary><b>Ver tareas (6)</b></summary>

| ID | Tarea | Responsable |
|---|---|---|
| HU07-01 | Diseño técnico del formulario y su validación | Integrante 3 |
| HU07-02 | Creación de álbum en API, Service Adapter y Repository; guardar la respuesta en Room | Integrante 3 |
| HU07-03 | ViewModel con validación por campo; formulario con selector de fecha y listas de género y sello; botón "+" en el catálogo | Integrante 4 |
| HU07-04 | Pruebas unitarias de validaciones y ViewModel | Integrante 1 |
| HU07-05 | Pruebas E2E: creación exitosa y errores por campo; casos CP-HU07 | Integrante 2 |
| HU07-06 | Pruebas de API de `POST /albums`: datos válidos, campos faltantes y valores fuera de las listas | Integrante 1 |

</details>

<br>

### HU08 · Asociar tracks con un álbum

![puntos 3](https://img.shields.io/badge/puntos-3-1f6feb) ![sprint 1](https://img.shields.io/badge/sprint-1-8250df) ![alcance MVP](https://img.shields.io/badge/alcance-MVP-2da44e)

> Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo.

**Endpoint:** `POST /albums/:albumId/tracks` (crea el track y lo asocia en un solo paso)

<details>
<summary><b>Ver tareas (6)</b></summary>

| ID | Tarea | Responsable |
|---|---|---|
| HU08-01 | Diseño técnico de la hoja "Agregar track" | Integrante 4 |
| HU08-02 | Agregar track en API, Service Adapter y Repository; actualizar el álbum en Room | Integrante 4 |
| HU08-03 | ViewModel y hoja inferior con nombre y duración (formato `mm:ss`) desde el detalle del álbum | Integrante 2 |
| HU08-04 | Pruebas unitarias de validación y ViewModel | Integrante 3 |
| HU08-05 | Pruebas E2E: agregar un track y verlo en la lista; casos CP-HU08 | Integrante 1 |
| HU08-06 | Pruebas de API de `POST /albums/:albumId/tracks`, incluido álbum inexistente | Integrante 3 |

</details>

<br>

### Pruebas y cierre del Sprint 1

| ID | Tarea | Responsable |
|---|---|---|
| S1-C1 | Estrategia de pruebas del sprint e inventario de casos | Integrante 1 |
| S1-C2 | Pruebas de reconocimiento (exploración automática de la app) | Integrante 2 |
| S1-C3 | Pruebas de fragmentación en varios dispositivos y versiones de Android; paso de `develop` a `release` | Integrante 3 |
| S1-C4 | Reporte de defectos encontrados | Integrante 2 |
| S1-C5 | Generar el APK y actualizar el README con instrucciones de instalación | Integrante 3 |
| S1-C6 | Documentación de diseño y arquitectura en la wiki | Integrante 1 |
| S1-C7 | Retrospectiva del sprint | Integrante 4 |

<br>
<br>

## Sprint 2 · HU03, HU04, HU05 y HU06 (18 puntos)

### HU03 · Consultar el listado de artistas

![puntos 5](https://img.shields.io/badge/puntos-5-1f6feb) ![sprint 2](https://img.shields.io/badge/sprint-2-8250df) ![alcance MVP](https://img.shields.io/badge/alcance-MVP-2da44e)

> Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan.

**Endpoints:** `GET /musicians` y `GET /bands` (no hay un endpoint único de artistas)

<details>
<summary><b>Ver tareas (6)</b></summary>

| ID | Tarea | Responsable |
|---|---|---|
| HU03-01 | Diseño técnico de la unión de músicos y bandas en un modelo de artista con tipo | Integrante 1 |
| HU03-02 | DTO de músico y banda, endpoints, Service Adapter que une las listas, entidad, DAO y Repository | Integrante 1 |
| HU03-03 | ViewModel con filtro Todos / Músicos / Bandas y pantalla de lista en la pestaña Artistas | Integrante 3 |
| HU03-04 | Pruebas unitarias de la unión de listas y del filtro | Integrante 2 |
| HU03-05 | Pruebas E2E: listado y filtro; casos CP-HU03 | Integrante 4 |
| HU03-06 | Pruebas de API de `GET /musicians` y `GET /bands` | Integrante 2 |

</details>

<br>

### HU04 · Consultar el detalle de un artista

![puntos 5](https://img.shields.io/badge/puntos-5-1f6feb) ![sprint 2](https://img.shields.io/badge/sprint-2-8250df) ![alcance MVP](https://img.shields.io/badge/alcance-MVP-2da44e)

> Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él.

**Endpoints:** `GET /musicians/:id` y `GET /bands/:id`

<details>
<summary><b>Ver tareas (6)</b></summary>

| ID | Tarea | Responsable |
|---|---|---|
| HU04-01 | Diseño técnico del detalle con sus dos variantes (músico y banda) | Integrante 2 |
| HU04-02 | Consulta de músico y de banda en API, Service Adapter y Repository | Integrante 2 |
| HU04-03 | ViewModel y pantalla de detalle (foto, descripción, fecha, álbumes; integrantes en bandas); navegación desde la lista y desde el detalle de álbum | Integrante 1 |
| HU04-04 | Pruebas unitarias del ViewModel por tipo de artista | Integrante 4 |
| HU04-05 | Pruebas E2E: detalle de músico y de banda; casos CP-HU04 | Integrante 3 |
| HU04-06 | Pruebas de API de `GET /musicians/:id` y `GET /bands/:id` | Integrante 4 |

</details>

<br>

### HU05 · Consultar el listado de coleccionistas

![puntos 3](https://img.shields.io/badge/puntos-3-1f6feb) ![sprint 2](https://img.shields.io/badge/sprint-2-8250df) ![alcance MVP](https://img.shields.io/badge/alcance-MVP-2da44e)

> Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese.

**Endpoint:** `GET /collectors` (los coleccionistas no tienen imagen)

<details>
<summary><b>Ver tareas (6)</b></summary>

| ID | Tarea | Responsable |
|---|---|---|
| HU05-01 | Diseño técnico del listado de coleccionistas | Integrante 4 |
| HU05-02 | DTO, endpoint, Service Adapter, entidad, DAO y Repository de coleccionistas | Integrante 4 |
| HU05-03 | ViewModel y pantalla de lista con avatar de iniciales, nombre y correo, en la pestaña Coleccionistas | Integrante 2 |
| HU05-04 | Pruebas unitarias del ViewModel y mappers | Integrante 3 |
| HU05-05 | Pruebas E2E del listado; casos CP-HU05 | Integrante 1 |
| HU05-06 | Pruebas de API de `GET /collectors` | Integrante 3 |

</details>

<br>

### HU06 · Consultar el detalle de un coleccionista

![puntos 5](https://img.shields.io/badge/puntos-5-1f6feb) ![sprint 2](https://img.shields.io/badge/sprint-2-8250df) ![alcance MVP](https://img.shields.io/badge/alcance-MVP-2da44e)

> Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales.

**Endpoints:** `GET /collectors/:id` y `GET /collectors/:id/albums` (el detalle no trae los datos del álbum anidados)

<details>
<summary><b>Ver tareas (6)</b></summary>

| ID | Tarea | Responsable |
|---|---|---|
| HU06-01 | Diseño técnico de la combinación de las dos respuestas | Integrante 3 |
| HU06-02 | Consulta del coleccionista y de sus álbumes en API y Service Adapter; Repository que combina ambas | Integrante 3 |
| HU06-03 | ViewModel y pantalla de detalle: contacto, artistas favoritos y álbumes con precio y estado (Disponible / No disponible) | Integrante 4 |
| HU06-04 | Pruebas unitarias de la combinación de respuestas | Integrante 1 |
| HU06-05 | Pruebas E2E: detalle con favoritos y álbumes; casos CP-HU06 | Integrante 2 |
| HU06-06 | Pruebas de API de `GET /collectors/:id` y `GET /collectors/:id/albums` | Integrante 1 |

</details>

<br>

### Pruebas y cierre del Sprint 2

| ID | Tarea | Responsable |
|---|---|---|
| S2-C1 | Estrategia de pruebas del sprint e inventario de casos | Integrante 4 |
| S2-C2 | Pruebas de reconocimiento (exploración automática de la app) | Integrante 1 |
| S2-C3 | Pruebas de fragmentación en varios dispositivos y versiones de Android; paso de `develop` a `release` | Integrante 2 |
| S2-C4 | Reporte de defectos encontrados | Integrante 3 |
| S2-C5 | Generar el APK y actualizar el README con instrucciones de instalación | Integrante 1 |
| S2-C6 | Documentación de diseño y arquitectura en la wiki | Integrante 2 |
| S2-C7 | Retrospectiva del sprint | Integrante 3 |

<br>
<br>

## Sprint 3 · HU09, HU15, HU12 y HU10 (14 puntos)

### HU09 · Comentar un álbum

![puntos 5](https://img.shields.io/badge/puntos-5-1f6feb) ![sprint 3](https://img.shields.io/badge/sprint-3-8250df) ![alcance extra](https://img.shields.io/badge/alcance-extra-d97706)

> Como coleccionista quiero comentar un álbum para dar a conocer mi opinión.

**Endpoint:** `POST /albums/:albumId/comments` (requiere `collector.id`; rating de 0 a 5)

<details>
<summary><b>Ver tareas (6)</b></summary>

| ID | Tarea | Responsable |
|---|---|---|
| HU09-01 | Diseño técnico: cómo se elige el coleccionista que comenta | Integrante 2 |
| HU09-02 | Agregar comentario en API, Service Adapter y Repository; refrescar el álbum en Room | Integrante 2 |
| HU09-03 | ViewModel con validación y hoja "Comentar" con coleccionista, estrellas y texto, desde el detalle del álbum | Integrante 1 |
| HU09-04 | Pruebas unitarias de validación (rating en rango, texto y coleccionista obligatorios) | Integrante 4 |
| HU09-05 | Pruebas E2E: comentar y ver el comentario en el detalle; casos CP-HU09 | Integrante 3 |
| HU09-06 | Pruebas de API de `POST /albums/:albumId/comments`, incluidos coleccionista inexistente y rating fuera de rango | Integrante 4 |

</details>

<br>

### HU15 · Agregar un álbum a un artista

![puntos 3](https://img.shields.io/badge/puntos-3-1f6feb) ![sprint 3](https://img.shields.io/badge/sprint-3-8250df) ![alcance extra](https://img.shields.io/badge/alcance-extra-d97706)

> Como coleccionista quiero agregar un álbum a un artista para actualizar su información.

**Endpoints:** `POST /musicians/:id/albums/:albumId` y `POST /bands/:id/albums/:albumId`

<details>
<summary><b>Ver tareas (6)</b></summary>

| ID | Tarea | Responsable |
|---|---|---|
| HU15-01 | Diseño técnico del selector reutilizable de álbumes | Integrante 3 |
| HU15-02 | Asociar álbum a artista en API, Service Adapter y Repository; refrescar el artista | Integrante 3 |
| HU15-03 | Botón "Agregar álbum" en el detalle del artista y selector de álbumes (catálogo en modo elegir) | Integrante 4 |
| HU15-04 | Pruebas unitarias del ViewModel por tipo de artista | Integrante 1 |
| HU15-05 | Pruebas E2E: asociar un álbum y verlo en el detalle; casos CP-HU15 | Integrante 2 |
| HU15-06 | Pruebas de API de los dos endpoints de asociación | Integrante 1 |

</details>

<br>

### HU12 · Agregar músicos a una banda

![puntos 3](https://img.shields.io/badge/puntos-3-1f6feb) ![sprint 3](https://img.shields.io/badge/sprint-3-8250df) ![alcance extra](https://img.shields.io/badge/alcance-extra-d97706)

> Como coleccionista quiero agregar músicos a una banda para actualizar su información.

**Endpoint:** `POST /bands/:bandId/musicians/:musicianId` (un músico solo puede pertenecer a una banda)

<details>
<summary><b>Ver tareas (6)</b></summary>

| ID | Tarea | Responsable |
|---|---|---|
| HU12-01 | Diseño técnico: reutilizar el selector con la lista de músicos | Integrante 4 |
| HU12-02 | Agregar músico a banda en API, Service Adapter y Repository; refrescar la banda y el músico | Integrante 4 |
| HU12-03 | Botón "Agregar integrante" en el detalle de banda, selector de músicos y aviso si el músico ya pertenece a otra banda | Integrante 2 |
| HU12-04 | Pruebas unitarias del ViewModel | Integrante 3 |
| HU12-05 | Pruebas E2E: agregar un integrante y verlo en el detalle de la banda; casos CP-HU12 | Integrante 1 |
| HU12-06 | Pruebas de API de `POST /bands/:bandId/musicians/:musicianId`, incluidos banda y músico inexistentes | Integrante 3 |

</details>

<br>

### HU10 · Agregar artistas favoritos a un coleccionista

![puntos 3](https://img.shields.io/badge/puntos-3-1f6feb) ![sprint 3](https://img.shields.io/badge/sprint-3-8250df) ![alcance extra](https://img.shields.io/badge/alcance-extra-d97706)

> Como coleccionista quiero agregar mis artistas favoritos para que los demás usuarios conozcan mis gustos musicales.

**Endpoints:** `POST /collectors/:collectorId/musicians/:musicianId` y `POST /collectors/:collectorId/bands/:bandId`

<details>
<summary><b>Ver tareas (6)</b></summary>

| ID | Tarea | Responsable |
|---|---|---|
| HU10-01 | Diseño técnico: reutilizar el selector con la lista de artistas | Integrante 1 |
| HU10-02 | Agregar favorito en API, Service Adapter y Repository; refrescar los favoritos del coleccionista | Integrante 1 |
| HU10-03 | Botón "Agregar favorito" en el detalle del coleccionista y selector de artistas | Integrante 3 |
| HU10-04 | Pruebas unitarias del ViewModel por tipo de artista | Integrante 2 |
| HU10-05 | Pruebas E2E: agregar un favorito y verlo en el detalle; casos CP-HU10 | Integrante 4 |
| HU10-06 | Pruebas de API de los dos endpoints, incluido qué responde al repetir un favorito | Integrante 2 |

</details>

<br>

### Pruebas y cierre del Sprint 3

| ID | Tarea | Responsable |
|---|---|---|
| S3-C1 | Estrategia de pruebas del sprint e inventario de casos | Integrante 2 |
| S3-C2 | Pruebas de reconocimiento (exploración automática de la app) | Integrante 3 |
| S3-C3 | Pruebas de fragmentación en varios dispositivos y versiones de Android; paso de `develop` a `release` | Integrante 4 |
| S3-C4 | Reporte de defectos encontrados | Integrante 1 |
| S3-C5 | Generar el APK y actualizar el README con instrucciones de instalación | Integrante 2 |
| S3-C6 | Documentación de diseño y arquitectura en la wiki | Integrante 3 |
| S3-C7 | Retrospectiva del sprint | Integrante 1 |

<br>
<br>

## Backlog alterno

Estas historias no forman parte del compromiso. Se pasan al tablero, en este orden, solo si el Sprint 3 avanza según lo planeado. Cada una se divide en las mismas seis tareas que las demás.

| Orden | HU | Historia | Puntos | Nota |
|---|---|---|---|---|
| A1 | HU13 | Crear premios | 3 | Solo tiene sentido junto con HU14 |
| A2 | HU14 | Agregar un premio a un artista | 5 | Depende de HU13 o de premios existentes |
| A3 | HU11 | Agregar un álbum a un coleccionista | 5 | El backend no distingue entre vender e intercambiar; acordar la interpretación con los tutores |

<br>
<br>

## Pendientes

- Fechas de inicio y cierre de cada sprint (milestones).
- Reemplazar Integrante 1, 2, 3 y 4 por los nombres de los integrantes.
