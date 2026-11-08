# Inventario de pruebas: Sprint 2

## Descripción general

El inventario de pruebas tiene como propósito identificar, organizar y documentar los escenarios de prueba definidos para la aplicación **MobileVynils**, de acuerdo con las funcionalidades desarrolladas durante el Sprint 2.

Los escenarios se encuentran organizados por historia de usuario, lo que facilita su consulta, seguimiento y trazabilidad respecto a los requerimientos funcionales de la aplicación.

En total, se contemplan **_N_ escenarios de prueba**, distribuidos en **_N_ pruebas automatizadas y _N_ pruebas manuales**.

## Clasificación de escenarios

Los escenarios se clasifican según las condiciones evaluadas:

- **Positivo:** verifica el comportamiento esperado utilizando datos válidos.
- **Negativo:** evalúa cómo responde la aplicación ante datos inválidos o situaciones de error.
- **Mixto:** combina condiciones de error y recuperación dentro de un mismo escenario.

---

## HU03: Consultar el listado de artistas

**Funcionalidad:** FC-05: Consultar el listado de artistas.

Se definen doce escenarios para verificar los datos de cada artista, el orden por nombre, los filtros por tipo, la ausencia de la acción de creación en ambos roles, la actualización de la lista, la navegación al detalle y el comportamiento ante problemas de conexión.

**Total:** 12 escenarios | **Automatizados:** 11 | **Manuales:** 1

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-51** | 03/11/2026 | **Consultar artistas como visitante:** Se muestran músicos y bandas ordenados por nombre, con su tipo y año, incluidos los artistas creados para la prueba y los de los datos iniciales. El filtro Todos está seleccionado y no aparece el botón "+". | Positivo | Automatizada |
| **PE-52** | 03/11/2026 | **Consultar artistas como coleccionista:** Al entrar con este rol y abrir la pestaña Artistas se muestra la misma información en el mismo orden, sin el botón "+". | Positivo | Automatizada |
| **PE-53** | 03/11/2026 | **Tercera línea de cada fila:** Las bandas muestran sus álbumes e integrantes, como "2 álbumes · 2 integrantes" o "1 álbum · 1 integrante". Sus integrantes muestran "Integrante de" y el nombre de la banda; los demás músicos muestran sus álbumes. | Positivo | Automatizada |
| **PE-54** | 03/11/2026 | **Filtrar músicos:** Al elegir Músicos se muestran solo músicos, ordenados por nombre, con ese filtro seleccionado. | Positivo | Automatizada |
| **PE-55** | 03/11/2026 | **Filtrar bandas:** Al elegir Bandas se muestran solo bandas, ordenadas por nombre, con ese filtro seleccionado. | Positivo | Automatizada |
| **PE-56** | 03/11/2026 | **Volver a todos los artistas:** Desde el filtro Bandas, al elegir Todos vuelven a mostrarse músicos y bandas. | Positivo | Automatizada |
| **PE-57** | 03/11/2026 | **Conservar el filtro al recrear la pantalla:** Con Músicos seleccionado, después de recrear la actividad se conserva el filtro y la lista sigue mostrando solo músicos. | Positivo | Automatizada |
| **PE-58** | 03/11/2026 | **Error sin datos guardados y reintento:** Sin artistas guardados y con la conexión al backend cortada, al abrir la pestaña se muestra "No se pudieron cargar los artistas" con la opción Reintentar. Al restablecer la conexión y tocar Reintentar, se carga la lista. | Mixto | Automatizada |
| **PE-59** | 03/11/2026 | **Actualizar sin conexión con la lista guardada:** Con la lista abierta y la conexión cortada, al deslizar hacia abajo se muestra "Sin conexión. Mostrando los datos guardados" y las filas se conservan. | Negativo | Automatizada |
| **PE-60** | 03/11/2026 | **Actualizar la lista:** Con la lista abierta se crea un músico en el backend. Al deslizar hacia abajo, aparece con su tipo, año y "0 álbumes". | Positivo | Automatizada |
| **PE-61** | 03/11/2026 | **Abrir el detalle desde la lista:** Al tocar la fila de una banda se abre su detalle con el identificador y el tipo de ese artista. | Positivo | Automatizada |
| **PE-62** | 08/11/2026 | **Abrir la aplicación sin conexión con artistas guardados:** Se cierra la aplicación después de consultar la lista y se desactiva la red del dispositivo. Al abrirla, se muestran los artistas guardados con el aviso "Sin conexión. Mostrando los datos guardados", sin cierres inesperados. Al recuperar la red y deslizar hacia abajo, la lista se actualiza. | Mixto | Manual |

