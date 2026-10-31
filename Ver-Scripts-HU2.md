# Scripts de pruebas automatizadas: HU02

Esta página contiene los scripts de pruebas automatizadas implementados para la historia de usuario **HU02: Consultar el detalle de un álbum** de la aplicación Android MobileVynils.

Los archivos se encuentran en el repositorio del proyecto e incluyen pruebas E2E de la interfaz, pruebas unitarias de la lógica y pruebas del contrato de consulta al backend.

## Scripts implementados

| Tipo de prueba | Script | Casos asociados |
|---|---|---|
| E2E con Espresso | [AlbumDetailScreenTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/e8d3a9310662060d890b9ecb4b3a5d518bff0ea0/app/src/androidTest/java/co/edu/uniandes/vinilos/ui/AlbumDetailScreenTest.kt) | **PE-08 / CP-HU02-01:** consultar el detalle y regresar como coleccionista. **PE-09 / CP-HU02-02:** regresar mediante Atrás del sistema como visitante. **PE-10 / CP-HU02-03:** conservar el detalle tras rotar y regresar mediante la pestaña Álbumes. **PE-11 / CP-HU02-04:** mostrar mensajes de canciones y comentarios vacíos. |
| Unitaria del ViewModel | [AlbumDetailViewModelTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/e8d3a9310662060d890b9ecb4b3a5d518bff0ea0/app/src/test/java/co/edu/uniandes/vinilos/viewmodels/AlbumDetailViewModelTest.kt) | Carga del álbum y rol actual; HTTP 404 sin contenido; errores de conexión, servidor y serialización; reintento; prevención de solicitudes duplicadas; secciones vacías; rechazo de IDs inválidos; cambios de rol y navegación al selector. Complementa la lógica asociada a **PE-08, PE-11 y PE-12**. |
| Unitaria del Repository | [AlbumRepositoryImplTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/e8d3a9310662060d890b9ecb4b3a5d518bff0ea0/app/src/test/java/co/edu/uniandes/vinilos/repositories/AlbumRepositoryImplTest.kt) | Consulta del detalle completo sin modificar la caché del catálogo; propagación de actualización forzada; clasificación de errores; rechazo de respuestas con un ID diferente y de IDs inválidos; propagación de cancelación. Complementa la obtención de datos y el manejo de errores de HU02. |
| API con JUnit, Retrofit y MockWebServer | [AlbumServiceAdapterTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/e8d3a9310662060d890b9ecb4b3a5d518bff0ea0/app/src/test/java/co/edu/uniandes/vinilos/network/AlbumServiceAdapterTest.kt) | Contrato de `GET /albums/{id}`; datos del álbum, canciones, intérpretes y comentarios; revalidación HTTP; respuestas 404 y 500; conexión interrumpida; JSON inválido; campos obligatorios ausentes; cuerpo nulo; HTTP 204 y secciones vacías. Complementa **PE-08, PE-11 y PE-12** en la capa de red. |

Los enlaces permiten acceder directamente al código fuente de la versión revisada. Los archivos del Repository y del Service Adapter contienen también pruebas de otras historias; aquí se relaciona únicamente su cobertura de HU02.

**PE-12 permanece manual para verificar visualmente la pantalla de álbum inexistente.** Las pruebas unitarias y de API automatizan el tratamiento del HTTP 404, pero no sustituyen esa comprobación de interfaz.
