
# Contexto de la Aplicación Bajo Pruebas: Sprint 2

## 1. Información general

| Campo | Descripción |
|---|---|
| **Nombre de la aplicación** | MobileVynils |
| **Versión** | Por definir |
| **Plataforma** | Android |
| **Lenguaje de desarrollo** | Kotlin |
| **Iteración** | Sprint 2 |
| **Periodo** | 2 al 15 de noviembre de 2026 |
| **Funcionalidades principales** | Consulta de artistas y coleccionistas, premios y álbumes de un coleccionista |

## 2. Descripción de la aplicación

**MobileVynils** es una aplicación móvil para dispositivos Android, desarrollada en Kotlin, cuyo propósito es facilitar la consulta y gestión de información relacionada con el mundo de la música.

La aplicación permite a los usuarios explorar un catálogo de álbumes, artistas y coleccionistas, así como consultar información detallada sobre estos. Adicionalmente, ofrece funcionalidades para la creación de contenido y la gestión de información musical, según el rol del usuario.

Durante el **Sprint 2**, el desarrollo y las pruebas se concentran en las funcionalidades de consulta de artistas y coleccionistas, incluyendo sus listados y sus vistas de detalle, así como en la creación de premios, su asignación a artistas y la adición de álbumes a un coleccionista. Con este sprint se completa el MVP.

## 3. Alcance funcional del Sprint 2

La estrategia de pruebas contempla siete funcionalidades principales, identificadas como **FC-05 a FC-11**, correspondientes a las historias de usuario HU03, HU04, HU05, HU06, HU13, HU14 y HU11.

| Código | Historia de usuario | Funcionalidad |
|---|---|---|
| FC-05 | HU03 | Consultar el listado de artistas |
| FC-06 | HU04 | Consultar el detalle de un artista |
| FC-07 | HU05 | Consultar el listado de coleccionistas |
| FC-08 | HU06 | Consultar el detalle de un coleccionista |
| FC-09 | HU13 | Crear premios |
| FC-10 | HU14 | Agregar un premio a un artista |
| FC-11 | HU11 | Agregar un álbum a un coleccionista |

Estas funcionalidades constituyen el alcance principal de validación durante la segunda iteración.

---

## 4. Funcionalidades principales

### 4.1. FC-05 Consultar el listado de artistas (HU03)

_Por completar: qué muestra el listado (músicos y bandas, `GET /musicians` y `GET /bands`), el filtro por tipo y el comportamiento sin conexión._

### 4.2. FC-06 Consultar el detalle de un artista (HU04)

_Por completar: variantes de músico y banda (`GET /musicians/:id` y `GET /bands/:id`), datos presentados, navegación y manejo de errores._

### 4.3. FC-07 Consultar el listado de coleccionistas (HU05)

_Por completar: datos de cada coleccionista (`GET /collectors`), estados de carga, vacío y error._

### 4.4. FC-08 Consultar el detalle de un coleccionista (HU06)

_Por completar: contacto, artistas favoritos y álbumes con precio y estado (`GET /collectors/:id` y `GET /collectors/:id/albums`), y manejo de errores._

### 4.5. FC-09 Crear premios (HU13)

_Por completar: flujo desde el detalle del artista hasta "Nuevo premio" (`POST /prizes`), validaciones por campo y manejo de errores._

### 4.6. FC-10 Agregar un premio a un artista (HU14)

_Por completar: elección del premio, fecha de premiación (`POST /prizes/:prizeId/musicians/:musicianId` y `POST /prizes/:prizeId/bands/:bandId`) y manejo de errores._

### 4.7. FC-11 Agregar un álbum a un coleccionista (HU11)

_Por completar: elección del álbum, precio y estado (`POST /collectors/:collectorId/albums/:albumId`), validaciones y manejo de errores._

---

## 5. Roles de usuario

Al ingresar a MobileVynils, el usuario puede seleccionar uno de los siguientes roles:

| Rol | Descripción | Permisos |
|---|---|---|
| **Visitante** | Usuario que accede para explorar información musical. | _Por completar para el Sprint 2._ |
| **Coleccionista** | Usuario que puede consultar y gestionar contenido musical. | _Por completar para el Sprint 2._ |

La selección del rol determina las funcionalidades disponibles dentro de la aplicación.

---

## 6. Delimitación del alcance

Durante el Sprint 2, las actividades de pruebas se enfocan en las siete funcionalidades relacionadas con artistas, premios y coleccionistas.

_Por completar: qué queda fuera del alcance (por ejemplo, las acciones de gestión de HU09, HU10, HU12 y HU15) y qué funcionalidades del Sprint 1 entran solo en regresión._

---

## 7. Documentación relacionada

Para consultar los demás elementos que conforman la estrategia de pruebas del Sprint 2, se dispone de las siguientes páginas:

- [Arquitectura](Arquitectura-Sprint-2): diagramas de clases, componentes y paquetes de la aplicación.
- [Objetivos y enfoque de pruebas](Objetivos-y-Enfoque-de-Pruebas-Sprint-2): objetivos SMART y técnicas, niveles y tipos de pruebas seleccionados.
- [Planificación y recursos](Planificacion-y-Recursos-Sprint-2): cronograma, presupuesto, recursos y distribución del esfuerzo.