---

## HU04: Consultar el detalle de un artista

**Funcionalidad:** FC-06: Consultar el detalle de un artista.

Se definen seis escenarios para verificar la información del artista, la navegación hacia álbumes e integrantes, la conservación del estado, el manejo de secciones vacías, las diferencias entre roles y la respuesta ante un artista inexistente.

**Total:** 6 escenarios | **Automatizados:** 6 | **Manuales:** 0

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-34** | 05/11/2026 | **Consultar músico, abrir un álbum y conservar el estado:** Como Visitante, se muestran nombre, descripción, año de nacimiento y contador de los ocho álbumes preparados para la prueba, sin acciones de escritura. Se abre el último álbum y se regresa al músico. Al recrear la actividad se conservan la fila visible, la posición y el rol; la pestaña Artistas permite regresar al listado. | Positivo | Automatizada |
| **PE-35** | 05/11/2026 | **Consultar banda y navegar a un integrante como coleccionista:** Se muestran la cabecera de banda, su año de creación y el contador de los seis integrantes preparados. Se localiza el último integrante mediante desplazamiento, se abre su detalle de músico y Atrás devuelve a la banda conservando el rol. Agregar premio abre el selector de HU14; una búsqueda sin coincidencias muestra el mensaje correspondiente y cerrar devuelve a la banda. | Mixto | Automatizada |
| **PE-36** | 05/11/2026 | **Artistas con secciones vacías:** Un músico sin álbumes conserva su detalle y muestra el mensaje de álbumes vacíos. Una banda sin integrantes ni álbumes conserva su detalle y muestra ambos mensajes informativos. | Positivo | Automatizada |
| **PE-37** | 05/11/2026 | **Abrir artista desde un álbum y regresar al origen:** El enlace del artista en HU02 abre el detalle del músico asociado y selecciona la pestaña Artistas. Atrás regresa al mismo álbum y selecciona Álbumes. Al eliminar el músico preparado y volver a consultar el álbum, se muestra “sin artista” y el enlace deja de ser interactivo. | Mixto | Automatizada |
| **PE-38** | 05/11/2026 | **Cambiar de rol desde el detalle:** Como Coleccionista, se abre el selector de premios y se regresa al detalle. El chip de rol abre el selector de roles sin barra inferior. Al entrar nuevamente como Visitante, se conserva ese rol y no aparece Agregar premio; Atrás devuelve al catálogo de artistas con el mismo rol. | Positivo | Automatizada |
| **PE-39** | 05/11/2026 | **Consultar un músico eliminado:** Después de cargar su fila en el catálogo se elimina el músico preparado para la prueba. Abrir la fila muestra el estado de artista inexistente; reintentar mantiene ese estado mientras continúa eliminado. La cabecera permite regresar al listado sin mostrar una acción de creación. | Negativo | Automatizada |

---
## HU05: Consultar el listado de coleccionistas

**Funcionalidad:** FC-07: Consultar el listado de coleccionistas.

Se definen seis escenarios para verificar los datos de cada coleccionista, el orden por nombre, la ausencia de la acción de creación en ambos roles, la actualización de la lista, la navegación al detalle y el manejo de fallos de conexión con y sin datos guardados.

