
# Inventario de pruebas: Sprint 3

## Descripción general

El inventario de pruebas tiene como propósito identificar, organizar y documentar los escenarios de prueba definidos para la aplicación **MobileVynils**, de acuerdo con las funcionalidades desarrolladas durante el Sprint 3.

Los escenarios se encuentran organizados por historia de usuario, lo que facilita su consulta, seguimiento y trazabilidad respecto a los requerimientos funcionales de la aplicación.

En total, se contemplan **37 escenarios de prueba**, distribuidos en **36 pruebas automatizadas y 1 prueba manual**.

## Clasificación de escenarios

Los escenarios se clasifican según las condiciones evaluadas:

- **Positivo:** verifica el comportamiento esperado utilizando datos válidos.
- **Negativo:** evalúa cómo responde la aplicación ante datos inválidos o situaciones de error.
- **Mixto:** combina condiciones de error y recuperación dentro de un mismo escenario.

---

## HU09: Comentar un álbum

**Funcionalidad:** FC-12: Comentar un álbum.

Se definen nueve escenarios para verificar la publicación de un comentario con coleccionista, valoración y texto, y su aparición al final del detalle con el nombre de su autor. También se verifican los campos obligatorios, la cancelación sin escritura, la restricción del rol visitante, la pérdida de conexión al publicar con un solo reintento, la conservación de la hoja al recrear la pantalla, la convivencia con las canciones de HU08 y la presentación con los datos iniciales en vertical y en horizontal.

El envío es un único `POST /albums/{albumId}/comments` cuyo cuerpo contiene exactamente `description`, `rating` y `collector.id`. La valoración se elige con cinco estrellas, de 1 a 5, y el texto se envía sin espacios al inicio ni al final. Como `GET /albums/:id` no trae el coleccionista de cada comentario, el nombre del autor se obtiene de `GET /collectors`. Los escenarios automatizados crean su álbum y sus coleccionistas para la prueba y no dependen de los datos iniciales.

**Total:** 9 escenarios | **Automatizados:** 8 | **Manuales:** 1

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-78** | 17/11/2026 | **Publicar un comentario y verlo con su autor:** Como Coleccionista, se abre un álbum sin comentarios. En la sección "Comentarios" se toca "Comentar" y se abre la hoja "Comentar álbum" con el nombre del álbum. En "¿Quién comenta?" se elige el coleccionista creado para la prueba, se marcan 4 estrellas y la etiqueta cambia a "Valoración · 4 de 5". Se escribe "Una obra que no envejece." y se toca "Publicar comentario". La hoja se cierra con el aviso "Comentario publicado" y deja de mostrarse "Este álbum no tiene comentarios.". La tarjeta queda al final de la lista con las iniciales y el nombre del coleccionista, 4 de 5 estrellas y el texto, y se describe como un solo elemento: "Nombre, 4 de 5 estrellas. Una obra que no envejece.". El backend registra un único comentario en ese álbum, con esa valoración y ese texto, atribuido a ese coleccionista. | Positivo | Automatizada |
| **PE-79** | 17/11/2026 | **Campos obligatorios sin publicar:** Al abrir la hoja no se muestran errores. Al tocar "Publicar comentario" con la hoja vacía aparecen "Selecciona un coleccionista", "Selecciona una valoración" y "Campo obligatorio", y la hoja sigue abierta. Elegir el coleccionista retira solo su error y elegir 2 estrellas retira el de la valoración. Un comentario con solo espacios mantiene "Campo obligatorio" al publicar; escribir un texto lo retira. Al cancelar, el álbum sigue sin comentarios y el backend no registra ninguno. | Negativo | Automatizada |
| **PE-80** | 17/11/2026 | **Cancelar y cerrar sin escritura:** Se completa la hoja y se toca "Cancelar"; se repite con la X. En ambos casos la hoja se cierra sin el aviso "Comentario publicado" y el detalle sigue mostrando "Este álbum no tiene comentarios.". La hoja vuelve a abrirse sin coleccionista elegido, sin valoración y sin texto, y el backend no registra comentarios. | Positivo | Automatizada |
| **PE-81** | 17/11/2026 | **Pérdida de conexión al publicar y un solo reintento:** Con la hoja completa (coleccionista, 3 estrellas y texto) se corta la conexión al backend y se toca "Publicar comentario". La hoja sigue abierta, conserva el coleccionista, la valoración y el texto, y muestra "No se pudo conectar. Revisa tu conexión e inténtalo de nuevo." Al restablecer la conexión, el mismo toque publica el comentario: la tarjeta aparece en el detalle con su autor y el backend registra exactamente un comentario. | Mixto | Automatizada |
| **PE-82** | 17/11/2026 | **El visitante no comenta:** Como Visitante, el detalle de un álbum sin comentarios muestra el encabezado "Comentarios" y "Este álbum no tiene comentarios.", sin el botón "Comentar". El backend no registra comentarios en ese álbum. | Negativo | Automatizada |
| **PE-83** | 17/11/2026 | **Conservar la hoja al recrear la pantalla:** Con la hoja abierta, un coleccionista elegido, 2 estrellas y un texto, se recrea la actividad. La hoja sigue abierta con el mismo coleccionista marcado, "Valoración · 2 de 5", la segunda estrella seleccionada y el texto, sin errores. Al publicar queda un único comentario con esos datos. | Positivo | Automatizada |
| **PE-84** | 17/11/2026 | **Comentarios y canciones en el mismo álbum:** Se publica un comentario de 5 estrellas. Desde el botón "+" se agrega la canción "Después la canción" con duración 03:05 y después se publica otro comentario de 3 estrellas. El conteo de canciones pasa a "1" y la lista muestra "01", "Después la canción" y "3:05". Los dos comentarios se mantienen, el último queda al final y el backend registra ambos. | Positivo | Automatizada |
| **PE-85** | 17/11/2026 | **Autor de los comentarios al volver a entrar:** El álbum tiene un comentario publicado fuera de la aplicación por otro coleccionista creado para la prueba. Al abrirlo, la tarjeta muestra el nombre y las iniciales de ese coleccionista. Se publica un segundo comentario desde la aplicación, se regresa al catálogo y se vuelve a abrir el álbum. Ambas tarjetas muestran el nombre y las iniciales de su autor, el comentario nuevo sigue al final y ninguna muestra "Coleccionista" en lugar del nombre. | Positivo | Automatizada |
| **PE-86** | 17/11/2026 | **Presentación con los datos iniciales, en vertical y en horizontal:** En el emulador de API 37, como Coleccionista, se abre "Buscando América". La hoja "Comentar álbum" muestra el nombre del álbum, "¿Quién comenta?" con los coleccionistas y sus iniciales, "Valoración (0 a 5)" con cinco estrellas, "Comentario" con "Escribe tu opinión", "Cancelar" y "Publicar comentario". Publicar con la hoja vacía muestra los tres errores. Se publica un comentario de Jaime Monsalve con 4 estrellas: aparece "Comentario publicado" y la tarjeta queda después de la de Manolo Bellon, ambas con nombre e iniciales. Al girar a horizontal con la hoja abierta, se ven el coleccionista elegido y la valoración marcada, sin cierres inesperados. | Mixto | Manual |

