
# Inventario de pruebas: Sprint 1

## Descripción general

El inventario de pruebas tiene como propósito identificar, organizar y documentar los escenarios de prueba definidos para la aplicación **MobileVynils**, de acuerdo con las funcionalidades desarrolladas durante el Sprint 1.

Los escenarios se encuentran organizados por historia de usuario, lo que facilita su consulta, seguimiento y trazabilidad respecto a los requerimientos funcionales de la aplicación.

En total, se contemplan **26 escenarios de prueba**, distribuidos en **22 pruebas automatizadas y 4 pruebas manuales**.

## Clasificación de escenarios

Los escenarios se clasifican según las condiciones evaluadas:

- **Positivo:** verifica el comportamiento esperado utilizando datos válidos.
- **Negativo:** evalúa cómo responde la aplicación ante datos inválidos o situaciones de error.
- **Mixto:** combina condiciones de error y recuperación dentro de un mismo escenario.

---

## HU01: Consultar catálogo de álbumes

**Funcionalidad:** FC-01: Consultar el catálogo de álbumes.

Se definen siete escenarios para verificar la visualización del catálogo, las diferencias entre roles, la actualización de información y el comportamiento ante problemas de conexión.

**Total:** 7 escenarios | **Automatizados:** 5 | **Manuales:** 2

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-01** | 26/10/2026 | **Consultar catálogo como visitante:** Se muestran los cuatro álbumes iniciales en orden alfabético, sin el botón de creación. | Positivo | Automatizada |
| **PE-02** | 26/10/2026 | **Consultar catálogo como coleccionista:** Se muestran los álbumes y el botón "+" para acceder al formulario de creación. | Positivo | Automatizada |
| **PE-03** | 26/10/2026 | **Álbum sin intérpretes:** El catálogo muestra el texto "sin artista" cuando un álbum no tiene intérpretes asociados. | Positivo | Automatizada |
| **PE-04** | 26/10/2026 | **Actualizar catálogo:** Al deslizar hacia abajo se obtiene la información actualizada del backend y aparece el álbum agregado. | Positivo | Automatizada |
| **PE-05** | 26/10/2026 | **Conservar catálogo al recrear pantalla:** Se mantiene la posición del álbum seleccionado y el rol del usuario después de recrear la actividad. | Positivo | Automatizada |
| **PE-06** | 26/10/2026 | **Recuperación de conexión sin caché:** Se muestra un mensaje de error sin cerrar la app y, al recuperar la conexión, se cargan los álbumes. | Mixto | Manual |
| **PE-07** | 26/10/2026 | **Recuperación con caché y álbum eliminado:** Se muestran los datos almacenados sin conexión y el catálogo se actualiza al recuperar la red. | Negativo | Manual |

---

## HU02: Consultar el detalle de un álbum

**Funcionalidad:** FC-02: Consultar el detalle de un álbum.

Se definen cinco escenarios para validar los datos principales del álbum, la navegación, la conservación de la pantalla ante cambios de orientación y el manejo de secciones vacías y álbumes inexistentes.

**Total:** 5 escenarios | **Automatizados:** 4 | **Manuales:** 1

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-08** | 27/10/2026 | **Consultar detalle como coleccionista:** Se muestran el título, artista, sello, año y contador de canciones correspondiente a los datos del backend. Se verifica la canción “Decisiones” y el autor de un comentario. Al regresar mediante la cabecera, aparece el catálogo con la acción de crear álbum disponible para el coleccionista. | Positivo | Automatizada |
| **PE-09** | 27/10/2026 | **Regresar al catálogo como visitante:** Después de abrir el detalle, Atrás del sistema devuelve al catálogo con la pestaña Álbumes seleccionada y sin mostrar acciones de creación. | Positivo | Automatizada |
| **PE-10** | 27/10/2026 | **Rotación y navegación:** Después de cambiar la orientación, se conserva el detalle del mismo álbum. Al seleccionar la pestaña Álbumes, se muestra nuevamente el catálogo y se puede localizar el álbum mediante desplazamiento. | Positivo | Automatizada |
| **PE-11** | 27/10/2026 | **Álbum sin canciones ni comentarios:** Con “Poeta del pueblo” sin canciones ni comentarios, se muestran los mensajes informativos de ambas secciones y se conserva la pantalla de detalle del álbum. | Positivo | Automatizada |
| **PE-12** | 27/10/2026 | **Consultar álbum inexistente:** Ante una respuesta HTTP 404, la aplicación muestra “No encontramos este álbum”, oculta la opción de reintentar y permite regresar al catálogo mediante Atrás, sin cerrarse inesperadamente. | Negativo | Manual|

