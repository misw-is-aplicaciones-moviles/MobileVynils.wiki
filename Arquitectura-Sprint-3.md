# Arquitectura: Sprint 3

La aplicación móvil **Vinilos** utiliza el patrón arquitectónico **MVVM (Model-View-ViewModel)**, complementado con los patrones **Repository** y **Service Adapter**, que permiten separar las responsabilidades de la interfaz de usuario, la lógica de presentación y el acceso a los datos.

La aplicación está desarrollada en **Kotlin**, es compatible con dispositivos desde **Android 5.0 (API 21)**, utiliza componentes de **Android Jetpack** (ViewModel, LiveData, Navigation y Room) y se comunica con la API REST externa **BackVynils** mediante **Retrofit** y **OkHttp**.

Los diagramas presentados corresponden al **Sprint 3**, que es el cierre del proyecto y contempla la arquitectura completa de la aplicación con las 15 historias de usuario del backlog: las ocho del MVP, HU01 (consultar catálogo de álbumes), HU02 (consultar el detalle de un álbum), HU03 (consultar el listado de artistas), HU04 (consultar el detalle de un artista), HU05 (consultar el listado de coleccionistas), HU06 (consultar el detalle de un coleccionista), HU07 (crear un álbum) y HU08 (asociar tracks con un álbum), y las historias adicionales HU09 (comentar un álbum), HU10 (agregar artistas favoritos a un coleccionista), HU11 (agregar un álbum a un coleccionista), HU12 (agregar músicos a una banda), HU13 (crear premios), HU14 (agregar un premio a un artista) y HU15 (agregar un álbum a un artista).

---

## 1. Arquitectura general

La arquitectura se organiza en tres capas principales:

- **View:** muestra la información y gestiona las interacciones del usuario mediante una única Activity (`MainActivity`), Fragments y hojas inferiores (*bottom sheets*) con ViewBinding. La navegación entre pantallas se realiza con Navigation Component.
- **ViewModel:** administra el estado de cada pantalla y lo expone mediante `LiveData`, junto con eventos de una sola vez para la navegación y los mensajes de confirmación. Las operaciones asíncronas se ejecutan con corrutinas de Kotlin en `viewModelScope`.
- **Model:** gestiona el acceso a los datos mediante repositorios, que son el único punto de acceso a la información. Cada repositorio usa un **Service Adapter** para consumir la API REST de BackVynils y una base de datos local **Room** como caché, lo que reduce las peticiones de red y acelera la carga de las pantallas.

La comunicación sigue el flujo **View → ViewModel → Repository → Service Adapter / Room → API REST**, mientras que los resultados regresan a la interfaz mediante los estados observables. Las dependencias se crean en un contenedor único (`AppContainer`) al iniciar la aplicación, y ninguna capa depende de las capas superiores.

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/d1ec05d8-3dc6-4d9f-a50a-2e586ba16fe7"
    alt="Arquitectura general de Vinilos"
    width="760"
  />
</p>
<p align="center">
  <em>Figura 1. Arquitectura general de la aplicación móvil Vinilos.</em>
</p>
  
## 2. Diagrama de componentes

El diagrama presenta los principales componentes de MobileVynils y sus interacciones, organizados en tres capas: **View, ViewModel y Model**, siguiendo el patrón MVVM.

Conserva los componentes de los sprints anteriores e incorpora los flujos del Sprint 3: comentar un álbum (HU09), agregar un álbum a un artista (HU15), agregar músicos a una banda (HU12) y agregar artistas favoritos a un coleccionista (HU10).

### Comunicación y decisiones de diseño

- **View y ViewModel:** `MainActivity` contiene el `NavHostFragment` y la navegación inferior. Los Fragments y las hojas inferiores reciben las acciones del usuario y observan el estado y los eventos publicados por sus ViewModels. Las vistas delegan la lógica de las operaciones al ViewModel.

- **ViewModel y Repository:** los ViewModels coordinan las consultas y operaciones de escritura mediante los repositorios de álbumes, artistas, coleccionistas y premios. El repositorio de sesión mantiene el rol seleccionado y permite determinar las acciones disponibles.

- **Repository, caché y Service Adapter:** los repositorios coordinan el acceso a los datos locales y remotos y gestionan los errores. Room almacena el catálogo de álbumes, canciones, artistas, coleccionistas y autores de comentarios. Los Service Adapters encapsulan las llamadas de red y convierten los DTO en modelos de dominio. Las escrituras actualizan o invalidan los datos relacionados; por ejemplo, asociar un álbum a un artista invalida el catálogo de álbumes.

- **Configuración de dependencias:** `VinilosApplication` crea `AppContainer`, que construye y comparte los repositorios, la base de datos y el cliente de red. Las fábricas proporcionan las dependencias necesarias a cada ViewModel.

