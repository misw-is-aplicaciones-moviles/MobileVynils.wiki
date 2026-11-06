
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

_Por completar: qué verifican los escenarios._

**Total:** _N_ escenarios | **Automatizados:** _N_ | **Manuales:** _N_

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-27** | _dd/11/2026_ | **_Título_:** _Resultado esperado._ | _Tipo_ | _Ejecución_ |

---

## HU04: Consultar el detalle de un artista

**Funcionalidad:** FC-06: Consultar el detalle de un artista.

_Por completar: qué verifican los escenarios._

**Total:** _N_ escenarios | **Automatizados:** _N_ | **Manuales:** _N_

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-_NN_** | _dd/11/2026_ | **_Título_:** _Resultado esperado._ | _Tipo_ | _Ejecución_ |

---

## HU05: Consultar el listado de coleccionistas

**Funcionalidad:** FC-07: Consultar el listado de coleccionistas.

_Por completar: qué verifican los escenarios._

**Total:** _N_ escenarios | **Automatizados:** _N_ | **Manuales:** _N_

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-_NN_** | _dd/11/2026_ | **_Título_:** _Resultado esperado._ | _Tipo_ | _Ejecución_ |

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

_Por completar: qué verifican los escenarios._

**Total:** _N_ escenarios | **Automatizados:** _N_ | **Manuales:** _N_

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-_NN_** | _dd/11/2026_ | **_Título_:** _Resultado esperado._ | _Tipo_ | _Ejecución_ |

---

## HU14: Agregar un premio a un artista

**Funcionalidad:** FC-10: Agregar un premio a un artista.

_Por completar: qué verifican los escenarios._

**Total:** _N_ escenarios | **Automatizados:** _N_ | **Manuales:** _N_

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-_NN_** | _dd/11/2026_ | **_Título_:** _Resultado esperado._ | _Tipo_ | _Ejecución_ |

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
