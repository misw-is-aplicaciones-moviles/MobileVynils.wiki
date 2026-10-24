# Inventario de pruebas

El inventario de pruebas tiene como propósito identificar, organizar y documentar los escenarios de prueba definidos para la aplicación **MobileVynils**, con base en las historias de usuario y funcionalidades contempladas durante el Sprint 1.

Este inventario permite establecer la trazabilidad entre los requerimientos y los escenarios de prueba, incluyendo su clasificación, resultados esperados, nivel de prueba y técnica de ejecución propuesta.

Asimismo, constituye una base para la planificación y posterior automatización de las pruebas, facilitando el seguimiento de su ejecución, el registro de evidencias y la identificación de posibles defectos.

A continuación, se presenta el inventario de escenarios de prueba planificados para el sprint 1.

## Tipos de escenario

> [!IMPORTANT]
> Cada escenario se clasifica según las condiciones con las que se ejecuta:
>
> - **Positivo:** usa datos válidos y cumple las condiciones definidas; la funcionalidad debe producir el resultado esperado. Ejemplo: crear un álbum con los seis campos completos.
> - **Negativo:** usa datos inválidos o incompletos, restricciones de acceso o situaciones de error; la app debe rechazar la acción o informar el problema sin cerrarse. Ejemplo: guardar una canción con duración 05:60.
> - **Mixto:** combina en un mismo recorrido una parte negativa y una positiva; la app debe manejar el error y luego completar la acción. Ejemplo: crear un álbum sin conexión, ver el aviso y reintentar con red.

## Escenarios de pruebas

Tres escenarios por historia de usuario del Sprint 1 (FC-01 a FC-04), ejecutados por un integrante distinto de quien implementa la historia. Las fechas son las planeadas dentro de los plazos de los [objetivos de pruebas](Objetivos-y-Enfoque-de-Pruebas) y se reemplazan por la fecha real al ejecutar. Los textos entre comillas son los que la app debe mostrar; los datos de los álbumes corresponden a la semilla de BackVynils.