---

## HU07: Crear un álbum

**Funcionalidad:** FC-03: Crear un álbum.

Se definen siete escenarios para validar la creación de álbumes, las restricciones de acceso, las validaciones del formulario y el manejo de errores durante el proceso de registro.

**Total:** 7 escenarios | **Automatizados:** 6 | **Manuales:** 1

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-13** | 28/10/2026 | **Crear álbum con datos válidos:** El álbum se registra correctamente y aparece en el catálogo con un mensaje de confirmación. | Positivo | Automatizada |
| **PE-14** | 28/10/2026 | **Enviar formulario vacío:** Se muestran mensajes de validación en los seis campos obligatorios y no se crea el álbum. | Negativo | Automatizada |
| **PE-15** | 28/10/2026 | **Nombre vacío y fecha sin seleccionar:** Se identifican los campos inválidos y se conserva la información ingresada en los demás campos. | Negativo | Automatizada |
| **PE-16** | 28/10/2026 | **Corregir errores del formulario:** Los mensajes de error desaparecen al corregir los campos correspondientes. | Positivo | Automatizada |
| **PE-17** | 28/10/2026 | **Restricción para visitantes:** El usuario visitante no tiene disponible la opción de crear álbumes. | Negativo | Automatizada |
| **PE-18** | 28/10/2026 | **Cancelar creación:** Se regresa al catálogo sin almacenar el álbum ni mostrar una confirmación de creación. | Positivo | Automatizada |
| **PE-19** | 30/10/2026 | **Pérdida de conexión y reintento:** Se conserva la información del formulario tras el error y, al recuperar la conexión, se crea un único álbum. | Mixto | Manual |

---

## HU08: Asociar tracks con un álbum

**Funcionalidad:** FC-04: Asociar tracks con un álbum.

Se definen siete escenarios para verificar el registro de canciones, las validaciones de nombre y duración, la asociación con el álbum correspondiente y la recuperación ante fallos de conexión.

**Total:** 7 escenarios | **Automatizados:** 7 | **Manuales:** 0

| ID | Fecha | Escenario y resultado esperado | Tipo | Ejecución |
|---|---|---|---|---|
| **PE-20** | 29/10/2026 | **Asociar una canción a un álbum:** La canción se registra correctamente y se actualiza la cantidad de canciones del álbum. | Positivo | Automatizada |
| **PE-21** | 29/10/2026 | **Validar límites de duración:** Se aceptan duraciones válidas y se rechazan formatos o valores fuera del rango permitido. | Negativo | Automatizada |
| **PE-22** | 30/10/2026 | **Pérdida de conexión y reintento:** Se conservan los datos ingresados y se registra una sola canción al recuperar la conexión. | Mixto | Automatizada |
| **PE-23** | 30/10/2026 | **Nombre de canción vacío:** Se muestra el mensaje de campo obligatorio y se impide guardar la canción. | Negativo | Automatizada |
| **PE-24** | 30/10/2026 | **Cancelar registro de canción:** Se cierra el formulario sin registrar una canción ni modificar el contador. | Negativo | Automatizada |
| **PE-25** | 30/10/2026 | **Asociación correcta entre canción y álbum:** La canción permanece vinculada únicamente al álbum seleccionado. | Positivo | Automatizada |
| **PE-26** | 30/10/2026 | **Validar teclado de duración:** Se comprueba la entrada, eliminación y limpieza de dígitos, así como la validación del formato. | Positivo | Automatizada |

---

## Consideraciones generales

- Todos los escenarios corresponden a requerimientos funcionales del Sprint 1.
- Las fechas registradas corresponden a la planificación y deben actualizarse cuando se realicen las ejecuciones.
- Los escenarios automatizados se relacionan con sus scripts y resultados en la sección correspondiente de la Wiki.
- Las evidencias y reportes de ejecución se encuentran documentados por separado para facilitar su consulta.

Este inventario constituye una referencia para verificar la cobertura de las funcionalidades evaluadas y dar seguimiento a los escenarios definidos durante el proceso de pruebas.
