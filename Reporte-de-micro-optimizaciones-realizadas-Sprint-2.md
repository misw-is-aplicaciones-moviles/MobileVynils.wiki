# Reporte de micro-optimizaciones y manejo de recursos (Sprint 2)

## Objetivo

Aplicar a las cinco historias de usuario de las iteraciones 1 y 2 (HU01, HU03, HU06, HU08 y HU11) las técnicas de manejo de recursos solicitadas para el sprint: micro-optimizaciones apoyadas en Android Lint, uso de hilos y corrutinas para evitar ANRs y reducción del consumo de memoria. El trabajo se enfocó en eliminar cálculos repetidos, asignaciones innecesarias en rutas frecuentes (`bind`, `onDraw`, filtrado) y procesamiento de datos en el hilo principal, sin modificar la funcionalidad ni la interfaz de la aplicación.

Este trabajo parte de una condición de la app: Vinilos debe funcionar en dispositivos con capacidades muy distintas, desde equipos de gama baja con Android 5.0 (API 21) hasta teléfonos actuales, por lo que reducir el trabajo que hace en cada pantalla disminuye el riesgo de problemas de desempeño asociados a la fragmentación.

## Alcance

| Historia | Componentes intervenidos |
|---|---|
| HU01, Consultar catálogo de álbumes | `AlbumDao`, `AlbumRepositoryImpl`, `AlbumListViewModel`, `AlbumAdapter` |
| HU03, Consultar listado de artistas | `PerformerRepositoryImpl`, `PerformerListViewModel`, `PerformerAdapter`, `PerformerListFragment`, `AppContainer` |
| HU06, Consultar detalle de coleccionista | `CollectorDetailAdapter` (`FavoritesHolder`, `FavoriteAdapter`) |
| HU08, Asociar tracks a un álbum | `TrackDurationView` |
| HU11, Agregar un álbum a un coleccionista | `CollectorAlbumPickerUiState`, `CollectorAlbumPickerViewModel`, `CollectorAlbumPickerFragment`, `CollectorAlbumAddSheet` |
| Transversal | `MainActivity` (barra de navegación inferior), `NetworkClient` |

## Herramientas

| Herramienta | Uso |
|---|---|
| Revisión del código | Identificación de cálculos repetidos, asignaciones en rutas frecuentes y trabajo en el hilo principal |
| Android Lint (`./gradlew lintDebug`) | Detección de advertencias de desempeño y de layout en los archivos de las historias seleccionadas |
| detekt y Spotless | Análisis estático y formato del código Kotlin |
| StrictMode (build debug) | Detección de violaciones de red y de hilos en tiempo de ejecución |
| JUnit y Espresso | Pruebas de regresión en API 21 y API 37 |

## Resumen por técnica

| Técnica solicitada | Categorías | Historias |
|---|---|---|
| 1. Micro-optimizaciones | Micro-optimización con Lint, Micro-optimización (CPU), Micro-optimización (layout) | HU01, HU03, HU06, HU11, barra inferior |
| 2. Hilos y corrutinas para evitar ANRs | ANR (hilos/corrutinas), Red / diagnóstico (StrictMode) | HU01, HU03, HU11, toda la app |
| 3. Reducción del consumo de memoria | Memoria (asignaciones), Memoria (imágenes / Glide), Memoria (retención de vistas) | HU01, HU03, HU06, HU08, HU11 |

---

## 1. Micro-optimizaciones

En esta sección se presentan los cambios puntuales que reducen el costo de CPU de operaciones frecuentes. Incluye las advertencias de Android Lint corregidas en las pantallas de las historias, las consultas que materializaban más datos de los necesarios, los valores derivados que se recalculaban en cada lectura y los objetos de UI que se reconstruían aunque su estado no cambiara.

### 1.1 Micro-optimización con Lint

En esta subsección se presenta cómo se usó Android Lint dentro del trabajo, las advertencias que se corrigieron en las pantallas de las historias seleccionadas y la advertencia que se conservó de forma intencional.

