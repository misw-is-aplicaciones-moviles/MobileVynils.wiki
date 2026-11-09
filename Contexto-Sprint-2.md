
# Contexto de la Aplicación Bajo Pruebas: Sprint 2

## 1. Información general

| Campo | Descripción |
|---|---|
| **Nombre de la aplicación** | MobileVynils |
| **Versión** | 2.0.0 |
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

Esta funcionalidad permite a los usuarios visualizar en un solo listado a los músicos y las bandas registrados, ordenados por nombre. Cada fila presenta la imagen, el nombre, el tipo de artista con su año ("Músico · 1948" o "Banda · desde 1970") y una línea adicional con la cantidad de álbumes, la cantidad de integrantes de una banda o la banda a la que pertenece un músico. Un filtro con las opciones "Todos", "Músicos" y "Bandas" permite acotar el listado sin volver a consultar el servidor, y la selección se conserva al rotar el dispositivo. Desde el listado, el usuario puede seleccionar un artista para acceder a su detalle.

Los artistas consultados se almacenan de manera local. Sin conexión, la aplicación muestra el listado guardado junto con el aviso "Sin conexión. Mostrando los datos guardados". Si no hay artistas almacenados, presenta un mensaje de error con la opción de reintentar. El usuario también puede deslizar el listado hacia abajo para actualizarlo. Si falla la consulta de músicos o la de bandas, la carga completa se considera fallida y nunca se muestra un listado incompleto.

### 4.2. FC-06 Consultar el detalle de un artista (HU04)

Esta funcionalidad permite a los usuarios consultar la información completa de un músico o de una banda. La vista presenta la imagen, el nombre, la descripción y la fecha de nacimiento del músico o de creación de la banda. Incluye la sección "Álbumes · N" en ambos casos y, para las bandas, la sección "Integrantes · N". También muestra la sección de premios, con los premios asignados al artista y su fecha de premiación. Desde el detalle, el usuario puede abrir un álbum o, en una banda, el detalle de uno de sus integrantes, y volver al artista de origen. También se accede a este detalle desde el artista de un álbum.

Cuando una sección no tiene elementos, se muestra un mensaje específico sin ocultar el resto de la información. Si el artista no existe, falla la conexión o el servidor responde con un error, la aplicación muestra un mensaje que lo informa, con la opción de reintentar, sin cierres inesperados.

### 4.3. FC-07 Consultar el listado de coleccionistas (HU05)

Esta funcionalidad permite a los usuarios visualizar los coleccionistas registrados, ordenados por nombre. Cada fila presenta un avatar con las iniciales, el nombre, el correo electrónico y una línea con la cantidad de álbumes y de artistas favoritos ("2 álbumes · 3 favoritos"), o "Sin álbumes aún" cuando el coleccionista no tiene álbumes. Desde el listado, el usuario puede seleccionar un coleccionista para acceder a su detalle.

Al igual que el listado de artistas, la información se almacena localmente. Sin conexión, se muestran los datos guardados con su aviso. Si no existen datos almacenados, se presenta un mensaje de error con la opción de reintentar. El listado admite actualizarse deslizándolo hacia abajo y presenta un estado vacío cuando no hay coleccionistas.

### 4.4. FC-08 Consultar el detalle de un coleccionista (HU06)

Esta funcionalidad permite a los usuarios consultar la información de un coleccionista: su nombre con avatar de iniciales, su teléfono y su correo electrónico. Incluye la sección "Artistas favoritos · N", con el nombre y el tipo de cada artista, y la sección "Sus álbumes · N", con el precio de cada álbum y su estado, "Disponible" o "No disponible". Desde el detalle, el usuario puede abrir uno de esos álbumes o el detalle de un artista favorito.

Si el coleccionista no existe, la aplicación muestra "No encontramos este coleccionista". Ante un problema de conexión o un error del servidor, presenta el mensaje correspondiente con la opción de reintentar. La carga combina la información del coleccionista y la de sus álbumes: si cualquiera de las dos consultas falla, no se muestra un detalle incompleto.

### 4.5. FC-09 Crear premios (HU13)

Esta funcionalidad permite a los usuarios con rol de coleccionista registrar un premio nuevo desde la tarjeta "Crear un premio nuevo" del selector de premios. El formulario solicita el nombre, la descripción y la organización que lo otorga, y todos los campos son obligatorios. Al crearlo, la aplicación regresa al selector con el premio nuevo seleccionado y muestra el mensaje "Premio creado". Así el usuario puede continuar directamente con su asignación.