| Identificador de la prueba | Fecha (dd/mm/aaaa) | Autor/Tester | Funcionalidad | Requerimiento (Func., No func.) | Tipo de escenario (Positivo, Negativo, Mixto) | Nombre del escenario |
|---|---|---|---|---|---|---|
| PE-01 | 26/10/2026 | MANFRED ARIEL MARTINEZ BASTOS | FC-01 CONSULTAR EL CATÁLOGO DE ÁLBUMES (HU01) | Funcional | Positivo | **Consultar el catálogo como visitante** – El usuario elige Visitante y compara el catálogo con GET /albums; el sistema muestra 4 tarjetas numeradas 01 a 04 con carátula, nombre, artista y "Género · Año" (por ejemplo "Buscando América · Rubén Blades Bellido de Luna · Salsa · 1984"), no muestra el botón "+" y al tocar una tarjeta abre su detalle. |
| PE-02 | 26/10/2026 | MANFRED ARIEL MARTINEZ BASTOS | FC-01 CONSULTAR EL CATÁLOGO DE ÁLBUMES (HU01) | Funcional | Mixto | **Sin conexión ni caché y luego recuperar la conexión** – Con la app recién instalada y en modo avión, el usuario abre el catálogo y reintenta tras activar la red; el sistema muestra "No se pudo cargar el catálogo", "Revisa tu conexión e inténtalo de nuevo" y "Reintentar" sin cerrarse y, con red, carga las 4 tarjetas. |
| PE-03 | 26/10/2026 | MANFRED ARIEL MARTINEZ BASTOS | FC-01 CONSULTAR EL CATÁLOGO DE ÁLBUMES (HU01) | Funcional | Negativo | **Sin conexión con caché y álbum eliminado en el backend** – El usuario carga el catálogo, refresca en modo avión y luego con red tras DELETE /albums/103; el sistema muestra los 4 álbumes guardados con "Sin conexión. Mostrando los datos guardados" y después solo 3, sin "A Day at the Races". |
| PE-04 | 27/10/2026 | DANIELA MESA | FC-02 CONSULTAR EL DETALLE DE UN ÁLBUM (HU02) | Funcional | Positivo | **Detalle de Buscando América frente a la API** – El visitante abre el detalle desde el catálogo; el sistema muestra "Salsa · 1984", Sello "Elektra", Lanzamiento "1 ago 1984", Canciones "2", "01 Decisiones 5:05", "02 Desapariciones 6:29" y un comentario de 5 estrellas firmado "Coleccionista", sin "Comentar" ni "+". |
| PE-05 | 27/10/2026 | DANIELA MESA | FC-02 CONSULTAR EL DETALLE DE UN ÁLBUM (HU02) | Funcional | Negativo | **Álbum eliminado mientras se consulta** – El usuario abre el detalle de un álbum de prueba que se elimina con DELETE /albums/:id y vuelve a entrar desde la tarjeta guardada; el sistema muestra "No encontramos este álbum" con "Volver al catálogo", no se cierra y el álbum desaparece del catálogo. |
| PE-06 | 27/10/2026 | DANIELA MESA | FC-02 CONSULTAR EL DETALLE DE UN ÁLBUM (HU02) | Funcional | Mixto | **Acciones según el rol en un álbum sin canciones ni comentarios** – El coleccionista abre "Poeta del pueblo", cambia a Visitante con el chip y vuelve a abrirlo; el sistema muestra Canciones "0", "Este álbum aún no tiene canciones" y "Este álbum aún no tiene comentarios" en ambos roles, con "Comentar" y "+" solo para el coleccionista. |
| PE-07 | 28/10/2026 | JHON JAIRO RINCON CASTRO | FC-03 CREAR UN ÁLBUM (HU07) | Funcional | Positivo | **Crear The Game con datos válidos** – El coleccionista llena los seis campos ("The Game", URL de portada, 30/06/1980, descripción, Rock, EMI) y toca "Crear álbum"; el sistema deshabilita el botón mientras envía, vuelve al catálogo con "Álbum creado" y muestra "The Game · SIN ARTISTA · Rock · 1980" en la posición 05, con releaseDate 1980-06-30 en GET /albums. |
| PE-08 | 28/10/2026 | JHON JAIRO RINCON CASTRO | FC-03 CREAR UN ÁLBUM (HU07) | Funcional | Negativo | **Particiones inválidas de los campos obligatorios** – El coleccionista toca "Crear álbum" con el formulario vacío, luego con solo espacios en Nombre y Descripción y luego sin fecha tras cancelar el selector; el sistema marca "Campo obligatorio", "Selecciona un género" y "Selecciona un sello" bajo cada campo inválido y no crea ningún álbum. |
| PE-09 | 30/10/2026 | JHON JAIRO RINCON CASTRO | FC-03 CREAR UN ÁLBUM (HU07) | Funcional | Mixto | **Perder la conexión al crear y reintentar** – El coleccionista toca "Crear álbum" en modo avión con datos válidos y reintenta con red; el sistema muestra "Sin conexión. Revisa tu red e inténtalo de nuevo" conservando los seis campos y, con red, muestra "Álbum creado" y una sola tarjeta nueva. |
| PE-10 | 29/10/2026 | YOIMAR MORENO BERTEL | FC-04 ASOCIAR TRACKS CON UN ÁLBUM (HU08) | Funcional | Positivo | **Asociar Todos vuelven a Buscando América** – El coleccionista toca "+" en el detalle, escribe "Todos vuelven" y 04:15 y toca "Guardar canción"; el sistema muestra "BUSCANDO AMÉRICA · CANCIÓN 03" en la hoja, "Canción agregada al álbum", la ficha Canciones en "3" y la fila "03 Todos vuelven 4:15" al final. |
| PE-11 | 29/10/2026 | YOIMAR MORENO BERTEL | FC-04 ASOCIAR TRACKS CON UN ÁLBUM (HU08) | Funcional | Negativo | **Valores límite de la duración** – El coleccionista marca 00:59, 59:59, 05:60 y 99:99 en el teclado de la hoja con un nombre válido; el sistema guarda los dos primeros y para 05:60 y 99:99 muestra "Ingresa la duración con formato mm:ss" sin enviar la petición. |
| PE-12 | 30/10/2026 | YOIMAR MORENO BERTEL | FC-04 ASOCIAR TRACKS CON UN ÁLBUM (HU08) | Funcional | Mixto | **Perder la conexión al guardar un track y reintentar** – El coleccionista toca "Guardar canción" en modo avión y reintenta con red; el sistema muestra "Sin conexión. Revisa tu red e inténtalo de nuevo" con la hoja abierta y los datos intactos y, con red, agrega una sola canción y la ficha Canciones pasa a "3". |