Lint se usó como herramienta de apoyo y no como el origen principal de las micro-optimizaciones. El análisis con `lintDebug` se revisó solo sobre los archivos de las cinco historias, y se corrigieron las advertencias con efecto en el desempeño o en la cantidad de vistas. La mayoría de los cambios de las secciones 1.2, 1.3, 2 y 3 provienen de la revisión del código, porque corresponden a problemas que Lint no detecta: getters que recalculan listas en cada lectura, consultas que cargan una tabla completa para obtener un booleano, adaptadores que se recrean en cada `bind` o conversiones de datos en el hilo principal.

| Regla de Lint | Archivo | Antes | Después |
|---|---|---|---|
| `DrawAllocation` | `TrackDurationView.kt` (HU08) | Creación de objetos `RectF` dentro de `onDraw`. | Reutilización de un único `RectF`. El detalle está en la sección 3.1. |
| `UseCompoundDrawables` (2 casos) | `fragment_collector_album_add_sheet.xml` | Cada aviso de error de la hoja estaba compuesto por un `LinearLayout` con un `ImageView` y un `TextView`. | Un único `TextView` con el ícono como compound drawable. Se reduce de tres a una la cantidad de vistas que se inflan, miden y dibujan por aviso. |
| `Autofill` | `fragment_collector_album_picker.xml` | El campo de búsqueda no declaraba su comportamiento frente al autocompletado del sistema. | Se agrega al buscador la configuración de autocompletado que exige la regla. |
| `UseKtx` | `CollectorAlbumAddSheet.kt` | Creación explícita de `ColorDrawable(color)`. | Uso de la extensión `color.toDrawable()` de Android KTX. |

En los archivos de las cinco historias no quedan advertencias de desempeño por corregir. Se conserva intencionalmente `Overdraw` en las filas de HU03 (`item_performer.xml`) y HU11, porque proviene de `selectableItemBackground`, el fondo que genera el efecto de toque; eliminarlo afectaría la retroalimentación visual de la fila.

### 1.2 Micro-optimización (CPU)

Para reducir el tiempo de carga del catálogo, la respuesta de los filtros y búsquedas y el costo de navegar entre pestañas, se hicieron micro-optimizaciones de CPU de tres tipos: consultas a la base de datos que solo traen lo necesario, valores que se calculan una vez por cambio en lugar de en cada lectura y componentes que se reutilizan en lugar de reconstruirse. En la tabla se detalla cada cambio.

| Historia | Clase | Antes | Después |
|---|---|---|---|
| HU01 | `AlbumDao`, `AlbumRepositoryImpl` | `hasCachedAlbums()` ejecutaba `albumDao.getAll().isNotEmpty()`: leía todas las filas de la tabla y creaba un `AlbumEntity` por cada una para obtener un booleano. | Nueva consulta `SELECT EXISTS(SELECT 1 FROM albums)`. SQLite se detiene en la primera fila y no se materializa ninguna entidad; el costo deja de depender del tamaño del catálogo. |
| HU01 | `AlbumListViewModel` | La posición de cada fila (01, 02, ...) se generaba con `String.format(Locale.ROOT, "%02d", index + 1)`, que interpreta el patrón de formato en cada llamada. | `(index + 1).toString().padStart(2, '0')`, con el mismo resultado, incluidos los valores de 100 en adelante. |
| HU03 | `PerformerListViewModel` | Con el filtro Todos se ejecutaba `loaded.filter { filter.accepts(it.type) }`, que recorre la lista completa y produce una copia idéntica. | `visibleFor(filter)` retorna `loaded` sin copiarla cuando el filtro es `ALL`. El filtrado se mantiene para Músicos y Bandas. Compartir la referencia es seguro porque `loaded` es inmutable y solo se reemplaza. |
| HU11 | `CollectorAlbumPickerUiState` | `visibleAlbums` era un getter que filtraba el catálogo y creaba nuevas instancias de `CollectorAlbumPickerOption` en cada lectura. El Fragment lo leía hasta cuatro veces por `render()`. | Propiedad del `data class` calculada una vez por cambio de búsqueda o selección mediante `buildVisibleAlbums`, que concentra la regla de filtrado, omite las comparaciones de texto cuando la búsqueda está vacía y crea el `ArrayList` con su capacidad final. |
| HU11 | `CollectorAlbumPickerUiState` | `selectedAlbum` era un getter que ejecutaba `firstOrNull` sobre la lista en cada lectura, dos veces por `render()`. | `by lazy(LazyThreadSafetyMode.NONE)`, evaluado una vez por instancia de estado y reutilizado por `canContinue`. Se usa `NONE` porque el estado solo se lee desde el hilo principal y se evita el costo de sincronización. |
| Barra inferior | `MainActivity` | `applyBarShape()` construía un `MaterialShapeDrawable` nuevo en cada llamada (`ShapeAppearanceModel`, `getColor`, `getDimension` y sombra en modo compatibilidad), en cada cambio de pestaña o destino, aunque la forma no cambiara. | `appliedHump` registra la forma aplicada y la función retorna de inmediato si no hay cambio. Los fondos plano y con joroba se crean de forma diferida en `createBarBackground()` y se reutilizan. Se mantienen en la Activity para que una recreación vuelva a resolver color, elevación y dimensiones de la configuración vigente. |