---

## HU10: Agregar artistas favoritos a un coleccionista

**Funcionalidad:** Agregar artistas favoritos a un coleccionista.

Se definen cinco escenarios para verificar que el coleccionista agrega un músico y una banda como favoritos, que un favorito ya asociado no se vuelve a elegir, la búsqueda y el cierre sin escritura, la pérdida de conexión con un solo reintento y la conservación de la selección al recrear la pantalla.

El envío es un único `POST /collectors/{collectorId}/musicians/{musicianId}` o `POST /collectors/{collectorId}/bands/{bandId}`, sin cuerpo. El detalle se comprueba con `GET /collectors/:id`. Cada escenario crea su coleccionista, su músico y su banda, con nombres únicos y fechas explícitas, y no usa los coleccionistas 100 ni 101. La ausencia del botón para el visitante quedó en PE-73, de HU11.

**Total:** 5 escenarios | **Automatizados:** 5 | **Manuales:** 0

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-87** | 17/11/2026 | **Agregar un músico y una banda:** Como Coleccionista, se abre el detalle del coleccionista creado para la prueba y "Agregar favorito" está habilitado. El selector dice "Elegir artista" y "para" ese coleccionista. El músico muestra "Músico · 1947". Al elegirlo, el botón dice "Agregar «nombre» a favoritos". Tras guardarlo aparece "Artista favorito agregado" o "Artistas favoritos · 1", y la ficha dice "Músico". Se repite con la banda, que muestra "Banda · desde 1970". El detalle queda en "Artistas favoritos · 2", con la ficha "Banda". `GET /collectors/:id` trae los dos ids, cada uno una vez. | Positivo | Automatizada |
| **PE-88** | 17/11/2026 | **Músico que ya es favorito:** El coleccionista ya tiene ese músico, asociado antes de abrir la aplicación. Al abrir "Agregar favorito" y buscarlo, la fila muestra "Ya es favorito" y el botón sigue en "Selecciona un artista". No hay otro POST y el GET sigue con un solo vínculo. | Negativo | Automatizada |
| **PE-89** | 17/11/2026 | **Búsqueda sin coincidencias y cierre:** Con un coleccionista sin favoritos se busca un texto sin coincidencias y aparece "No se encontraron artistas.". Al buscar el nombre del músico en minúsculas queda solo esa fila. Al cerrar con la X no aparece "Artista favorito agregado" y el GET sigue en cero. | Positivo | Automatizada |
| **PE-90** | 17/11/2026 | **Pérdida de conexión al agregar y un solo reintento:** Con el músico elegido se corta la conexión y se toca agregar. El selector sigue abierto, conserva la elección y muestra "No se pudo conectar. Revisa tu conexión e inténtalo de nuevo." Con la conexión ya restablecida, el GET sigue en cero. El segundo toque crea un solo vínculo. | Mixto | Automatizada |
| **PE-91** | 17/11/2026 | **Error al abrir el selector y conservar la elección:** Con el detalle abierto se corta la conexión antes de "Agregar favorito". Al abrirlo se muestra "No se pudo cargar", "Revisa tu conexión e inténtalo de nuevo." y "Reintentar". Al restablecer la conexión, Reintentar carga la lista. Se busca el músico y se elige. Al recrear la actividad siguen la búsqueda y "Agregar «nombre» a favoritos". Al cerrar no hay POST. | Mixto | Automatizada |