- **API externa:** BackVynils se representa como un sistema independiente. Los Service Adapters acceden a sus endpoints mediante `VinilosApiService` y un cliente compartido basado en Retrofit y OkHttp, utilizando HTTP y JSON.

<p align="center">
<img  width="1300" alt="diagrama-componentes-sprint3" src="https://github.com/user-attachments/assets/ee8c2473-97f6-4205-953d-46e3230703f5" />
</p>


*Figura 2. Componentes y comunicación entre las capas MVVM. Los componentes incorporados en el Sprint 3 se distinguen con un borde verde oscuro.*


## 3. Diagrama de clases

El diagrama representa las clases principales de la aplicación, sus atributos y las relaciones entre ellas, con la separación de responsabilidades de MVVM.

Conserva las clases de los sprints anteriores e incorpora las del Sprint 3: comentar un álbum (HU09), agregar un álbum a un artista (HU15), agregar músicos a una banda (HU12) y agregar artistas favoritos a un coleccionista (HU10).

### Relaciones y decisiones de diseño

- **Single Activity:** `MainActivity` aloja un `NavHostFragment` y la navegación entre Fragments y hojas inferiores la resuelve Navigation Component. `MainActivity` realiza `PrimaryActionHost`, el contrato con el que la pantalla visible muestra u oculta la acción principal.

- **Un ViewModel por pantalla:** cada Fragment u hoja inferior observa el `LiveData` de su ViewModel (`uiState` y, cuando hay navegación o confirmación, `events`) y compone su `ListAdapter`. El Sprint 3 agrega `CommentCreateViewModel`, `PerformerAlbumPickerViewModel`, `BandMemberPickerViewModel` y `CollectorFavoritePickerViewModel`. `AlbumDetailFragment` abre `CommentCreateBottomSheet` (HU09) y, al publicar, `AlbumDetailViewModel` incorpora el comentario con `onCommentCreated`. `PerformerDetailFragment` abre `PerformerAlbumPickerFragment` (HU15) y `BandMemberPickerFragment` (HU12). `CollectorDetailFragment` abre `CollectorFavoritePickerFragment` (HU10). `PrizeDateBottomSheet` comparte `PrizePickerViewModel` con `PrizePickerFragment`.

- **Repositorios:** los ViewModels dependen de la interfaz del repositorio. `AlbumRepository` publica el comentario (`addComment`), marca el catálogo para revalidarlo (`invalidateCatalog`) y entrega los álbumes con sus relaciones cuando se va a asociar uno (`getAlbumsForAssociation`, `getAlbumForAssociation`). `PerformerRepository` asocia el álbum al artista (`addAlbum`) y agrega el integrante a la banda (`addMusicianToBand`); la regla de una sola banda se aplica en la aplicación antes de esa llamada. `CollectorRepository` agrega el favorito (`addFavorite`) y resuelve quién escribió cada comentario (`getCommentAuthors`). `CommentCreateViewModel` usa `AlbumRepository` y `CollectorRepository`. Los selectores de álbum, de integrante y de favorito leen además `SessionRepository` para conocer el rol. `PrizeRepository` atiende premios solo a través de `PrizeServiceAdapter`.

- **Caché y Service Adapter:** cada implementación de repositorio habla con la red por su Service Adapter y guarda en Room lo que la pantalla puede mostrar sin esperar al backend. `AlbumRepositoryImpl` usa `AlbumDao`, `TrackDao` y `CommentAuthorDao`. `CollectorRepositoryImpl` usa `CollectorDao` y el mismo `CommentAuthorDao`. El detalle del álbum no trae el autor del comentario: `CommentAuthorEntity` (tabla `comment_authors`) lo guarda a partir de `GET /collectors` o de la respuesta al publicar. `PerformerRepositoryImpl` cachea el listado de artistas y lee el detalle en el backend.

- **API:** `VinilosApiService` declara los endpoints de premios, álbumes, artistas y coleccionistas, y extiende `PerformerAlbumApi` y `CollectorFavoriteApi`. `PerformerAlbumApi` asocia un álbum a un músico o a una banda. `CollectorFavoriteApi` agrega el favorito con el cuerpo vacío: un 2xx confirma la asociación. El comentario se publica con `POST albums/{id}/comments` y el integrante con `POST bands/{bandId}/musicians/{musicianId}`. `NetworkClient` construye Retrofit y OkHttp con la URL de `BuildConfig` y la caché HTTP. BackVynils queda fuera de la aplicación.

- **Modelos de datos:** `Comment` incluye `author` (`CommentAuthor`, con `collectorId` y `name`). `NewComment` es el borrador de `addComment` (`description`, `rating` y `collectorId`). Se mantienen los modelos de álbumes, artistas, premios y coleccionistas de los sprints anteriores, incluidos `Album`, `Track`, `Performer`, `PerformerDetail`, `Prize`, `Collector` y `CollectorAlbum`. Los repositorios devuelven `DataResult` y describen el fallo con `DataError`.