### 1.3 Micro-optimización (layout)

En las listas había trabajo de medida y dibujo que se podía evitar al actualizarlas o desplazarlas, así que se ajustó el uso de `RecyclerView`: se evitan mediciones que no cambian el resultado, búsquedas repetidas de vistas y la recreación de listas anidadas completas. La tabla resume cada ajuste.

| Historia | Clase | Antes | Después |
|---|---|---|---|
| HU03, HU11 | `PerformerListFragment`, `CollectorAlbumPickerFragment` | Cada `submitList` provocaba que el `RecyclerView` recalculara sus propias dimensiones. | `setHasFixedSize(true)`. En HU03 la lista es `match_parent` dentro del `SwipeRefreshLayout` y en HU11 su alto lo fija el `layout_weight`, por lo que el tamaño no depende del contenido. |
| HU11 | `CollectorAlbumPickerFragment` | El `ViewHolder` inflaba el binding y luego invocaba `bind(itemView)`, que repetía todos los `findViewById` de la fila. | El adapter infla el binding en `onCreateViewHolder` y lo entrega al holder; la búsqueda de vistas ocurre una sola vez por fila. |
| HU06 | `CollectorDetailAdapter` | Cada `bind` de `FavoritesHolder` asignaba `list.adapter = FavoriteAdapter(favorites, onClick)`. El `RecyclerView` horizontal descartaba sus holders, volvía a inflar y enlazar cada chip y perdía la posición de desplazamiento. | El `FavoriteAdapter` se crea una vez en el `init` del holder y `bind` solo invoca `submitList(favorites)`. `FavoriteAdapter` pasa de `RecyclerView.Adapter` a `ListAdapter` con `FavoriteDiff` (comparación por `id` y por contenido), de modo que `DiffUtil` solo vuelve a enlazar los elementos modificados. Se conserva además la posición de la tira. |

---

## 2. Hilos y corrutinas para evitar ANRs

En esta sección se presentan los cambios que trasladan fuera del hilo principal el procesamiento de datos cuyo costo depende del tamaño de las listas, junto con la corrección de una violación de StrictMode relacionada con la red. El objetivo es que el hilo principal quede libre para atender la interfaz y que la aplicación no deje de responder.

El backend no pagina sus respuestas, por lo que el tamaño de las listas no está acotado. Room ejecuta las consultas en su propio executor, pero retorna el resultado al hilo que realizó la llamada, que en estas pantallas es el principal. Por esta razón, las conversiones y el armado de filas, cuyo costo crece con la cantidad de datos, se trasladaron a `Dispatchers.Default`. En todos los casos el dispatcher se inyecta por constructor (con `Dispatchers.Default` como valor por defecto en los ViewModels), siguiendo el patrón existente en `CollectorListViewModel`, lo que permite sustituirlo por `StandardTestDispatcher` en las pruebas.

### 2.1 ANR (hilos/corrutinas)

Con listas grandes, cargar o filtrar datos en el hilo principal puede dejar la interfaz sin responder. Por eso se trasladó a `Dispatchers.Default` el trabajo que antes corría ahí: la conversión de datos entre Room y el modelo de la app, el armado de las filas y el filtrado del buscador. En la tabla se detalla el problema y el cambio en cada historia.