Antes del registro, la aplicación valida que ningún campo esté vacío ni contenga solo espacios, y muestra "Campo obligatorio" bajo cada campo incompleto. Cancelar o cerrar el formulario no registra información. Si no es posible confirmar el registro, por ejemplo por una desconexión o un error del servidor, la aplicación bloquea el reenvío y permite comprobar si el premio quedó guardado, para evitar premios duplicados.

### 4.6. FC-10 Agregar un premio a un artista (HU14)

Esta funcionalidad permite a los usuarios con rol de coleccionista asignar un premio a un músico o a una banda desde su detalle. El selector "Elegir premio" presenta los premios disponibles con su organización, permite buscarlos por nombre e identifica con "YA ASIGNADO" los que el artista ya tiene, que no pueden seleccionarse de nuevo. Tras elegir un premio, una hoja inferior solicita la fecha de premiación, que es obligatoria: el botón "Asignar premio" permanece deshabilitado hasta seleccionarla. Al asignarlo, la aplicación regresa al detalle del artista con el premio incluido, el contador actualizado y el mensaje "Premio asignado al artista".

Cuando ocurre un error, la aplicación conserva el premio y la fecha elegidos y lo informa sin afirmar que la asignación se realizó. Si el resultado no puede confirmarse, no repite el envío automáticamente y verifica el estado real antes de permitir una nueva asignación.

### 4.7. FC-11 Agregar un álbum a un coleccionista (HU11)

Esta funcionalidad permite a los usuarios con rol de coleccionista agregar un álbum a la colección de un coleccionista desde su detalle, mediante la opción "Agregar álbum". El selector "Elegir álbum" permite buscar en el catálogo e identifica con "Ya agregado" los álbumes que ya pertenecen a la colección, que no pueden seleccionarse. Tras elegir un álbum, una hoja inferior solicita el precio y el estado, "Disponible" o "No disponible". Al agregarlo, la aplicación regresa al detalle del coleccionista, donde el álbum aparece en "Sus álbumes" con su precio y su estado.

Antes de guardar, la aplicación verifica que el precio sea mayor que cero y que se haya seleccionado un estado, y muestra "Ingresa un precio mayor a 0" o "Selecciona un estado" cuando corresponde. Si falla la conexión, la hoja permanece abierta con los datos ingresados y un mensaje de error, de modo que el usuario pueda reintentar sin agregar el álbum dos veces.

---

## 5. Roles de usuario

Al ingresar a MobileVynils, el usuario puede seleccionar uno de los siguientes roles:

| Rol | Descripción | Permisos |
|---|---|---|
| **Visitante** | Usuario que accede para explorar información musical. | Consultar el catálogo y el detalle de los álbumes, los listados y detalles de artistas y de coleccionistas, incluidos sus integrantes, premios, artistas favoritos y álbumes. |
| **Coleccionista** | Usuario que puede consultar y gestionar contenido musical. | Todo lo anterior, más crear álbumes y asociarles canciones (Sprint 1), y crear premios, asignarlos a artistas y agregar álbumes a un coleccionista (Sprint 2). |

La selección del rol determina las funcionalidades disponibles dentro de la aplicación. El rol se muestra en todas las pantallas y puede cambiarse en cualquier momento.

---

## 6. Delimitación del alcance

Durante el Sprint 2, las actividades de pruebas se enfocan en las siete funcionalidades relacionadas con artistas, premios y coleccionistas.

Las funcionalidades del Sprint 1, FC-01 a FC-04, no se rediseñan en esta iteración, pero se incluyen en las pruebas de regresión para confirmar que siguen funcionando con los cambios del Sprint 2.

Quedan fuera del alcance las historias del Sprint 3: comentar un álbum (HU09), agregar artistas favoritos (HU10), agregar músicos a una banda (HU12) y agregar un álbum a un artista (HU15). Por esa razón, la opción "Agregar favorito" del detalle de un coleccionista se muestra deshabilitada.

La validación se concentra en los flujos de consulta y en las nuevas operaciones de escritura, considerando las restricciones por rol, el manejo de errores, el comportamiento sin conexión y la prevención de registros duplicados.

---

## 7. Documentación relacionada

Para consultar los demás elementos que conforman la estrategia de pruebas del Sprint 2, se dispone de las siguientes páginas:

- [Arquitectura](Arquitectura-Sprint-2): diagramas de clases, componentes y paquetes de la aplicación.
- [Objetivos y enfoque de pruebas](Objetivos-y-Enfoque-de-Pruebas-Sprint-2): objetivos SMART y técnicas, niveles y tipos de pruebas seleccionados.
- [Planificación y recursos](Planificacion-y-Recursos-Sprint-2): cronograma, presupuesto, recursos y distribución del esfuerzo.