**Total:** 6 escenarios | **Automatizados:** 6 | **Manuales:** 0

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-45** | 04/11/2026 | **Consultar coleccionistas como visitante:** El coleccionista creado para la prueba se muestra con su número de posición, iniciales, nombre, correo y "Sin álbumes aún". Cada coleccionista que responde `GET /collectors` aparece con su número, nombre, correo y resumen de álbumes y favoritos. La lista está ordenada por nombre sin distinguir mayúsculas y no muestra el botón "+". | Positivo | Automatizada |
| **PE-46** | 04/11/2026 | **Consultar coleccionistas como coleccionista:** Al entrar con este rol, el catálogo muestra el botón "+". Al abrir la pestaña Coleccionistas se ve la misma información y el mismo orden que como visitante, y el "+" ya no se muestra. | Positivo | Automatizada |
| **PE-47** | 04/11/2026 | **Error sin datos guardados y reintento:** Sin coleccionistas guardados y con la conexión al backend cortada, al abrir la pestaña se muestra "No se pudieron cargar los coleccionistas" con la opción Reintentar. Al restablecer la conexión y tocar Reintentar, se carga la lista con los datos del coleccionista creado. | Mixto | Automatizada |
| **PE-48** | 04/11/2026 | **Actualizar sin conexión con la lista guardada:** Con la lista abierta y la conexión cortada, al deslizar hacia abajo se muestra "Sin conexión. Mostrando los datos guardados". La fila del coleccionista conserva su número, iniciales, nombre y correo. | Negativo | Automatizada |
| **PE-49** | 04/11/2026 | **Actualizar la lista:** Con la lista abierta se crea un coleccionista en el backend. Al deslizar hacia abajo, aparece con su número, iniciales, nombre, correo y "Sin álbumes aún". | Positivo | Automatizada |
| **PE-50** | DD/11/2026 | **Abrir el detalle desde la lista:** Al tocar la fila de un coleccionista se abre su detalle con el identificador de ese coleccionista y se muestra la sección "Teléfono". | Positivo | Automatizada |


---

## HU06: Consultar el detalle de un coleccionista

**Funcionalidad:** FC-08: Consultar el detalle de un coleccionista.

Se definen siete escenarios para verificar el contacto, los favoritos y los álbumes con su precio y estado, la diferencia entre visitante y coleccionista, las secciones vacías y la recuperación ante un coleccionista inexistente o una falla de conexión.

**Total:** 7 escenarios | **Automatizados:** 7 | **Manuales:** 0 | **Ejecutados:** 0

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-27** | 05/11/2026 | **Detalle como visitante.** Se abre un coleccionista que ya está en la lista. Salen, sin cuerpo, `GET /collectors/:id` y `GET /collectors/:id/albums` de ese id. Se ve "Coleccionista", las iniciales y el nombre, el teléfono y el correo devueltos. "Artistas favoritos · N" y "Sus álbumes · N" coinciden con el tamaño de cada respuesta. No aparecen "Agregar favorito" ni "Agregar álbum". Los comentarios del GET no se muestran. | Positivo | Automatizada |
| **PE-28** | 05/11/2026 | **Detalle como coleccionista.** Sobre el coleccionista abierto, las dos lecturas y los datos de contacto coinciden con la respuesta. El rol Coleccionista ve "Agregar favorito" y "Agregar álbum" deshabilitados. Pulsarlos no abre otra pantalla y no envía POST. Cambiar el rol no repite la consulta. | Positivo | Automatizada |
| **PE-29** | 05/11/2026 | **Álbumes del detalle.** La sección refleja `GET /collectors/:id/albums` del coleccionista abierto. Cada álbum muestra su nombre, `$` más el precio entero y "Disponible" o "No disponible" según `Active` o `Inactive`. Tocarlo abre el detalle de ese álbum. Si la respuesta no trae álbumes, el conteo es 0 y se muestra "Sin álbumes aún". | Positivo | Automatizada |
| **PE-30** | 05/11/2026 | **Favoritos del detalle.** La sección refleja los favoritos de `GET /collectors/:id`. Cada uno muestra su nombre y "Músico" o "Banda" según traiga solo `birthDate` o solo `creationDate`. Tocarlo abre el detalle de ese artista. Si no hay favoritos, el conteo es 0 y se muestra "Aún no tiene artistas favoritos." | Positivo | Automatizada |
| **PE-31** | 05/11/2026 | **Coleccionista inexistente.** Ante HTTP 404 en la consulta del detalle se muestra "No encontramos este coleccionista" y "El coleccionista ya no está disponible. Puedes reintentar o regresar." Reintentar sigue visible. Atrás vuelve a la lista y la app sigue abierta. | Negativo | Automatizada |
| **PE-32** | 05/11/2026 | **Sin conexión y reintento.** Con la red cortada al abrir el detalle, la carga falla con "No se pudo cargar el coleccionista" y "Revisa tu conexión e inténtalo de nuevo." Al recuperar la red, Reintentar reenvía los dos GET de ese id con `Cache-Control: no-cache` y sin cuerpo, y pinta el coleccionista consultado. La pantalla no queda cargando. | Mixto | Automatizada |
| **PE-33** | 05/11/2026 | **Rotación y pestaña Coleccionistas.** Después de abrir el detalle, rotar conserva ese mismo coleccionista. Pulsar otra vez la pestaña Coleccionistas regresa a la lista, con esa pestaña seleccionada. | Positivo | Automatizada |

