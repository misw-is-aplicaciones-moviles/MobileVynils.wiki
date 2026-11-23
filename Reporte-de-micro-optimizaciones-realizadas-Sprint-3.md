#  Reporte de Micro-optimizaciones y manejo de recursos (Sprint 3)

## Contenido

- [Objetivo](#objetivo)
- [Alcance](#alcance)
- [Herramientas](#herramientas)
- [Resumen por técnica](#resumen-por-técnica)
- [1. Micro-optimizaciones](#1-micro-optimizaciones)
  - [1.1 Micro-optimización con Lint](#11-micro-optimización-con-lint)
  - [1.2 Micro-optimización (CPU)](#12-micro-optimización-cpu)
  - [1.3 Micro-optimización (render)](#13-micro-optimización-render)
- [2. Hilos y corrutinas para evitar ANRs](#2-hilos-y-corrutinas-para-evitar-anrs)
  - [2.1 ANR (hilos/corrutinas)](#21-anr-hiloscorrutinas)
- [3. Reducción del consumo de memoria](#3-reducción-del-consumo-de-memoria)
  - [3.1 Memoria (asignaciones)](#31-memoria-asignaciones)
  - [3.2 Memoria (imágenes / Glide)](#32-memoria-imágenes--glide)
  - [3.3 Memoria (retención de vistas)](#33-memoria-retención-de-vistas)
- [4. Integridad de la base local](#4-integridad-de-la-base-local)
- [5. Pruebas de regresión](#5-pruebas-de-regresión)
- [6. Conclusiones](#6-conclusiones)

## Objetivo

En el Sprint 2 se aplicaron técnicas de manejo de recursos a las cinco historias de usuario de las iteraciones 1 y 2. En este sprint el mismo trabajo se extiende a las diez historias restantes (HU02, HU04, HU05, HU07, HU09, HU10, HU12, HU13, HU14 y HU15), con las técnicas solicitadas para la entrega: micro-optimizaciones apoyadas en Android Lint y en la revisión del código, uso de hilos y corrutinas para evitar ANRs y reducción del consumo de memoria. Ningún cambio modifica la funcionalidad ni la interfaz de la aplicación.

El punto de partida sigue siendo el mismo. Vinilos debe funcionar en dispositivos con capacidades muy distintas, desde equipos de gama baja con Android 5.0 (API 21) hasta teléfonos actuales. Lo que cambia en esta iteración es el tipo de pantalla. Las historias ya no son solo listados de consulta. Agregan formularios, selectores con búsqueda y pantallas de detalle que se vuelven a dibujar cada vez que el usuario agrega un comentario, un integrante, un álbum o un premio. En estas pantallas el costo principal no está en la carga inicial, sino en el trabajo que se repite con cada tecla, cada selección y cada regreso a la pantalla. Por eso la revisión se concentró ahí.

Con esa idea, el trabajo tuvo cuatro frentes:

- Evitar trabajo de render que no cambia lo que ve el usuario.
- Leer de la base local solo los datos necesarios.
- No repetir cálculos con cada tecla o selección.
- Sacar del hilo principal los cálculos cuyo costo crece con los datos.

Las historias HU01, HU03, HU06, HU08 y HU11 ya se optimizaron en el Sprint 2. En este sprint no reciben cambios nuevos. Solo se verifican por regresión cuando un componente compartido las puede afectar.

## Alcance

La siguiente tabla muestra los componentes intervenidos en cada historia. Algunas historias no tienen cambios propios, pero aprovechan una optimización hecha en un componente que comparten con otra. En esos casos, el beneficio compartido se cuenta como una sola optimización. Por ejemplo, la cabecera del detalle de artista es un solo cambio, aunque la aprovechen HU04, HU12 y HU15.

| Historia | Componentes intervenidos |
|---|---|
| HU02, Consultar el detalle de un álbum | `AlbumDetailAdapter`, `CommentAuthorDao`, `CollectorRepositoryImpl` |
| HU04, Consultar el detalle de un artista | `PerformerDetailAdapter`, `PrizeRepositoryImpl`, `AppContainer` |
| HU05, Consultar el listado de coleccionistas | Sin cambios en su pantalla. Se verifica por regresión porque usa `CollectorRepositoryImpl`, que se modificó para HU02 y HU09. |
| HU07, Crear un álbum | `AlbumCreateFragment`, `CoverPreviewLoader` (clase nueva) |
| HU09, Comentar un álbum | `CommentCreateBottomSheet`, `CommentSheetRedraw` (clase nueva), `CommentAuthorDao`, `CollectorRepositoryImpl` |
| HU10, Agregar artistas favoritos a un coleccionista | `CollectorFavoritePickerUiState`, `CollectorFavoritePickerViewModel` |
| HU12, Agregar músicos a una banda | Sin cambios en su selector. Aprovecha los cambios de `PerformerDetailAdapter` al regresar al detalle de la banda. |
| HU13, Crear premios | Sin cambios en su formulario. Aprovecha los cambios del selector de premios al volver con el premio nuevo seleccionado. |
| HU14, Agregar un premio a un artista | `PrizePickerViewModel`, `PrizePickerUiState`, `PrizePickerFragment`, `PrizeAdapter`, `PrizeRepositoryImpl` |
| HU15, Agregar un álbum a un artista | `PerformerAlbumPickerUiState`. Además, aprovecha los cambios de `PerformerDetailAdapter` al volver al detalle. |

Los cambios se integraron en cuatro pull requests, uno por área funcional:

| Área | PR | Historias |
|---|---|---|
| Álbumes | [#153](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/pull/153) | HU07, HU02, HU09 |
| Artistas | [#154](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/pull/154) | HU04, HU15, HU12 |
| Premios | [#157](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/pull/157) | HU14, HU04, HU13 |
| Coleccionistas y autores de comentarios | [#177](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/pull/177) | HU10, HU02, HU09, HU05 |

## Herramientas

| Herramienta | Uso |
|---|---|
| Revisión del código y auditorías del equipo | Identificación de enlaces innecesarios, cálculos repetidos, consultas que leían una tabla completa y trabajo en el hilo principal |
| Android Lint (`./gradlew lintDebug`) | Verificación de que los cambios no agregan advertencias y revisión de las advertencias de desempeño en los archivos de las historias de la iteración 3 |
| detekt y Spotless | Análisis estático y formato del código Kotlin |
| JUnit y Espresso | Pruebas de regresión en API 21 y API 37 |

## Resumen por técnica

El siguiente diagrama resume las técnicas aplicadas, sus categorías y las historias en las que se usó cada una. Cada tarjeta corresponde a una subsección de este documento.

<!-- Subir tipos-optimizaciones-sprint3.png a GitHub y reemplazar el src. -->
<p align="center">
  <img width="100%" alt="Resumen de técnicas aplicadas en el Sprint 3" src="https://github.com/user-attachments/assets/d711c1d8-1c48-4b7f-956c-af202f4a61e7" />
</p>



---

## 1. Micro-optimizaciones

Una micro-optimización no cambia lo que hace la aplicación. Cambia cuánto le cuesta hacerlo. Cada una ahorra poco por separado, pero se aplica en operaciones que se ejecutan muchas veces durante el uso normal: enlazar una fila, procesar una tecla o filtrar un catálogo. Por eso, sumadas, se notan.

En la iteración 3 aparecieron cinco problemas de este tipo:

- Filas que se volvían a enlazar aunque su contenido visible no cambiara.
- Una consulta que leía una tabla completa para usar solo una parte.
- Ordenamientos que se repetían en cada búsqueda.
- Listas intermedias que se creaban sin necesidad.
- Formularios que se redibujaban completos con cada letra.

### 1.1 Micro-optimización con Lint

Igual que en el Sprint 2, Android Lint se usó como herramienta de apoyo y no como el origen de las micro-optimizaciones. La diferencia es que en este sprint su papel fue sobre todo de verificación. Con cada cambio se ejecutó `lintDebug` para comprobar que no se agregaban advertencias nuevas. La excepción es el PR de premios, como se indica en la sección 5.

Lint tuvo un papel menor porque los problemas de esta iteración son de un tipo que no detecta. Lint analiza el código de forma estática, archivo por archivo, y reconoce patrones conocidos, como una asignación dentro de `onDraw` o un layout con vistas de más. Lo que no puede saber es lo siguiente:

- Que una fila de un `RecyclerView` guarda un modelo completo y que, por eso, `DiffUtil` la vuelve a enlazar cuando cambia un dato que la fila no dibuja.
- Que un formulario redibuja todas sus partes con cada tecla.
- Que un ordenamiento se repite en cada búsqueda.
- Que un cruce de datos se hace en el hilo principal.

Por eso, los cambios de las secciones 1.2, 1.3, 2 y 3 provienen de la revisión del código.

En los archivos de las historias de la iteración 3 quedan las advertencias de Lint de la siguiente tabla. No se corrigieron en este sprint porque se decidió no modificar layouts ni archivos fuera de los componentes intervenidos.

| Regla de Lint | Archivo | Historia | Observación |
|---|---|---|---|
| `UseCompoundDrawables` (3 casos) | `fragment_comment_create_sheet.xml` | HU09 | Cada aviso con ícono usa un contenedor con un `ImageView` y un `TextView`. Es el mismo caso que se corrigió en HU11 en el Sprint 2. |
| `Autofill` | `fragment_prize_picker.xml` | HU14 | El buscador no declara cómo debe comportarse con el autocompletado del sistema. |
| `UseKtx` (2 casos) | `PrizeDateBottomSheet.kt` | HU14 | Se crea `ColorDrawable` de forma explícita en lugar de usar la extensión de Android KTX. |
| `SetTextI18n` | `PerformerDetailAdapter.kt` | HU04 | Un número se convierte a texto sin tener en cuenta el locale. |
| `UnusedResources` | `prizes.xml` (`prize_create_card_icon`) | HU13 | Dimensión declarada que no se usa. |
| `Overdraw` | `item_collector.xml`, `item_collector_favorite_option.xml` | HU05, HU10 | Proviene de `selectableItemBackground`, el fondo que genera el efecto de toque. Se conserva de forma intencional, igual que en el Sprint 2. |

### 1.2 Micro-optimización (CPU)

La mayoría de los cambios de CPU de este sprint siguen una misma idea: hacer el trabajo solo cuando cambia algo que lo justifica. La idea se aplicó de tres formas.

**Filas que guardan solo lo que dibujan.** Cuando una lista se actualiza, `DiffUtil` compara cada fila nueva con la anterior y vuelve a enlazar las que considera distintas. Si una fila guarda un modelo completo, cualquier cambio en ese modelo la vuelve distinta, aunque el cambio no afecte nada de lo que la fila muestra. Esto pasaba en las cabeceras de los detalles de álbum y de artista. Al publicar un comentario o agregar un integrante, la cabecera se volvía a enlazar completa, con sus imágenes y sus textos, sin mostrar nada nuevo. La solución fue que cada fila guarde solo los datos que dibuja.

**Consultas que traen solo las filas pedidas.** Se aplicó en la lectura de los autores de comentarios, que antes leía la tabla completa.

**Cálculos que se hacen una vez por cambio.** Se aplicó a lo que antes se recalculaba en cada lectura o búsqueda, como el orden del catálogo de favoritos o las filas del selector de premios.

| Historia | Clase | Antes | Después |
|---|---|---|---|
| HU02 | `AlbumDetailAdapter` | La fila de cabecera (`AlbumDetailRow.Header`) guardaba el `Album` completo, comentarios incluidos. Al publicar o resaltar un comentario, `DiffUtil` consideraba distinta la cabecera y la volvía a enlazar. Eso implicaba dos solicitudes a Glide (portada y avatar), todos los textos y un `DateTimeFormatter` nuevo. | La fila guarda solo lo que dibuja `HeaderHolder`: nombre, portada, género, fecha, artista, descripción, sello y número de canciones. Estos datos se arman con `Album.toHeaderRow()`. Publicar un comentario ya no enlaza la cabecera. Agregar una canción sí lo hace, porque cambia el contador visible. |
| HU04, HU12, HU15 | `PerformerDetailAdapter` | La fila de cabecera (`PerformerDetailRow.Header`) guardaba el `PerformerDetail` completo. Al agregar un integrante, un álbum o un premio, la cabecera dejaba de ser igual a la anterior y se volvía a enlazar, aunque su contenido visible fuera el mismo. | La cabecera guarda nombre, imagen, tipo, fecha y descripción, y solo esos campos participan en su igualdad. Las demás secciones del detalle conservan sus modelos, contadores y resaltados, porque son las que muestran lo que se agregó. |
| HU15 | `PerformerAlbumPickerUiState` | Las opciones del selector se armaban en dos pasos. Un `filter` creaba una lista intermedia y un `map` creaba la lista final. Además, el álbum seleccionado se buscaba de nuevo en cada lectura. | `buildArtistAlbumOptions` filtra y arma las opciones en un solo recorrido, con el mismo orden, la misma búsqueda y los mismos bloqueos. `selectedAlbum` se calcula una vez al construir cada estado inmutable. A diferencia de HU11 en el Sprint 2, aquí no se usa `lazy(LazyThreadSafetyMode.NONE)`. Este estado se lee desde Main y desde Default, y una evaluación diferida sin sincronización no sería segura. |
| HU02, HU09 | `CommentAuthorDao`, `CollectorRepositoryImpl` | Para mostrar los autores de los comentarios de un álbum, `readAuthorsOrEmpty` leía toda la tabla `comment_authors` con `getAll()`. Creaba una entidad por fila y luego filtraba en memoria. El costo crecía con todos los comentarios publicados en la app, no con los del álbum abierto. | Una nueva consulta trae solo los autores pedidos: `SELECT * FROM comment_authors WHERE commentId IN (:ids)`. `getByIdsInChunks` divide los ids en lotes de máximo 900 dentro de una `@Transaction`, para respetar el límite de variables de SQLite (ver sección 4). No cambian la caché, el mutex, la revalidación contra el backend, el manejo de `SQLiteException` ni el esquema. |
| HU10 | `CollectorFavoritePickerUiState`, `CollectorFavoritePickerViewModel` | `buildVisibleFavorites` ordenaba todo el catálogo de artistas con `sortedWith` en cada búsqueda y en cada selección. En cada ordenamiento volvía a calcular la clave sin mayúsculas de cada nombre. | El catálogo se ordena una vez por carga con `FAVORITE_PICKER_ORDER` (`name COLLATE NOCASE`, id y tipo) y se guarda ya ordenado en el estado. Buscar y seleccionar solo filtran esa lista. Si un reintento trae otro catálogo, se vuelve a ordenar. El orden visible no cambia. |
| HU14, HU13 | `PrizePickerUiState`, `PrizePickerViewModel` | `visiblePrizes` y `selectedPrize` eran getters. Cada lectura volvía a filtrar el catálogo, recortando el texto de búsqueda una vez por premio, o lo recorría con `firstOrNull`. Además, `render()` creaba de nuevo todas las filas con `map` en cada llamada. | `prepareVisiblePrizes` recorre el catálogo una vez y recorta la búsqueda una sola vez. Devuelve las filas ya marcadas como asignadas o seleccionadas, junto con el premio seleccionado. El resultado se guarda en propiedades del estado y solo se recalcula cuando cambian la búsqueda, la selección o el catálogo. `assignedPrizeIds` reemplaza la cadena `filter` + `map` + `toSet` por un solo recorrido. |

### 1.3 Micro-optimización (render)

En la iteración 3 aparecen formularios con muchos estados visuales: valoraciones con estrellas, mensajes de error, botones que se habilitan o se deshabilitan y listas con elementos seleccionados. El patrón habitual en la app es una función `render()` que recibe el estado completo y actualiza toda la pantalla. Es un patrón simple y fácil de mantener, pero tiene un costo. Cada cambio de estado, por pequeño que sea, vuelve a dibujar todas las partes, incluidas las que no cambiaron. Cuando el estado cambia con cada tecla, ese costo se paga muchas veces seguidas.

Los ajustes de esta subsección conservan el patrón, pero hacen que cada parte se redibuje solo cuando cambia el dato del que depende.

| Historia | Clase | Antes | Después |
|---|---|---|---|
| HU09 | `CommentCreateBottomSheet`, `CommentSheetRedraw` | Cada letra escrita en "Comentar álbum" ejecutaba el `render` completo de la hoja. Eso incluía `setImageResource` en las cinco estrellas, `getString` para la etiqueta de valoración y la actualización de los errores, el fondo del campo y los botones. Escribir no cambia ninguna de esas partes. | `CommentSheetRedraw` compara el último estado dibujado con el nuevo y decide qué partes redibujar según el dato que cambió. La etiqueta depende de la valoración. Las estrellas dependen de la valoración y del envío. Los botones dependen del envío. Los errores y el error de envío se tratan como partes independientes. La lista de estrellas se arma una vez por vista. Se conservan `isSelected`, la descripción de cada estrella y el anuncio accesible de la valoración. |
| HU14 | `PrizePickerFragment`, `PrizeAdapter` | Cada `render()` construía una lista nueva y la entregaba al adapter, incluso cuando solo cambiaba la fecha o empezaba el guardado. Con cada entrega, `DiffUtil` volvía a comparar todas las filas. | El Fragment entrega al adapter las filas que ya preparó el ViewModel (`PrizePickerRow`) y solo llama a `submitList` cuando cambia la instancia de la lista (`submittedRows`). Un cambio de fecha o del estado de envío ya no recorre el catálogo. |

---

## 2. Hilos y corrutinas para evitar ANRs

Android considera que una aplicación no responde (ANR) cuando el hilo principal deja de atender un evento de entrada durante varios segundos. Mucho antes de llegar a ese punto, el usuario ya percibe el problema. Para mantener una animación fluida, cada cuadro debe estar listo en unos 16 ms, así que un cálculo de pocas decenas de milisegundos en el hilo principal ya se nota como un salto al desplazarse o una tecla que tarda en aparecer.

Igual que en el Sprint 2, el backend no pagina sus respuestas. Por eso el catálogo de premios y las asignaciones de un artista no tienen un tamaño acotado, y cualquier cálculo que los recorra crece con ellos. En estas pantallas no se reprodujo un ANR. El objetivo de los cambios es preventivo: que el hilo principal quede libre para la interfaz aunque los datos crezcan.

Para eso se usaron dos estrategias complementarias:

- **Mover el trabajo pesado a `Dispatchers.Default`**, el dispatcher pensado para cálculos en CPU. El hilo principal solo recibe el resultado final.
- **Usar corrutinas cancelables** para no terminar trabajo que ya no sirve, como el filtrado de una búsqueda que el usuario ya reemplazó o la carga de una URL que sigue escribiendo.

En el selector y en el repositorio de premios, el dispatcher se inyecta por constructor, con `Dispatchers.Default` como valor por defecto. Es el mismo patrón que usan los ViewModels y repositorios del Sprint 2, y permite sustituirlo por un dispatcher de prueba.

### 2.1 ANR (hilos/corrutinas)

| Historia | Clase | Antes | Después |
|---|---|---|---|
| HU14, HU13 | `PrizePickerViewModel` | El filtrado del catálogo, el cálculo de los premios asignados y el armado de las filas corrían en el hilo principal en cada `render()`. Al escribir rápido en el buscador, cada letra repetía el trabajo completo. | `publishCatalog` y `refreshVisiblePrizes` preparan las filas con `withContext(defaultDispatcher)`. Cada búsqueda o selección nueva cancela la anterior (`filterJob`), así que solo se publica el último resultado. El premio creado desde HU13 sigue apareciendo primero y seleccionado. Una búsqueda hecha durante una recarga fallida también se aplica. |
| HU04, HU14 | `PrizeRepositoryImpl`, `AppContainer` | `resolveArtistPrizes` cruza las asignaciones del artista con todo el catálogo de premios. Se ejecutaba en el hilo que llamaba al repositorio, que en el detalle del artista es el principal. | El cruce corre con `withContext(defaultDispatcher)`, inyectado desde `AppContainer`. El repositorio hace las mismas solicitudes, devuelve los mismos premios y reporta los mismos errores ante asignaciones duplicadas o inconsistentes. Por eso, el detalle del artista no tuvo que cambiar su llamada. |
| HU07 | `CoverPreviewLoader`, `AlbumCreateFragment` | La vista previa de la portada reaccionaba a cada carácter. Cada cambio en la URL iniciaba una solicitud a Glide, casi siempre con una dirección incompleta que terminaba en error. | La vista previa espera 400 ms sin cambios antes de pedir la imagen. Cada cambio cancela la espera anterior. La corrutina vive en el `viewLifecycleOwner.lifecycleScope`, así que no publica sobre una vista destruida. Una URL vacía limpia la portada al instante y la URL restaurada al rotar se muestra sin esperar. Guardar el álbum no depende de la imagen. |

Durante la revisión también se verificaron prácticas que ya existían y se conservaron:

- El selector de favoritos de HU10 ya armaba sus filas en `Dispatchers.Default` y cancelaba las búsquedas anteriores.
- El selector de álbumes de HU15 ya calculaba sus opciones fuera del hilo principal.
- La conversión de autores de comentarios en `CollectorRepositoryImpl` ya corría en `defaultDispatcher`.

Los cambios de HU10 y HU15 de la sección 1.2 reducen el trabajo de esos cálculos, pero no se presentan como migraciones nuevas fuera del hilo principal.

---

## 3. Reducción del consumo de memoria

En Android, la memoria de los objetos que ya no se usan la libera el recolector de basura. Crear objetos de vida corta en rutas que se repiten mucho, como el enlace de filas, el procesamiento de cada tecla o la lectura de la base local, hace que el recolector trabaje con más frecuencia. Esas recolecciones compiten con la interfaz por el procesador y pueden producir pausas durante el desplazamiento o la escritura. El efecto es mayor en los equipos de gama baja, que tienen menos memoria disponible para la app.

El otro riesgo es la retención: una fila reciclada o una vista destruida que conserva referencias a datos que ya no muestra. Esa memoria no se puede liberar mientras exista la referencia.

En esta sección se presentan los cambios que atacan estos dos problemas.

### 3.1 Memoria (asignaciones)

Algunos de estos cambios son consecuencia directa de las optimizaciones de CPU y de render. Si una parte no se redibuja o una fila no se vuelve a enlazar, tampoco se crean los objetos que ese trabajo necesitaba.

| Historia | Clase | Antes | Después |
|---|---|---|---|
| HU09 | `CommentCreateBottomSheet` | Cada letra creaba de nuevo la lista de estrellas y volvía a resolver los drawables y textos de partes que no cambiaban. | Como las partes que no cambian ya no se redibujan (sección 1.3), escribir no vuelve a resolver drawables ni textos de las estrellas, la etiqueta, los errores ni los botones. |
| HU02 | `AlbumDetailAdapter` (`HeaderHolder`) | Cada enlace de la cabecera creaba un `DateTimeFormatter`. | El formateador se crea una vez por holder y se reutiliza en cada enlace. |
| HU04 | `PerformerDetailAdapter` (`HeaderHolder`, `AwardHolder`, `AlbumHolder`, `AlbumActionHolder`, `PrizeActionHolder`) | Cada `bind` creaba un `DateTimeFormatter` y registraba lambdas nuevas con `setOnClickListener`. | Los formateadores se crean una vez por holder, con el locale vigente. Los listeners se registran al crear el holder y leen el elemento enlazado en el momento del toque. El botón de premios consulta el valor actualizado de `canRetry`. |
| HU02, HU09 | `CommentAuthorDao`, `CollectorRepositoryImpl` | Abrir un álbum creaba un `CommentAuthorEntity` por cada autor guardado en la app, aunque el álbum tuviera pocos comentarios. | Solo se crean las entidades de los comentarios del álbum abierto. Es un ahorro de memoria transitoria, porque el índice que conserva el repositorio no cambia. |

### 3.2 Memoria (imágenes / Glide)

Las imágenes son los objetos más costosos que maneja la app. Cada solicitud a Glide puede implicar una descarga, la decodificación a bitmap y, si falla, el manejo del error. Por eso, evitar solicitudes innecesarias reduce a la vez el uso de memoria, de CPU y de red.

| Historia | Clase | Antes | Después |
|---|---|---|---|
| HU07 | `CoverPreviewLoader` | Escribir una URL de 71 caracteres iniciaba 71 solicitudes a Glide y unas 70 cargas reales, cada una con su decodificación y su manejo de error. | Se hace una sola solicitud cuando la escritura se detiene 400 ms. Así se evitan las decodificaciones y los errores de las URL incompletas. |
| HU02 | `AlbumDetailAdapter` | Cada publicación de un comentario repetía las solicitudes de la portada y del avatar del artista. | Como la cabecera ya no se vuelve a enlazar (sección 1.2), no se repiten esas dos solicitudes. |

### 3.3 Memoria (retención de vistas)

| Historia | Clase | Antes | Después |
|---|---|---|---|
| HU04 | `PerformerDetailAdapter` | Con el listener registrado en cada `bind`, una fila podía quedar con el álbum de un enlace anterior. | La fila de álbum guarda solo el id del elemento enlazado y lo limpia en `onViewRecycled`. Una fila reciclada no conserva el álbum anterior ni puede abrir uno incorrecto. |

Las clases nuevas de HU07 y HU09 también se diseñaron para no retener vistas destruidas, ligándolas al ciclo de vida de la vista. La espera de la vista previa de la portada se cancela al destruir la vista. La hoja de comentario reinicia su lista de estrellas y su último estado dibujado al crear y al destruir la vista.

---

## 4. Integridad de la base local

Esta sección no describe una optimización, sino un cuidado necesario para que una de ellas fuera segura. Cambiar la lectura completa de autores de comentarios por una consulta filtrada (sección 1.2) parece directo, pero en las versiones antiguas de Android tiene un riesgo.

SQLite limita la cantidad de parámetros que puede recibir una sola consulta. En las versiones que incluye Android 11 y anteriores, ese límite es de 999. Una consulta `IN (:ids)` usa un parámetro por cada id, así que en un álbum con muchos comentarios podía superar el límite y fallar.

| Historia | Clase | Riesgo | Cómo se resolvió |
|---|---|---|---|
| HU02, HU09 | `CommentAuthorDao` | La lectura completa de la tabla existía precisamente para evitar el límite de 999 variables de SQLite (#139). Una consulta `IN (:ids)` sin límite habría reintroducido ese problema en álbumes con muchos comentarios. | Los ids se dividen en lotes de 900. Es el mismo límite de `MAX_IDS_PER_STATEMENT` que usan `AlbumDao`, `CollectorDao` y `PerformerDao` desde el arreglo de Room (#152). Los lotes se leen dentro de una transacción, para que el resultado sea consistente. `CommentAuthorDaoTest` cubre subconjuntos, conjuntos vacíos, ids inexistentes y lecturas de 1 500 y 2 500 ids. |

---

## 5. Pruebas de regresión

Como ningún cambio debía modificar la funcionalidad ni la interfaz, cada optimización se acompañó de pruebas que confirman que la app se comporta igual que antes. Con cada cambio se ejecutó `./gradlew spotlessCheck detekt lintDebug testDebugUnitTest` y la regresión instrumentada en emuladores con API 21 (Android 5.0) y API 37. Las excepciones se indican en los resultados por PR.

| Historia | Pruebas que cubren los cambios | API 21 | API 37 |
|---|---|---|---|
| HU07 | `CoverPreviewLoaderTest` (6), `AlbumCreateScreenTest` | Aprobado | Aprobado |
| HU02 | `AlbumHeaderRowTest` (5), `AlbumDetailScreenTest`, `TrackCreateScreenTest` (regresión de HU08) | Aprobado | Aprobado |
| HU09 | `CommentSheetRedrawTest` (6), `CommentCreateScreenTest` | Aprobado | Aprobado |
| HU04 | `PerformerHeaderRowTest`, `PerformerDetailScreenTest` | Aprobado | Aprobado |
| HU12 | `BandMemberPickerScreenTest` | Aprobado | Aprobado |
| HU15 | `PerformerAlbumOptionsTest`, `PerformerAlbumPickerScreenTest` | Aprobado | Aprobado |
| HU02, HU09 (autores) | `CommentAuthorDaoTest` (subconjunto, conjunto vacío, ids inexistentes, 1 500 y 2 500 ids), `CollectorRepositoryImplTest` (lectura parcial y lotes de 900) | Aprobado | Aprobado |
| HU10 | `CollectorFavoritePickerViewModelTest` (orden aplicado una vez, conservado al buscar y seleccionar, y reaplicado al reintentar), `CollectorFavoritePickerScreenTest` | Aprobado | Aprobado |
| HU14 | `PrizePickerViewModelTest` (15, incluidas búsqueda y selección durante una recarga fallida y publicación solo de la última búsqueda), `PrizeRepositoryImplTest` (30), `PrizePickerScreenTest` | Aprobado |  Aprobado |
| HU13 | `PrizeCreateScreenTest` | Aprobado | Aprobado |
| HU05 | `CollectorListScreenTest` (regresión tras el cambio en `CollectorRepositoryImpl`) | Aprobado | Aprobado |

Resultados por PR:

- **Álbumes (#153).** 582 pruebas unitarias en verde, 17 de ellas nuevas. En las pruebas E2E seleccionadas pasaron 30 de 30 en API 21 y en API 37, con la semilla de datos restaurada antes de cada ejecución.
- **Artistas (#154).** Suite unitaria en verde, con 5 pruebas nuevas. En las pruebas E2E seleccionadas pasaron 51 de 51 en API 21 y en API 37.
- **Coleccionistas y autores (#177).** `testDebugUnitTest` completo en verde. En la suite E2E completa pasaron 177 de 179 pruebas en API 37 y 176 de 179 en API 21. Ninguna falla proviene del cambio:
  - Las dos fallas de `PrizePickerScreenTest`, en ambas versiones, ocurren porque el `POST /musicians` que hace la prueba recibe un error 500 por `duplicate key`. La semilla inserta los músicos 100 y 101 sin avanzar la secuencia de la base de datos.
  - La falla de `CollectorAlbumPickerScreenTest` en API 21 es por tiempo de espera.
  - Ejecutadas de forma aislada, estas pruebas pasan 5 de 5 y 8 de 8.
- **Premios (#157).** Pasaron `PrizePickerViewModelTest` (15) y `PrizeRepositoryImplTest` (30), además de Spotless y detekt. El PR no reporta la ejecución de `lintDebug`, de la suite unitaria completa ni de Espresso. La cobertura E2E de HU14 proviene de la suite completa ejecutada en #177, donde solo falló el caso del backend descrito arriba.

---

## 6. Conclusiones

Como en el Sprint 2, el punto de partida fue que Vinilos debe funcionar bien tanto en un equipo de gama baja con Android 5.0 como en un teléfono actual. Las historias de la iteración 3 traen un reto distinto al de los listados del sprint anterior. Son pantallas de detalle que se vuelven a dibujar cada vez que el usuario agrega algo, y selectores y formularios que responden a cada tecla. En ellas el desempeño depende menos de la carga inicial y más del trabajo que se repite durante el uso.

La revisión mostró que la app hacía más trabajo del necesario justo en esas operaciones:

- Cabeceras de detalle que se volvían a enlazar al publicar un comentario o agregar un integrante, aunque no mostraran nada nuevo.
- Formularios que redibujaban todas sus partes con cada letra escrita.
- Solicitudes de imagen por cada carácter de una URL incompleta.
- Una consulta que leía todos los autores de comentarios de la app para mostrar los de un solo álbum.
- Catálogos que se ordenaban o filtraban de nuevo en cada búsqueda, selección o render.
- Cruces de datos en el hilo principal, con un costo que crece con el catálogo porque el backend no pagina.

Para resolverlo aplicamos el mismo criterio del Sprint 2, con dos ideas nuevas que surgieron de este tipo de pantallas:

- Calcular una sola vez lo que solo cambia con un evento.
- Guardar en cada fila solo lo que dibuja, para que `DiffUtil` no la vuelva a enlazar sin razón.
- Leer de la base local solo lo que la pantalla necesita, sin superar los límites de SQLite en versiones antiguas.
- No crear objetos en las rutas que se ejecutan con más frecuencia y cancelar el trabajo que deja de servir.
- Dejar el hilo principal dedicado a la interfaz.

Como resultado, las historias de la iteración 3 hacen menos trabajo al escribir, buscar, seleccionar y volver a las pantallas de detalle, sin cambios en la funcionalidad ni en la interfaz, como confirman las pruebas unitarias y Espresso en API 21 y API 37. Quedan pendientes las advertencias de Lint de la sección 1.1, que no estaban en el alcance de este sprint. El efecto de estos cambios sobre el consumo de CPU, memoria y fluidez, antes y después, en tres dispositivos físicos se analiza en el [Reporte de perfilamiento de desempeño](Reporte-de-perfilamiento-de-desempeño-Sprint-3).