| Historia | Clase | Antes | Después |
|---|---|---|---|
| HU01 | `AlbumRepositoryImpl`, `AlbumListViewModel` | Para mostrar el catálogo, cada álbum pasa por varias transformaciones: de la tabla de Room (`AlbumEntity`) al modelo de la app y de este a la fila que se pinta en pantalla (`AlbumItem`). Al guardar la respuesta del backend en la caché se hace el camino inverso, de modelo a entidad. Room ejecuta la consulta en segundo plano, pero entrega el resultado en el hilo principal, y todas estas transformaciones se hacían ahí. Como el backend no pagina, el tiempo de este trabajo crece con el tamaño del catálogo, y mientras dura el hilo principal no puede atender toques, desplazamiento ni dibujo. Con catálogos grandes esto produce congelamientos y, en el peor caso, un ANR. | Las transformaciones se ejecutan en un hilo de fondo con `withContext(defaultDispatcher)`. En el repositorio se trasladan la conversión al leer la caché, la conversión antes de guardar con `replaceAll` y la relectura posterior. En el ViewModel, `publish()` pasa a ser `suspend` y arma las filas con `mapIndexed(::toItem)` en `Dispatchers.Default`. El hilo principal solo recibe la lista final para pintarla. |
| HU03 | `PerformerRepositoryImpl`, `PerformerListViewModel`, `AppContainer` | El listado de artistas tenía el mismo problema que el catálogo: la conversión de las filas de Room a modelos (`rows.toModels()` en `readAll()`), la conversión inversa antes de guardar en la caché y el armado de las filas de la lista (`map(::toItem)`) se hacían en el hilo principal. El costo crecía con la cantidad de artistas y la interfaz quedaba bloqueada mientras duraba. Además, el filtro (Todos, Músicos o Bandas) se tomaba al empezar el procesamiento, así que si el usuario cambiaba de chip en ese intervalo podía mostrarse el resultado del filtro anterior. | Las conversiones del repositorio y del ViewModel se ejecutan en un hilo de fondo con `withContext(defaultDispatcher)`. El repositorio recibe el dispatcher desde `AppContainer` y hace la conversión dentro del `mutex` que ya protegía la caché. `publish()` es `suspend` y lee el filtro en el momento de publicar el resultado, de modo que siempre se aplica el chip que el usuario tiene seleccionado. |
| HU11 | `CollectorAlbumPickerViewModel` | Cada vez que el usuario escribía una letra en el buscador, se recorría el catálogo completo comparando nombre, intérprete y género, y se armaban las filas de resultado, todo en el hilo principal. Con un catálogo grande y escritura rápida, ese trabajo se acumulaba tecla tras tecla y el campo de texto podía responder con retraso. Como cada búsqueda se procesaba completa, los resultados de búsquedas anteriores también ocupaban el hilo aunque ya no fueran útiles. | El filtrado corre en un hilo de fondo con `withContext(defaultDispatcher)`. Un `filterJob` cancela la búsqueda anterior cuando llega una nueva y, como `withContext` comprueba la cancelación al retornar, nunca se publica un resultado obsoleto: solo se muestra el de la última búsqueda. En la carga inicial, catálogo y filas se publican en el mismo estado, lo que evita mostrar por un instante el mensaje de sin resultados. |

Prácticas existentes verificadas y conservadas en HU11: carga paralela de datos con `async`/`await` y envío del POST en `Dispatchers.IO`.

### 2.2 Red / diagnóstico (StrictMode)

Se etiquetaron los sockets que abre OkHttp, con lo que el diagnóstico de StrictMode queda limpio y el Network Profiler atribuye correctamente el tráfico de red a la app. El cambio aplica a todas las historias que consumen el backend y se detalla en la tabla.

| Alcance | Clase | Antes | Después |
|---|---|---|---|
| Toda la app | `NetworkClient` | En el build de debug, StrictMode reportaba `UntaggedSocketViolation` para los sockets abiertos por OkHttp. | OkHttp utiliza un `TaggedSocketFactory` que envuelve el factory por defecto e invoca `TrafficStats.setThreadStatsTag(...)` antes de crear cada socket. La etiqueta se aplica en el factory porque OkHttp crea los sockets en sus propios hilos, que es donde StrictMode la verifica. Adicionalmente, el Network Profiler atribuye el tráfico a la aplicación. |

---

## 3. Reducción del consumo de memoria

