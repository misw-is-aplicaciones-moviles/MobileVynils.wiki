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
| **PE-45** | 04/11/2026 | **Consultar coleccionistas como visitante:** El coleccionista creado para la prueba se muestra con su número de posición, iniciales, nombre, correo y "Sin álbumes aún". Cada coleccionista que responde `GET /collectors` aparece con su número, correo y resumen de álbumes y favoritos. La lista está ordenada por nombre y no muestra el botón "+". | Positivo | Automatizada |
| **PE-46** | 04/11/2026 | **Consultar coleccionistas como coleccionista:** Al entrar con este rol y abrir la pestaña Coleccionistas se muestra la misma información y el mismo orden que como visitante. El botón "+" no se muestra en esta pestaña. | Positivo | Automatizada |
| **PE-47** | 04/11/2026 | **Error sin datos guardados y reintento:** Sin coleccionistas guardados y con la conexión al backend cortada, al abrir la pestaña se muestra "No se pudieron cargar los coleccionistas" con la opción Reintentar. Al restablecer la conexión y tocar Reintentar, se carga la lista con los datos del coleccionista creado. | Mixto | Automatizada |
| **PE-48** | 04/11/2026 | **Actualizar sin conexión con la lista guardada:** Con la lista abierta y la conexión cortada, al deslizar hacia abajo se muestra "Sin conexión. Mostrando los datos guardados". La fila del coleccionista conserva su número, iniciales, nombre y correo. | Negativo | Automatizada |
| **PE-49** | 04/11/2026 | **Actualizar la lista:** Con la lista abierta se crea un coleccionista en el backend. Al deslizar hacia abajo, aparece con sus iniciales, nombre, correo y "Sin álbumes aún". | Positivo | Automatizada |
| **PE-50** | 04/11/2026 | **Abrir el detalle desde la lista:** Al tocar la fila de un coleccionista se navega a su detalle con el identificador de ese coleccionista. En esta historia, el destino es la pantalla provisional hasta integrar HU06. | Positivo | Automatizada |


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

_Por completar: qué verifican los escenarios._

**Total:** _N_ escenarios | **Automatizados:** _N_ | **Manuales:** _N_

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-_NN_** | _dd/11/2026_ | **_Título_:** _Resultado esperado._ | _Tipo_ | _Ejecución_ |

---

## Consideraciones generales

- Todos los escenarios corresponden a requerimientos funcionales del Sprint 2.
- La numeración continúa la del [inventario del Sprint 1](Inventario-de-Pruebas), que terminó en PE-26.
- Las fechas registradas corresponden a la planificación y deben actualizarse cuando se realicen las ejecuciones.
- Los escenarios automatizados se relacionan con sus scripts y resultados en la sección correspondiente de la Wiki.
- Las evidencias y reportes de ejecución se encuentran documentados por separado para facilitar su consulta.

Este inventario constituye una referencia para verificar la cobertura de las funcionalidades evaluadas y dar seguimiento a los escenarios definidos durante el proceso de pruebas.
