
# Inventario de pruebas: Sprint 3

## Descripción general

El inventario de pruebas tiene como propósito identificar, organizar y documentar los escenarios de prueba definidos para la aplicación **MobileVynils**, de acuerdo con las funcionalidades desarrolladas durante el Sprint 3.

Los escenarios se encuentran organizados por historia de usuario, lo que facilita su consulta, seguimiento y trazabilidad respecto a los requerimientos funcionales de la aplicación.

En total, se contemplan **N escenarios de prueba**, distribuidos en **N pruebas automatizadas y N pruebas manuales**.

## Clasificación de escenarios

Los escenarios se clasifican según las condiciones evaluadas:

- **Positivo:** verifica el comportamiento esperado utilizando datos válidos.
- **Negativo:** evalúa cómo responde la aplicación ante datos inválidos o situaciones de error.
- **Mixto:** combina condiciones de error y recuperación dentro de un mismo escenario.

---

## HU09

**Funcionalidad:** Pendiente de incorporar el nombre oficial.

Se definen los escenarios necesarios para verificar los criterios de aceptación de la HU09.

**Total:** Pendiente | **Automatizados:** Pendiente | **Manuales:** Pendiente

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-78** | Por definir | Pendiente de definir según los criterios de aceptación. | Por definir | Por definir |

---

## HU10

**Funcionalidad:** Pendiente de incorporar el nombre oficial.

Se definen los escenarios necesarios para verificar los criterios de aceptación de la HU10.

**Total:** Pendiente | **Automatizados:** Pendiente | **Manuales:** Pendiente

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| Por asignar | Por definir | Pendiente de definir según los criterios de aceptación. | Por definir | Por definir |

---

## HU12

**Funcionalidad:** Pendiente de incorporar el nombre oficial.

Se definen los escenarios necesarios para verificar los criterios de aceptación de la HU12.

**Total:** Pendiente | **Automatizados:** Pendiente | **Manuales:** Pendiente

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| Por asignar | Por definir | Pendiente de definir según los criterios de aceptación. | Por definir | Por definir |

---

## HU15

**Funcionalidad:** Agregar un álbum a un artista.

Se definen nueve escenarios para verificar la asociación de álbumes a músicos y bandas, las restricciones de selección y rol, la búsqueda, la conservación del estado, el manejo de errores y la actualización de los datos.

**Total:** 9 escenarios | **Automatizados:** 9 | **Manuales:** 0

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| Por asignar | 18/11/2026 | **Agregar un álbum a un músico:** Como Coleccionista, se selecciona un álbum libre y se confirma. El detalle muestra el álbum resaltado y el contador actualizado. El backend confirma una única relación. Al regresar, Artistas actualiza el contador y los catálogos de HU01 y HU11 muestran el músico asociado. | Positivo | Automatizada |
| Por asignar | 18/11/2026 | **Agregar un álbum a una banda:** Se asocia un álbum libre a una banda que ya tiene un álbum y un integrante. El detalle muestra los dos álbumes y conserva el integrante; el backend confirma las relaciones. | Positivo | Automatizada |
| Por asignar | 18/11/2026 | **Bloquear álbumes propios y ajenos:** Un álbum del artista aparece como «Ya agregado» y no permite confirmar. Otro asociado a un artista diferente tampoco puede seleccionarse para guardar. Las relaciones originales permanecen intactas. | Negativo | Automatizada |
| Por asignar | 18/11/2026 | **Buscar, recrear y cancelar:** Una búsqueda sin coincidencias muestra el estado vacío. Al seleccionar un álbum libre y recrear la actividad, se conservan la búsqueda y la selección. Cerrar devuelve al detalle sin registrar la asociación. | Positivo | Automatizada |
| Por asignar | 18/11/2026 | **Restringir la acción al Coleccionista:** Al consultar el detalle como Visitante, no aparece Agregar álbum y el artista conserva sus álbumes sin cambios. | Negativo | Automatizada |
| Por asignar | 18/11/2026 | **Revalidar un álbum ocupado durante la selección:** Otro artista ocupa el álbum después de seleccionarlo. Al confirmar, la app informa que ya no está disponible, deshabilita la confirmación y conserva la asociación ajena. | Negativo | Automatizada |
| Por asignar | 18/11/2026 | **Artista eliminado antes de confirmar:** Se elimina el músico con el selector abierto. Confirmar informa que la asociación no se guardó, mantiene el selector disponible y no anuncia éxito. El álbum continúa sin artista. | Negativo | Automatizada |
| Por asignar | 18/11/2026 | **Error de carga y reintento:** Se elimina el artista antes de abrir el selector. Se muestra el error con Reintentar y la confirmación deshabilitada. Reintentar mantiene el error mientras el artista siga inexistente; cerrar devuelve al detalle sin asociar el álbum. | Negativo | Automatizada |
| Por asignar | 18/11/2026 | **Combinar HU12 y HU15:** Se agrega un integrante y después un álbum a la misma banda. El detalle y el backend conservan ambos cambios. Al regresar a Artistas se actualizan los conteos y la pertenencia del músico; al reabrir la banda, los datos permanecen. | Positivo | Automatizada |

---

## Consideraciones generales

- Todos los escenarios corresponden a los requerimientos funcionales contemplados para el Sprint 3.
- La numeración continúa la del [inventario del Sprint 2](Inventario-de-Pruebas-Sprint-2), que terminó en PE-77.
- Cada escenario debe contar con un identificador único para garantizar su trazabilidad.
- Los identificadores pendientes se asignarán consecutivamente al completar los escenarios de cada historia.
- Las fechas registradas corresponden a la planificación y deben actualizarse cuando se realicen las ejecuciones.
- Los escenarios automatizados se relacionan con sus scripts y resultados en la sección correspondiente de la Wiki.
- Las evidencias y reportes de ejecución se documentan por separado para facilitar su consulta.

Este inventario constituye una referencia para verificar la cobertura de las funcionalidades evaluadas y dar seguimiento a los escenarios definidos durante el proceso de pruebas.
