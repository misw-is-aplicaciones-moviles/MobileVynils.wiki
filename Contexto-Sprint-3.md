# Contexto de la Aplicación Bajo Pruebas: Sprint 3

## 1. Información general

| Campo | Descripción |
|---|---|
| **Nombre de la aplicación** | MobileVynils |
| **Versión** |3.0.0 |
| **Plataforma** | Android, desde Android 5.0 Lollipop (API 21) |
| **Lenguaje de desarrollo** | Kotlin |
| **Iteración** | Sprint 3 |
| **Periodo** | 16 al 28 de noviembre de 2026 |
| **Funcionalidades principales** | Comentar álbumes, asociar álbumes a artistas, agregar músicos a bandas y agregar artistas favoritos a coleccionistas. |

El alcance y el cierre se contrastaron con el [Milestone 3](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/milestone/3). La [planeación del Sprint 3](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/wiki/Sprint-3) indica una duración de dos semanas y mantiene la fecha de inicio por definir. Cada ejecución de pruebas debe identificar el commit o tag del APK utilizado.

## 2. Descripción de la aplicación

**MobileVynils** es una aplicación móvil para dispositivos Android, desarrollada en Kotlin, que permite consultar y gestionar información musical. Los usuarios pueden explorar álbumes, músicos, bandas y coleccionistas, consultar sus detalles y realizar operaciones de escritura según el rol seleccionado.

Durante el **Sprint 3**, el desarrollo y las pruebas se concentran en ampliar el MVP completado en el Sprint 2. Se incorporan los comentarios de álbumes, la asociación de álbumes a artistas, la incorporación de músicos a bandas y la selección de artistas favoritos de los coleccionistas.

La aplicación conserva la arquitectura MVVM, Repository y Service Adapter, consume la API REST de BackVynils y utiliza almacenamiento local con Room como apoyo a las consultas. La validación de las nuevas funcionalidades considera su interacción con las pantallas y operaciones desarrolladas en los sprints anteriores.

## 3. Alcance funcional del Sprint 3

La estrategia de pruebas contempla cuatro funcionalidades principales, correspondientes a **HU09, HU15, HU12 y HU10**, según el [alcance del milestone](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/wiki/MILESTONE_3).

Para este contexto se continúa la numeración del Sprint 2, que finalizó en FC-11. Los códigos **FC-12 a FC-15** identifican las funcionalidades de prueba en el orden del milestone; no sustituyen los identificadores oficiales de las historias de usuario.

| Código | Historia de usuario | Funcionalidad |
|---|---|---|
| FC-12 | HU09 | Comentar un álbum |
| FC-13 | HU15 | Agregar un álbum a un artista |
| FC-14 | HU12 | Agregar músicos a una banda |
| FC-15 | HU10 | Agregar artistas favoritos a un coleccionista |

Estas funcionalidades constituyen el alcance principal de validación de la tercera iteración. Los escenarios y sus resultados se registran en el inventario y en los reportes de pruebas correspondientes.

---

## 4. Funcionalidades principales

### 4.1. FC-12 Comentar un álbum (HU09)

Esta funcionalidad permite a los usuarios con rol de Coleccionista publicar una opinión desde el detalle de un álbum, mediante la opción **Comentar**. La hoja **Comentar álbum** permite seleccionar al coleccionista que firma el comentario, elegir una valoración de **1 a 5 estrellas** y escribir el texto de la opinión.

Antes de publicar, la aplicación verifica que se haya seleccionado un coleccionista y una valoración, y que el comentario no esté vacío ni contenga únicamente espacios. Los errores se muestran en el campo correspondiente. La valoración 0 no representa una selección válida en el formulario implementado.

Al publicar correctamente, el comentario aparece al final de la lista del álbum, con el nombre de su autor y su valoración, y se muestra **Comentario publicado**. También se verifica que el nombre del autor continúe disponible al volver a consultar el detalle.

Cancelar o cerrar la hoja no publica información. La recreación de la actividad debe conservar el coleccionista, la valoración y el texto ingresados. Si falla la conexión al publicar, se informa el error y se conservan las entradas para un reintento explícito. El Visitante puede consultar los comentarios, pero no dispone de la acción de publicación.

### 4.2. FC-13 Agregar un álbum a un artista (HU15)