---
## HU12

**Funcionalidad:** Agregar músicos a una banda

Se definen los escenarios necesarios para verificar los criterios de aceptación de la HU12.

**Total:** 14 | **Automatizados:** 14 | **Manuales:** 0

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-92** | 2026-11-17 | Como Coleccionista, agregar un músico sin banda desde el detalle de la banda: aparece "Integrante agregado a la banda", el músico queda al final de la tira y el conteo de integrantes sube. | Positivo | Automatizada |
| **PE-93** | 2026-11-18 | Volver a Artistas después de agregar: la banda muestra su nuevo conteo y el músico dice "Integrante de {banda}". Al abrir de nuevo la banda, el integrante sigue ahí. | Positivo | Automatizada |
| **PE-94** | 2026-11-17 | Abrir el selector de músicos: los integrantes actuales aparecen como "YA INTEGRANTE", no se pueden seleccionar y el botón sigue deshabilitado. | Negativo | Automatizada |
| **PE-95** | 2026-11-17 | Elegir un músico que ya pertenece a otra banda y tocar "Agregar a {banda}": aparece el aviso "ya pertenece a otra banda", la pantalla no se cierra y el backend no cambia. | Negativo | Automatizada |
| **PE-96** | 2026-11-17 | Buscar un músico por nombre: solo aparece ese músico. Con un texto sin coincidencias se muestra "No hay músicos que coincidan con tu búsqueda". | Positivo | Automatizada |
| **PE-97** | 2026-11-17 | Elegir un músico y salir del selector con la X o con Atrás: se vuelve al detalle sin aviso y sin agregar a nadie. | Positivo | Automatizada |
| **PE-98** | 2026-11-17 | Como Visitante, abrir el detalle de una banda: no se ve el botón "Agregar integrante". | Negativo | Automatizada |
| **PE-99** | 2026-11-17 | Como Coleccionista, abrir el detalle de un músico: no hay sección de integrantes ni botón para agregar. | Negativo | Automatizada |
| **PE-100** | 2026-11-17 | Agregar el primer integrante a una banda sin integrantes: el texto "Esta banda aún no tiene integrantes registrados." se reemplaza por la tira con "Integrantes · 1". | Positivo | Automatizada |
| **PE-101** | 2026-11-17 | Rotar la pantalla en el selector con una búsqueda escrita y un músico elegido: se conservan la búsqueda, la selección y el texto del botón. | Positivo | Automatizada |
| **PE-102** | 2026-11-17 | Tocar el chip de rol desde el selector: se abre la pantalla para elegir rol. | Positivo | Automatizada |
| **PE-103** | 2026-11-17 | Abrir el selector sin conexión: se muestra el error con "Reintentar". Al recuperar la red y reintentar, aparece la lista de músicos. | Negativo | Automatizada |
| **PE-104** | 2026-11-17 | Se corta la red justo al tocar "Agregar": aparece el aviso de resultado incierto y el botón "Revisar banda". Al tocarlo, el detalle se recarga sin aviso de éxito ni integrantes duplicados. | Negativo | Automatizada |
| **PE-105** | 2026-11-17 | El músico elegido se elimina mientras el selector está abierto: al tocar "Agregar" aparece el aviso de que ya no existe, se sigue en el selector y el backend no cambia. | Negativo | Automatizada |
 

---

## HU15

**Funcionalidad:** Agregar un álbum a un artista.

Se definen nueve escenarios para verificar la asociación de álbumes a músicos y bandas, las restricciones de selección y rol, la búsqueda, la conservación del estado, el manejo de errores y la actualización de los datos.