<img width="1300" alt="clases-sprint-3" src="https://github.com/user-attachments/assets/11d47f03-21b9-477b-89ec-afdd2ef2fc52" />


*Figura 3. Clases principales, atributos y relaciones de la aplicación. Las clases incorporadas en el Sprint 3 llevan la marca «nuevo» y la historia que las introduce.*

## 4. Diagrama de paquetes

El diagrama muestra la organización del código fuente en `co.edu.uniandes.vinilos` y las dependencias entre paquetes, medidas en los `import` de `develop`.

Conserva los paquetes de los sprints anteriores. El Sprint 3 no crea paquetes: incorpora sus clases en los existentes.

| Paquete | Responsabilidad | Incorporado en el Sprint 3 |
|---|---|---|
| *(raíz)* | `MainActivity` (actividad única) y `VinilosApplication`, que crea `AppContainer`. | — |
| `ui.common` | Componentes de interfaz reutilizables y contratos compartidos entre pantallas. | `InitialsAvatarDrawable` (HU09) |
| `ui.albums` | Fragments, hojas inferiores y adaptadores de álbumes y canciones. | `CommentCreateBottomSheet` y `AlbumSheets` (HU09) |
| `ui.artists` | Pantallas de artistas y premios. | `PerformerAlbumPickerFragment` (HU15) y `BandMemberPickerFragment` (HU12) |
| `ui.collectors` | Pantallas de coleccionistas. | `CollectorFavoritePickerFragment` (HU10) |
| `ui.role` | Selección de rol. | — |
| `viewmodels` | Estado de cada pantalla (`UiState`), eventos de una sola vez (`Event`), validadores y contratos. | ViewModel, `UiState` y `Event` de `CommentCreate` (HU09), `PerformerAlbumPicker` (HU15), `BandMemberPicker` (HU12) y `CollectorFavoritePicker` (HU10) |
| `repositories` | Acceso a los datos con caché local y red, y sesión del rol. | `addComment` y `getCommentAuthors` (HU09); `addAlbum`, `invalidateCatalog` y `getAlbumsForAssociation` (HU15); `addMusicianToBand` (HU12); `addFavorite` (HU10) |
| `network` y `network.dto` | Service Adapters, `VinilosApiService`, cliente HTTP y conversión entre DTO y modelos. | `CollectorDirectory` y `NewCommentRequest` (HU09); `PerformerAlbumApi` y `AlbumAssociationMappers` (HU15); `CollectorFavoriteApi` (HU10) |
| `database`, `database.dao` y `database.entities` | Caché local con Room: base de datos, migraciones, DAO y entidades. | Versión 5 con `CommentAuthorDao` y `CommentAuthorEntity` (HU09) |
| `models` | Modelos compartidos entre las capas, sin dependencias de Android. | `CommentAuthor` y `NewComment` (HU09) |
| `di` | `AppContainer`, que construye la red, la base de datos y los repositorios. | — |

### Dependencias y decisiones de diseño

- **Organización por capas:** los paquetes mantienen la separación entre View (`ui`), ViewModel (`viewmodels`) y Model (`repositories`, `network`, `database` y `models`) de las figuras 1 a 3.
- **Dependencias hacia capas inferiores:** las dependencias siguen el flujo `ui → viewmodels → repositories → network / database`. `models` lo usan todas las capas. Ningún paquete de Model importa `viewmodels` ni `ui`.
- **Composición en un solo paquete:** `di` es el único que construye las implementaciones de red, base de datos y repositorios. La raíz lo crea al iniciar la aplicación, y las fábricas de los ViewModels lo leen desde `VinilosApplication`.
- **Dependencias que se saltan una capa:** `PendingTabFragment` (`ui.common`) lee `SessionRepository` desde el Sprint 2, y `CollectorFavoritePickerUiState` (HU10) usa `nocaseKey` de `database` para ordenar los artistas igual que Room. Ninguna invierte el sentido de las dependencias.
- **Librerías externas:** `ui` usa androidx, Material Components y Glide; `viewmodels` y `repositories`, `androidx.lifecycle` y corrutinas; `network`, Retrofit, OkHttp y Gson; `database` y `di`, Room.

<p align="center">
<img width="1300" alt="Diagrama de paquetes del Sprint 3" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/arquitectura-sprint-3/diagrama-paquetes-sprint-3.png" />
</p>

*Figura 4. Organización de paquetes y dependencias de la aplicación. Las clases incorporadas en el Sprint 3 se muestran en verde oscuro, con la historia que las introduce.*
