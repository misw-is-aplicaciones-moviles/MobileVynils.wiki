
# Contexto de la Aplicación Bajo Pruebas

## 1. Información general

| Campo | Descripción |
|---|---|
| **Nombre de la aplicación** | MobileVynils |
| **Versión** | 1.0.0 |
| **Plataforma** | Android |
| **Lenguaje de desarrollo** | Kotlin |
| **Iteración** | Sprint 1 |
| **Periodo** | 19 de octubre al 1 de noviembre de 2026 |
| **Funcionalidades principales** | Consulta y gestión de álbumes musicales |

## 2. Descripción de la aplicación

**MobileVynils** es una aplicación móvil para dispositivos Android, desarrollada en Kotlin, cuyo propósito es facilitar la consulta y gestión de información relacionada con el mundo de la música.

La aplicación permite a los usuarios explorar un catálogo de álbumes, artistas y coleccionistas, así como consultar información detallada sobre estos. Adicionalmente, ofrece funcionalidades para la creación de contenido y la gestión de información musical, según el rol del usuario.

Durante el **Sprint 1**, el desarrollo y las pruebas se concentran en las funcionalidades de consulta y gestión de álbumes, incluyendo la visualización del catálogo, consulta de detalles, creación de álbumes y asociación de canciones.

## 3. Alcance funcional del Sprint 1

La estrategia de pruebas contempla cuatro funcionalidades principales, identificadas como **FC-01 a FC-04**, correspondientes a las historias de usuario HU01, HU02, HU07 y HU08.

| Código | Historia de usuario | Funcionalidad |
|---|---|---|
| FC-01 | HU01 | Consultar el catálogo de álbumes |
| FC-02 | HU02 | Consultar el detalle de un álbum |
| FC-03 | HU07 | Crear un álbum |
| FC-04 | HU08 | Asociar canciones a un álbum |

Estas funcionalidades constituyen el alcance principal de validación durante la primera iteración.

---

## 4. Funcionalidades principales

### 4.1. FC-01 — Consultar el catálogo de álbumes (HU01)

Esta funcionalidad permite a los usuarios visualizar el catálogo de álbumes disponibles en la aplicación, presentando información básica como la portada, el nombre, el artista, el género musical y el año de lanzamiento. Desde el catálogo, el usuario puede seleccionar un álbum para acceder a su información detallada.

En caso de no contar con conexión a internet, la aplicación muestra los álbumes consultados previamente y almacenados de manera local. Si no existen álbumes disponibles en el almacenamiento, se presenta un mensaje de error acompañado de una opción para reintentar la consulta.

### 4.2. FC-02 — Consultar el detalle de un álbum (HU02)

Esta funcionalidad permite a los usuarios consultar la información completa de un álbum seleccionado desde el catálogo. La vista de detalle presenta la portada, el nombre, el artista, el género musical, el sello discográfico, la fecha de lanzamiento y la descripción del álbum. Adicionalmente, incluye la lista de canciones con sus respectivas duraciones, así como los comentarios asociados y sus calificaciones.

Cuando el álbum solicitado no existe o no se encuentra disponible, la aplicación muestra un mensaje de error que informa sobre la situación, sin interrumpir su funcionamiento ni provocar cierres inesperados.

### 4.3. FC-03 — Crear un álbum (HU07)

Esta funcionalidad permite a los usuarios con rol de coleccionista registrar nuevos álbumes mediante un formulario que solicita el nombre, la portada, la fecha de lanzamiento, la descripción, el género musical y el sello discográfico. Todos los campos son obligatorios y tanto el género como el sello discográfico deben seleccionarse de las listas de opciones disponibles en la aplicación.

Antes de realizar el registro, la aplicación valida que la información ingresada esté completa y cumpla con las condiciones establecidas. Si se identifican campos vacíos o datos incorrectos, se muestran los mensajes de error correspondientes para que el usuario pueda corregirlos. Una vez creado correctamente el álbum, este aparece en el catálogo y se presenta un mensaje de confirmación.

### 4.4. FC-04 — Asociar canciones a un álbum (HU08)

Esta funcionalidad permite a los usuarios con rol de coleccionista agregar canciones a un álbum existente mediante un formulario en el que se registra el nombre y la duración de cada canción. Antes de guardar la información, la aplicación verifica que los campos obligatorios estén completos y que la duración cumpla con el formato válido establecido.

Cuando se detectan datos incompletos o incorrectos, la aplicación muestra los mensajes de error correspondientes. Si el registro se realiza correctamente, la canción aparece al final de la lista de canciones del álbum, se actualiza la cantidad de canciones asociadas y se presenta un mensaje de confirmación.

---

## 5. Roles de usuario

Al ingresar a MobileVynils, el usuario puede seleccionar uno de los siguientes roles:

| Rol | Descripción | Permisos |
|---|---|---|
| **Visitante** | Usuario que accede para explorar información musical. | Consultar el catálogo y los detalles de los álbumes. |
| **Coleccionista** | Usuario que puede consultar y gestionar contenido musical. | Consultar álbumes, crear nuevos álbumes y asociar canciones a álbumes existentes. |

La selección del rol determina las funcionalidades disponibles dentro de la aplicación.

---

## 6. Delimitación del alcance

Durante el Sprint 1, las actividades de pruebas se enfocan en las cuatro funcionalidades relacionadas con álbumes y canciones.

Aunque MobileVynils contempla la consulta de artistas y coleccionistas, estas funcionalidades no hacen parte del alcance funcional definido en la presente estrategia de pruebas.

La validación se concentra en los flujos de consulta, creación y asociación de contenido musical, considerando las restricciones por rol, el manejo de errores y el comportamiento de la aplicación ante problemas de conexión.

---

## 7. Documentación relacionada

Para consultar los demás elementos que conforman la estrategia de pruebas del Sprint 1, se dispone de las siguientes páginas:

- [Arquitectura](Arquitectura): diagramas de clases, componentes y paquetes de la aplicación.
- [Objetivos y enfoque de pruebas](Objetivos-y-Enfoque-de-Pruebas): objetivos SMART y técnicas, niveles y tipos de pruebas seleccionados.
- [Planificación y recursos](Planificacion-y-Recursos): cronograma, presupuesto, recursos y distribución del esfuerzo.