**Total:** 9 escenarios | **Automatizados:** 9 | **Manuales:** 0

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-106** | 18/11/2026 | **Agregar un álbum a un músico:** Como Coleccionista, se selecciona un álbum libre y se confirma. El detalle muestra el álbum resaltado y el contador actualizado. El backend confirma una única relación. Al regresar, Artistas actualiza el contador y los catálogos de HU01 y HU11 muestran el músico asociado. | Positivo | Automatizada |
| **PE-107** | 18/11/2026 | **Agregar un álbum a una banda:** Se asocia un álbum libre a una banda que ya tiene un álbum y un integrante. El detalle muestra los dos álbumes y conserva el integrante; el backend confirma las relaciones. | Positivo | Automatizada |
| **PE-108** | 18/11/2026 | **Bloquear álbumes propios y ajenos:** Un álbum del artista aparece como «Ya agregado» y no permite confirmar. Otro asociado a un artista diferente tampoco puede seleccionarse para guardar. Las relaciones originales permanecen intactas. | Negativo | Automatizada |
| **PE-109** | 18/11/2026 | **Buscar, recrear y cancelar:** Una búsqueda sin coincidencias muestra el estado vacío. Al seleccionar un álbum libre y recrear la actividad, se conservan la búsqueda y la selección. Cerrar devuelve al detalle sin registrar la asociación. | Positivo | Automatizada |
| **PE-110** | 18/11/2026 | **Restringir la acción al Coleccionista:** Al consultar el detalle como Visitante, no aparece Agregar álbum y el artista conserva sus álbumes sin cambios. | Negativo | Automatizada |
| **PE-111** | 18/11/2026 | **Revalidar un álbum ocupado durante la selección:** Otro artista ocupa el álbum después de seleccionarlo. Al confirmar, la app informa que ya no está disponible, deshabilita la confirmación y conserva la asociación ajena. | Negativo | Automatizada |
| **PE-112** | 18/11/2026 | **Artista eliminado antes de confirmar:** Se elimina el músico con el selector abierto. Confirmar informa que la asociación no se guardó, mantiene el selector disponible y no anuncia éxito. El álbum continúa sin artista. | Negativo | Automatizada |
| **PE-113** | 18/11/2026 | **Error de carga y reintento:** Se elimina el artista antes de abrir el selector. Se muestra el error con Reintentar y la confirmación deshabilitada. Reintentar mantiene el error mientras el artista siga inexistente; cerrar devuelve al detalle sin asociar el álbum. | Negativo | Automatizada |
| **PE-114** | 18/11/2026 | **Combinar HU12 y HU15:** Se agrega un integrante y después un álbum a la misma banda. El detalle y el backend conservan ambos cambios. Al regresar a Artistas se actualizan los conteos y la pertenencia del músico; al reabrir la banda, los datos permanecen. | Positivo | Automatizada |

---

## Trazabilidad con los scripts automatizados

| Historia | IDs del inventario | Clase E2E | Correspondencia |
|---|---|---|---|
| HU09 | PE-78 a PE-85 | `CommentCreateScreenTest` | [8 métodos E2E / CP-HU09-01 a 08](Ver-Scripts-HU9) |
| HU09 | PE-86 | No aplica | Escenario manual; no se cuenta como prueba automatizada. |
| HU10 | PE-87 a PE-91 | `CollectorFavoritePickerScreenTest` | [5 métodos E2E / CP-HU10-01 a 05](Ver-Scripts-HU10) |
| HU12 | PE-92 a PE-105 | `BandMemberPickerScreenTest` | [14 métodos E2E / CP-HU12-46 a 59](Ver-Scripts-HU12) |
| HU15 | PE-106 a PE-114 | `PerformerAlbumPickerScreenTest` | [9 métodos E2E y sus códigos CP-HU15](Ver-Scripts-HU15) |

Los 36 escenarios automatizados corresponden a 36 métodos E2E. Las pruebas unitarias, de API, de contrato y de Room descritas en las páginas de scripts apoyan estos escenarios y se contabilizan por separado.

---

## Consideraciones generales

- Todos los escenarios corresponden a los requerimientos funcionales contemplados para el Sprint 3.
- La numeración continúa la del [inventario del Sprint 2](Inventario-de-Pruebas-Sprint-2), que terminó en PE-77.
- Cada escenario debe contar con un identificador único para garantizar su trazabilidad.
- Los identificadores del Sprint 3 van de PE-78 a PE-114, sin repeticiones ni saltos. Los códigos CP-HU identifican los casos técnicos dentro de cada historia y se conservan al renumerar los PE de la Wiki.
- Las fechas registradas corresponden a la planificación y deben actualizarse cuando se realicen las ejecuciones.
- Los escenarios automatizados se relacionan con sus scripts y resultados en la sección correspondiente de la Wiki.
- Las evidencias y reportes de ejecución se documentan por separado para facilitar su consulta.

Este inventario constituye una referencia para verificar la cobertura de las funcionalidades evaluadas y dar seguimiento a los escenarios definidos durante el proceso de pruebas.