---

## HU13: Crear premios

**Funcionalidad:** FC-09: Crear premios.

Se definen siete escenarios para verificar la creación del premio y su continuidad hasta la asignación, los campos obligatorios, la cancelación sin escritura, los toques repetidos, el resultado incierto ante una falla de conexión y la presentación del formulario en un dispositivo físico.

**Total:** 7 escenarios | **Automatizados:** 6 | **Manuales:** 1

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-63** | 05/11/2026 | **Crear un premio y volver al selector:** Como Coleccionista, desde "Elegir premio" se completa el formulario con espacios sobrantes. Se regresa al selector con el aviso "Premio creado", sin cubrir el botón Continuar. El premio es la primera fila y queda seleccionado. El backend registra un único premio con los valores recortados y el aviso no reaparece al recrear la actividad. | Positivo | Automatizada |
| **PE-64** | 05/11/2026 | **Campos obligatorios sin enviar:** Con el formulario vacío, "Crear premio" muestra "Campo obligatorio" en los tres campos. Un nombre con solo espacios mantiene el error únicamente en ese campo. Los datos y el error se conservan al recrear la actividad; escribir un nombre retira su error. El backend no registra ningún premio. | Negativo | Automatizada |
| **PE-65** | 05/11/2026 | **Cancelar y cerrar sin escritura:** Con un premio elegido en el selector, se abre el formulario, se escribe y se toca Cancelar; se repite con la X. En ambos casos se regresa al selector con el mismo premio elegido, sin aviso, el formulario vuelve a abrirse vacío y el backend no cambia. | Positivo | Automatizada |
| **PE-66** | 05/11/2026 | **Crear y continuar hasta la asignación:** Con el premio recién creado se elige una fecha y se asigna al artista. El detalle muestra el premio y el backend registra la asociación con ese premio y esa fecha. | Positivo | Automatizada |
| **PE-67** | 05/11/2026 | **Toques repetidos en "Crear un premio nuevo":** Dos toques seguidos abren un solo formulario; al cerrarlo con la X se regresa directamente al selector. | Positivo | Automatizada |
| **PE-68** | 05/11/2026 | **Resultado incierto sin duplicar el premio:** Al interrumpir el envío se muestra que no se pudo confirmar si el premio se guardó, los campos se bloquean y el botón cambia a Comprobar. Sin conexión se muestra "No se pudo comprobar". Al restablecerla se muestra que el premio no aparece en el catálogo y "Crear premio" vuelve a estar disponible. Al final existe un único premio con ese nombre. | Mixto | Automatizada |
| **PE-69** | 08/11/2026 | **Formulario con fuente grande y rotación real:** En un dispositivo físico, con el tamaño de fuente del sistema al máximo, los campos, los errores y los botones de "Nuevo premio" se pueden leer y usar. Al girar el dispositivo se conserva lo escrito, sin cierres inesperados. | Positivo | Manual |

---

## HU14: Agregar un premio a un artista

**Funcionalidad:** FC-10: Agregar un premio a un artista.

Se definen cinco escenarios para verificar la asignación a ambos tipos de artista, la búsqueda y las restricciones de selección, la fecha obligatoria, la conservación de entradas, la cancelación y la recuperación de un fallo de red.

La creación de un premio nuevo pertenece a HU13 y no se presenta como implementada o validada por estos escenarios.