En esta sección se presentan los cambios que reducen la creación de objetos de vida corta en métodos que se ejecutan con alta frecuencia y liberan recursos (bitmaps, descargas en curso y referencias a vistas) cuando dejan de usarse. Las asignaciones en `bind` y `onDraw` aumentan la frecuencia de recolección de basura, lo que puede producir pausas perceptibles durante el desplazamiento o las animaciones.

### 3.1 Memoria (asignaciones)

Para reducir la presión sobre el recolector de basura durante el dibujo, el desplazamiento de listas y la escritura, se eliminaron los objetos de vida corta que se creaban en `onDraw`, en cada `bind` y con cada pulsación del teclado. En la tabla se detalla cada cambio.

| Historia | Clase | Antes | Después |
|---|---|---|---|
| HU08 | `TrackDurationView` | Cada `onDraw` creaba entre uno y cuatro objetos `RectF(shape)` para el borde, la sombra y los anillos de error, caso reportado por Lint como `DrawAllocation`. | Un único campo `drawingBounds` que se reutiliza con `set(shape)` antes de cada `drawRoundRect`. Compartir la instancia es seguro porque `Canvas` consume el rectángulo en el momento de la llamada. |
| HU01, HU03, HU06, HU11 | `AlbumAdapter`, `PerformerAdapter`, `CollectorDetailAdapter`, `CollectorAlbumPickerFragment` | Cada `bind` registraba un lambda nuevo mediante `setOnClickListener`. | El listener se registra una vez en el `init` del `ViewHolder` y obtiene el elemento actual desde una propiedad del holder (`current` o `boundFavorite`). |
| HU11 | `CollectorAlbumPickerFragment` | Cada `bind` resolvía el color de fondo con `ContextCompat.getColor`. | Los colores de fila seleccionada y no seleccionada se resuelven una vez por holder. |
| HU11 | `CollectorAlbumAddSheet` | En cada dígito ingresado, `render()` invocaba `keypadButtons()`, que construía una lista de 12 botones, y realizaba cerca de 8 llamadas a `ContextCompat.getColor`. | La lista `keypad` se construye una vez al configurar la vista y los colores se agrupan en `SheetColors`, resuelto en `onViewCreated`. Ambos se anulan en `onDestroyView` para que el Fragment no retenga vistas destruidas. |

### 3.2 Memoria (imágenes / Glide)

Las imágenes de las listas seguían ocupando memoria y descargándose aunque su fila ya no estuviera en pantalla. Las solicitudes de Glide ahora están ligadas al ciclo de vida del Fragment y se liberan al reciclar cada fila, como se describe a continuación.

| Historia | Clase | Antes | Después |
|---|---|---|---|
| HU03, HU11 | `PerformerAdapter`, `PerformerListFragment`, `CollectorAlbumPickerFragment` | Cada fila invocaba `Glide.with(view)`, que resuelve el ciclo de vida en cada llamada, y no se liberaba ningún recurso al reciclar la fila. | Se usa un único `RequestManager` obtenido con `Glide.with(this)` sobre el Fragment y compartido por el adapter. `onViewRecycled` invoca `requestManager.clear(imageView)`, que libera el bitmap y cancela la descarga de las filas que salen de pantalla, y evita que una imagen se muestre en una fila reciclada incorrecta. En HU03 el adapter se crea `by lazy` porque se conserva entre recreaciones de la vista y el Fragment debe estar adjunto para obtener el `RequestManager`. Se mantienen placeholder, imagen de error y `centerCrop`. |

### 3.3 Memoria (retención de vistas)

Cuando una fila se recicla, puede quedarse con referencias a datos que ya no muestra. Estas referencias ahora se limpian en `onViewRecycled`, como se muestra en la tabla.

| Historia | Clase | Antes | Después |
|---|---|---|---|
| HU06 | `CollectorDetailAdapter` | Los chips reciclados conservaban la referencia al favorito que mostraban. | `onViewRecycled` invoca `clearBoundFavorite()`, que asigna `boundFavorite = null`. Un chip reciclado no conserva referencias al elemento anterior ni puede abrir un artista incorrecto. Se desactiva `supportsChangeAnimations` en el `itemAnimator` de la tira para evitar que la animación de cambio deje visible el contenido previo. |