Esta funcionalidad permite a los usuarios con rol de Coleccionista asociar un álbum a un músico o a una banda desde su detalle, mediante **Agregar álbum**. El selector **Elegir álbum** muestra el artista de destino, permite buscar por nombre del álbum o del artista y mantiene la confirmación deshabilitada hasta seleccionar una opción disponible.

Los álbumes que ya pertenecen al artista se identifican con **Ya agregado** y no pueden confirmarse de nuevo. Los asociados a otro artista tampoco están disponibles para esta operación. Antes de enviar, la aplicación vuelve a comprobar la disponibilidad para detectar cambios ocurridos desde la carga del selector.

En una asociación exitosa, se regresa al detalle del artista con el álbum incorporado y resaltado, el contador actualizado y el aviso **Álbum agregado al artista**. La lista de Artistas y los consumidores del catálogo de álbumes deben reflejar la nueva asociación, sin conservar el resumen anterior de «sin artista».

La validación contempla la conservación de los álbumes anteriores y los integrantes de la banda, la búsqueda y selección tras recrear la actividad, la cancelación sin escritura y el manejo de artistas inexistentes o fallos de carga. Cuando el resultado de una escritura no puede confirmarse, la app permite comprobar la asociación mediante lecturas, sin repetir automáticamente el envío ni anunciar un éxito no verificado.

### 4.3. FC-14 Agregar músicos a una banda (HU12)

Esta funcionalidad permite a los usuarios con rol de Coleccionista incorporar un músico a una banda desde su detalle, mediante **Agregar integrante**. El selector **Elegir músico** presenta los músicos disponibles, permite buscarlos y muestra la banda a la que pertenece cada uno cuando esa información está disponible.

Los integrantes actuales se identifican con **Ya integrante** y no pueden agregarse de nuevo. Si el usuario intenta incorporar un músico que ya pertenece a otra banda, la aplicación bloquea el envío y muestra un aviso, de acuerdo con la regla de que un músico solo puede pertenecer a una banda.

Al completar la operación, se regresa al detalle con el nuevo integrante y el aviso **Integrante agregado a la banda**. Se actualizan el contador de integrantes y los resúmenes del listado de Artistas. Los integrantes y álbumes anteriores deben conservarse.

También se verifica la incorporación del primer integrante de una banda vacía, la conservación de la búsqueda y selección tras recrear la actividad, el cierre sin escritura y el manejo de músicos eliminados o errores de conexión. Ante un resultado incierto, se ofrece revisar la banda antes de iniciar una nueva incorporación. El Visitante no dispone de la acción y el detalle de un músico no presenta la opción de agregar integrantes.

### 4.4. FC-15 Agregar artistas favoritos a un coleccionista (HU10)

Esta funcionalidad permite a los usuarios con rol de Coleccionista agregar músicos o bandas a los favoritos de un coleccionista, desde la opción **Agregar favorito** de su detalle. El selector **Elegir artista** muestra el coleccionista de destino y permite buscar en el catálogo de artistas.

Los artistas que ya son favoritos se identifican con **Ya es favorito** y no pueden confirmarse nuevamente. Al seleccionar un artista disponible y confirmar, se utiliza la operación correspondiente a su tipo: músico o banda.

Después de una asociación exitosa, el detalle incorpora la ficha del artista con su tipo, actualiza **Artistas favoritos · N** y muestra **Artista favorito agregado**. La validación debe comprobar que los favoritos anteriores y los álbumes del coleccionista se conservan, y que el nuevo favorito continúa presente al volver a consultar el detalle.

El alcance incluye la búsqueda, la selección de ambos tipos de artista, el bloqueo de duplicados, la cancelación sin escritura y el tratamiento de errores sin anunciar una asociación no confirmada. El Visitante conserva la consulta de los favoritos, pero no dispone de la acción para agregarlos. Esta funcionalidad corresponde a [HU10](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/wiki/HU10).

---

## 5. Roles de usuario

Al ingresar a MobileVynils, el usuario puede seleccionar uno de los siguientes roles:

| Rol | Descripción | Permisos |
|---|---|---|
| **Visitante** | Usuario que explora la información musical. | Consultar álbumes y sus comentarios, artistas con sus álbumes, integrantes y premios, y coleccionistas con sus favoritos y colecciones. No dispone de las acciones de escritura de HU09, HU15, HU12 o HU10. |
| **Coleccionista** | Usuario que puede consultar y gestionar contenido musical. | Todas las consultas del Visitante y las operaciones de los sprints anteriores: crear álbumes, asociar canciones, crear premios, asignarlos a artistas y agregar álbumes a una colección. En el Sprint 3 se añaden comentar álbumes, asociar álbumes a artistas, incorporar músicos a bandas y agregar favoritos a un coleccionista. |

El rol seleccionado determina las acciones disponibles en la interfaz y puede cambiarse mediante el chip de rol. Esta selección no constituye un inicio de sesión ni identifica automáticamente a un coleccionista del backend; en HU09, el autor se elige entre los coleccionistas disponibles.

---

## 6. Delimitación del alcance

Durante el Sprint 3, las pruebas funcionales se enfocan en **FC-12 a FC-15** y en sus restricciones por rol, validaciones, estados vacíos, errores y confirmaciones.

Las funcionalidades de los sprints anteriores, **FC-01 a FC-11**, se incluyen en las pruebas de regresión para comprobar que las nuevas operaciones no alteren la consulta, creación o navegación ya disponible. En particular, se contemplan estas combinaciones:

- **HU08 + HU09:** agregar canciones y publicar comentarios sobre el mismo álbum, en ambos órdenes, conservando ambos resultados.
- **HU12 + HU15:** agregar integrantes y asociar álbumes a la misma banda, en ambos órdenes, conservando sus integrantes y álbumes.
- **HU15 con HU01, HU03 y HU11:** verificar que el catálogo de álbumes, el listado de artistas y el selector de álbumes de coleccionistas reflejen la asociación actualizada.
- **HU10 con HU05 y HU06:** verificar que la nueva asociación pueda consultarse en el detalle y que los resúmenes del coleccionista mantengan información consistente.

Como alcance transversal de calidad, se contempla la compatibilidad desde **API 21**, la restauración de formularios y selecciones, el comportamiento ante fallos de red y la prevención de envíos repetidos por toques múltiples o recreación de la actividad. Las operaciones de escritura requieren acceso al backend; disponer de información guardada localmente no implica poder publicar asociaciones o comentarios sin conexión.

La estrategia del Sprint 3 también comprende la evaluación de **accesibilidad**, mediante TalkBack, Accessibility Scanner, fuente ampliada y revisión de etiquetas, foco, contraste y áreas de interacción; **pruebas aleatorias y de exploración sistemática**, mediante Monkey y Firebase Robo; y revisión de **desempeño**, consumo de memoria, CPU e indicios de ANR. Sus procedimientos, resultados y hallazgos deben documentarse en las páginas correspondientes, sin presentar una actividad planificada como ya ejecutada.

No forman parte de estas cuatro historias la edición o eliminación de comentarios, la eliminación de favoritos o asociaciones, ni la incorporación de autenticación o administración de usuarios. Los defectos de infraestructura o del backend que afecten una ejecución se registran por separado para distinguirlos de los defectos de la aplicación Android.

---

## 7. Documentación relacionada

El contexto se complementa con las siguientes páginas de la Wiki. Los enlaces de estrategia del Sprint 3 se utilizarán al consolidar y publicar sus contenidos:

- [Sprint 3 · Gestión musical adicional](Sprint-3): planeación y alcance de la iteración.
- [Milestone 3](MILESTONE_3): historias incluidas, cierre y condiciones de aceptación del milestone.
- [Backlog de producto](Backlog-de-Producto): distribución de historias, prioridades y responsables.
- [Arquitectura](Arquitectura-Sprint-3): diagramas y diseño de las funcionalidades de la iteración.
- [Objetivos y enfoque de pruebas](Objetivos-y-Enfoque-de-Pruebas-Sprint-3): objetivos, técnicas, niveles y tipos de pruebas.
- [Planificación y recursos](Planificacion-y-Recursos-Sprint-3): cronograma, ambientes, dispositivos y distribución del esfuerzo.
- [Inventario de pruebas](Inventario-de-Pruebas-Sprint-3): escenarios trazables a HU09, HU15, HU12 y HU10.
- [Reportes y scripts de pruebas](Reportes-y-Scripts-de-Pruebas-Sprint-3): scripts, resultados y evidencias de ejecución.