**Total:** 5 escenarios | **Automatizados:** 5 | **Manuales:** 0

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-40** | 05/11/2026 | **Asignar un premio a un músico:** Desde su detalle como Coleccionista, se busca y selecciona el premio preparado. Sin fecha no se permite guardar; al elegirla y confirmar se registra la asignación y se vuelve al detalle con aviso de éxito, contador actualizado, nombre, organización, fecha y fila resaltada. El GET del artista confirma una única asociación y la fecha en medianoche UTC; recrear la actividad no duplica la asignación. | Positivo | Automatizada |
| **PE-41** | 05/11/2026 | **Asignar un premio a una banda:** Se completa el mismo recorrido para una banda. El detalle muestra el premio asignado y sus datos; el GET de la banda confirma una única asociación con la fecha elegida. Recrear la actividad conserva el premio sin duplicarlo. | Positivo | Automatizada |
| **PE-42** | 05/11/2026 | **Buscar premios y bloquear asignaciones propias:** La búsqueda por nombre muestra el premio ya asignado al artista con su aviso visible y no habilita Continuar al intentar seleccionarlo. Una consulta sin coincidencias muestra el estado vacío. Un premio asignado únicamente a otro artista sí puede seleccionarse y habilita Continuar. Cerrar el selector conserva el contador y las asociaciones originales. | Mixto | Automatizada |
| **PE-43** | 05/11/2026 | **Fecha obligatoria, recreación y cancelación sin escritura:** Sin fecha, Asignar premio permanece deshabilitado. Elegir una fecha y recrear la actividad conserva la fecha, el premio y el contexto del artista. Cerrar y reabrir la hoja conserva las entradas; volver a cerrarla y cancelar el selector devuelve al detalle sin registrar una asociación. | Mixto | Automatizada |
| **PE-44** | 05/11/2026 | **Fallo de red y recuperación con revisión del artista:** Al interrumpir el envío se muestra el estado de resultado incierto y se bloquea otro envío desde esa hoja. Se restablece la conexión y se comprueba que no se registró una asociación. Revisar el artista devuelve al detalle sin premios nuevos; iniciar una nueva asignación explícita permite guardar una sola asociación y actualizar el detalle. | Mixto | Automatizada |

---

## HU11: Agregar un álbum a un coleccionista

**Funcionalidad:** FC-11: Agregar un álbum a un coleccionista.

Se definen ocho escenarios E2E para verificar que el coleccionista elige un álbum del catálogo, indica un precio entero y un estado, y lo asocia al coleccionista abierto. El envío es un único `POST /collectors/{collectorId}/albums/{albumId}` cuyo cuerpo contiene exactamente `price` y `status`. `price` es un entero de 1 a 999999. `status` sale como `Active` cuando se elige Disponible y como `Inactive` cuando se elige No disponible. El detalle se actualiza con la consulta posterior del coleccionista: el precio se muestra como `$ %d` y el estado como Disponible o No disponible.

El visitante no tiene la acción. Un álbum ya presente en ese coleccionista no se puede volver a elegir. Los datos son un coleccionista y álbumes creados para la prueba, leídos de la respuesta de esa ejecución.