---

## 4. Robustez de la caché local

En esta sección se documenta el manejo de errores de la base de datos local en HU03. No es un cambio de desempeño, pero se realizó dentro del mismo trabajo y evita un cierre de la aplicación.

| Historia | Clase | Antes | Después |
|---|---|---|---|
| HU03 | `PerformerRepositoryImpl` | Una `SQLiteException` (disco lleno, base corrupta o el límite de 999 parámetros en `replaceAll`) se propagaba hasta `viewModelScope` y cerraba la aplicación. | Room se trata como caché y el backend como fuente de verdad. Si falla `hasCachedPerformers()` retorna `false`; si falla la lectura se trata como caché vacía y se consulta la red; si falla la escritura posterior al GET se muestra la respuesta del backend ordenada igual que la consulta del DAO (`name COLLATE NOCASE, id`, replicado con `asciiFolded`). Solo se captura `SQLiteException`, nunca `CancellationException`. |

---

## 5. Pruebas de regresión

En esta sección se resumen las pruebas que confirman que los cambios no alteraron el comportamiento de la aplicación. Para cada cambio se ejecutó `./gradlew spotlessCheck detekt lintDebug testDebugUnitTest`, sin fallos, y la suite instrumentada `connectedDebugAndroidTest` en emuladores con API 21 (Android 5.0) y API 37.

| Historia | Pruebas que cubren los cambios | API 21 | API 37 |
|---|---|---|---|
| HU01 | `AlbumDaoTest`, `AlbumListViewModelTest` (consulta de existencia y numeración), `AlbumListScreenTest` | Aprobado | Aprobado |
| HU03 | Pruebas de repositorio y ViewModel con `FakePerformerDao` (`readFailure`, `writeFailure`), `PerformerListScreenTest` | Aprobado | Aprobado |
| HU06 | `CollectorFavoritesStripTest`: conservación del desplazamiento y navegación al artista correcto | Aprobado | Aprobado |
| HU08 | `TrackCreateScreenTest`: entrada, borrado y validación de la duración | Aprobado | Aprobado |
| HU11 | `CollectorAlbumPickerViewModelTest` (7 pruebas nuevas), `CollectorAlbumPickerScreenTest` | Aprobado | Aprobado |
| Barra inferior | `BottomNavigationTest`: forma de la barra según rol y destino, y recreación de la Activity | Aprobado | Aprobado |

---

## 6. Conclusiones

Como definimos al inicio, la aplicación Vinilos debe funcionar en dispositivos con capacidades muy distintas, desde equipos de gama baja con Android 5.0 hasta teléfonos actuales. En ese contexto, el desempeño no depende solo de que una pantalla funcione, sino de cuánto trabajo hace la app para mostrarla y de si el hilo principal queda libre para responder al usuario. Por eso, en este sprint revisamos las cinco historias de las iteraciones 1 y 2 con foco en el uso de CPU, memoria e hilos.

La revisión mostró que la app hacía más trabajo del necesario en las operaciones que más se repiten:

- Consultas que cargaban una tabla completa para responder una pregunta de sí o no.
- Listas que se recalculaban o se copiaban cada vez que la pantalla las pedía.
- Objetos que se creaban en cada dibujo o en cada fila al desplazar.
- Imágenes que seguían en memoria y descargándose cuando ya no se veían.
- Conversión y filtrado de datos en el hilo principal, con un costo que crece con el tamaño de las listas porque el backend no pagina, y que puede llevar a congelamientos o a un ANR.

Para resolverlo aplicamos un mismo criterio en todos los cambios:

- Calcular una sola vez lo que solo cambia con un evento.
- No crear objetos en las rutas que se ejecutan con más frecuencia.
- Liberar los recursos que dejan de usarse.
- Dejar el hilo principal dedicado a la interfaz.

Como resultado, las cinco historias hacen menos trabajo en cada carga, búsqueda, dibujo y desplazamiento, sin cambios en la funcionalidad ni en la interfaz, lo que confirman las pruebas unitarias y Espresso en API 21 y API 37. El efecto de estos cambios sobre el consumo de CPU, memoria y fluidez en tres dispositivos físicos se analiza en el [Reporte de perfilamiento](Reporte-de-Perfilamiento).