**Total:** 8 escenarios | **Automatizados:** 8 | **Manuales:** 0

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-70** | 05/11/2026 | **Agregar un álbum disponible:** Con el rol Coleccionista se abre el detalle del coleccionista creado para la prueba. El botón Agregar álbum está habilitado. El botón Agregar favorito se muestra y no responde al toque. Al tocar Agregar álbum se abre Elegir álbum, con el texto "para la colección de" seguido del nombre de ese coleccionista. Se elige un álbum que todavía no está en su colección. El botón inferior muestra "Continuar con «Nombre del álbum»". La hoja Precio y estado muestra el subtítulo "Nombre del álbum · Nombre del coleccionista". El teclado deja el precio en 150 dólares, con el signo pegado al número, y se elige Disponible. Al tocar Agregar a la colección se envía una sola vez POST /collectors/:id/albums/:albumId, con price 150 y status Active. Se vuelve al detalle y aparece el aviso "Álbum seleccionado:" seguido del nombre del álbum. El título de la sección queda en "Sus álbumes · N", con un álbum más que antes. La fila muestra el nombre, el precio con un espacio después del signo y Disponible. La consulta de ese coleccionista trae una sola asociación, con ese precio y Active.  | Positivo | Automatizada |
| **PE-71** | 05/11/2026 | **Precio mínimo y precio tope, con los dos estados:** En un álbum se pulsa solo el dígito 1 y Disponible. La hoja muestra $1 y el POST lleva `price` 1 y `status` `Active`. El detalle muestra "$ 1" y Disponible. En otro álbum se siguen ingresando dígitos después de llegar a 999999 y se elige No disponible. La hoja permanece en $999999 y el POST lleva `price` 999999 y `status` `Inactive`. El detalle muestra "$ 999999" y No disponible. Cada álbum queda asociado una sola vez. | Positivo | Automatizada |
| **PE-72** | 05/11/2026 | **Precio vacío y estado sin elegir:** Con la hoja en $0 y sin estado, Agregar a la colección sigue habilitado y muestra "Ingresa un precio mayor a 0" y "Selecciona un estado". No sale ningún POST. Escribir 1 quita solo el error del precio y la hoja muestra $1. Pulsar de nuevo, todavía sin estado, deja únicamente "Selecciona un estado". Borrar el último dígito vuelve a $0. Limpiar desde un precio de varios dígitos también vuelve a $0. Elegir Disponible o No disponible quita el error del estado. Al cerrar, el coleccionista conserva la cantidad de álbumes previa. | Negativo | Automatizada |
| **PE-73** | 05/11/2026 | **El visitante no agrega álbumes:** Como Visitante, el detalle del mismo coleccionista no muestra Agregar álbum ni Agregar favorito. No se abre Elegir álbum y no sale ningún POST. La cantidad de álbumes y sus precios permanecen iguales a la consulta del coleccionista. | Negativo | Automatizada |
| **PE-74** | 05/11/2026 | **Cancelar, cerrar y un solo formulario:** Con un álbum elegido, la X del selector vuelve al detalle sin aviso y sin POST. Al repetir el recorrido, dos toques seguidos en Continuar abren una sola hoja. Cancelar regresa al selector con el mismo álbum elegido. La hoja vuelve a abrirse en $0 y sin estado. La X de la hoja hace el mismo regreso. El detalle conserva su cantidad de álbumes y la consulta no tiene una asociación nueva. | Positivo | Automatizada |
| **PE-75** | 05/11/2026 | **Buscar, bloquear el álbum ya agregado y permitir el de otro coleccionista:** La búsqueda, sin distinguir mayúsculas, filtra por nombre del álbum, nombre del artista o género devuelto por el catálogo. Cada fila muestra el artista, o "sin artista", y el género con el año. Una búsqueda sin coincidencias muestra "No se encontraron álbumes" y Continuar permanece en "Selecciona un álbum". El álbum asociado en PE-70 aparece con "Ya agregado", atenuado y sin radio; tocarlo no lo selecciona ni habilita Continuar, y no sale un segundo POST. Un álbum asociado solo a otro coleccionista sí se puede seleccionar y habilita Continuar. Cerrar sin confirmar conserva una sola asociación del primer álbum. | Mixto | Automatizada |
| **PE-76** | 05/11/2026 | **Pérdida de conexión al guardar y un solo reintento:** Con precio y estado completos se corta la conexión al backend antes de Agregar a la colección. La hoja sigue abierta, conserva el precio y el estado, y muestra "No se pudo conectar. Revisa tu conexión e inténtalo de nuevo." No queda una asociación nueva. Al restablecer la conexión, el mismo toque envía un único POST con ese `price` y ese `status`. El detalle muestra el álbum una sola vez, con el precio y el estado enviados. | Mixto | Automatizada |
| **PE-77** | 05/11/2026 | **Error al abrir el selector y conservar la elección:** Con la conexión cortada, Agregar álbum muestra "No se pudo cargar", "Revisa tu conexión e inténtalo de nuevo." y Reintentar. Al restablecer la conexión, Reintentar carga el catálogo y el contexto del coleccionista. Se busca el álbum creado para la prueba y se selecciona. Al recrear la actividad se conservan el texto buscado, el álbum elegido y el texto "Continuar con «nombre»". No sale ningún POST y el detalle conserva sus álbumes. | Mixto | Automatizada |
---

## Consideraciones generales

- Todos los escenarios corresponden a requerimientos funcionales del Sprint 2.
- La numeración continúa la del [inventario del Sprint 1](Inventario-de-Pruebas), que terminó en PE-26.
- Las fechas registradas corresponden a la planificación y deben actualizarse cuando se realicen las ejecuciones.
- Los escenarios automatizados se relacionan con sus scripts y resultados en la sección correspondiente de la Wiki.
- Las evidencias y reportes de ejecución se encuentran documentados por separado para facilitar su consulta.

Este inventario constituye una referencia para verificar la cobertura de las funcionalidades evaluadas y dar seguimiento a los escenarios definidos durante el proceso de pruebas.
