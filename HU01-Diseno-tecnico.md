# HU01 · Diseño técnico del catálogo de álbumes

[← Volver a HU01](HU01) · [Arquitectura](Arquitectura) · [Sprint 1](Sprint-1)

![tarea HU01-01](https://img.shields.io/badge/tarea-HU01--01-1f6feb) ![sprint 1](https://img.shields.io/badge/sprint-1-8250df) ![versión 2.1](https://img.shields.io/badge/versión-2.1-2da44e)

> Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan.

Este documento describe las **clases, los paquetes, el flujo de datos y los estados** de la pantalla de catálogo. Es la referencia para implementar las tareas HU01-02 (datos) y HU01-03 (interfaz) y para escribir sus pruebas.

La funcionalidad sigue la arquitectura acordada por el equipo: **Vistas XML con Fragments y ViewBinding, MVVM con `LiveData`, Repository con caché en Room, Service Adapter sobre Retrofit e inyección manual con `AppContainer`**, con `minSdk 21`. Las reglas generales están en [docs/02-arquitectura.md](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/develop/docs/02-arquitectura.md); la especificación visual, en los mockups v2 de Figma (pantallas *Visitante · Catálogo*, *HU01 · Catálogo* y *HU01 · Error al cargar*).

---

## 1. Alcance y dependencias

La historia se construye sobre las seis tareas transversales del Sprint 1, ya integradas en `develop`:

| Tarea | Qué aporta a HU01 |
|---|---|
| TR-01 · Proyecto y navegación | Destino `albumListFragment`, cabecera, hoja `PaperSheetLayout`, barra inferior y tokens del kit v2 |
| TR-02 · Capa de red | `NetworkClient` (Retrofit), `networkRequest { }`, `DataResult` y `DataError` |
| TR-03 · Room e inyección | `VinilosDatabase`, `AlbumEntity`, `AlbumDao` y `AppContainer` |
| TR-04 · Componentes compartidos | `VinylArtworkView`, cabecera con chip de rol y estados de carga, error y vacío |
| TR-05 · Entorno de pruebas | `MainDispatcherRule`, `getOrAwaitValue`, MockWebServer, fixtures JSON y Robots |
| TR-06 · Selector de rol | `SessionRepository.role`, `Event` y el patrón de fábrica de ViewModel |

Sobre esa base, HU01 aporta lo propio de la entidad álbum: la interfaz `VinilosApiService`, los DTO y mappers, `AlbumServiceAdapter`, `AlbumRepository` con su caché, el ViewModel, el Fragment, la fila del catálogo y el botón **"+"** de la barra inferior para el coleccionista.

---

## 2. Contrato con el backend

La pantalla consume `GET /albums`, que devuelve la lista completa de álbumes sin paginación. Cada álbum incluye `id`, `name`, `cover`, `releaseDate`, `description`, `genre`, `recordLabel` y las listas `tracks`, `performers` y `comments`.

### Reglas que asume el diseño

- **Semilla de referencia:** 4 álbumes (*Buscando América* y *Poeta del pueblo* de Rubén Blades Bellido de Luna; *A Night at the Opera* y *A Day at the Races* de Queen).
- **Artista:** la tarjeta muestra el primer intérprete en el orden en que llega; si `performers` está vacío, muestra "sin artista".
- **Año:** `releaseDate` llega en ISO 8601 en UTC, y el año se toma en UTC para que una fecha del 1 de enero no cambie de año con la zona horaria de Colombia.
- **Caché:** Room guarda solo los datos del álbum y el nombre del primer intérprete. Las canciones, los intérpretes y los comentarios son de HU02, que los consulta con `GET /albums/:id`.

---

## 3. Pantalla según el mockup

La pantalla debe quedar **igual o mejor que el mockup**. Las medidas se tomaron del archivo de Figma (pantalla de 390 x 844, 1 px = 1 dp).

| Elemento | Especificación del mockup | Implementación |
|---|---|---|
| Cabecera | Título "Catálogo" sobre fondo carbón y chip de rol a la derecha | `view_header.xml`, como en las demás pestañas |
| Hoja | Crema con textura de puntos y esquinas superiores de 28 dp | `PaperSheetLayout`, que recorta su contenido a las esquinas |
| Lista | Filas con 18 dp a cada lado y separador de 1 dp `#D2CFC7` | `RecyclerView` con `ListAdapter` y `MaterialDividerItemDecoration` |
| Fila | 136 dp de alto, toda tocable | `item_album_catalog.xml`, fila propia del catálogo |
| Número | "01", "02"… en Outfit 500 15/19 | Sigue el orden de la lista |
| Carátula | Portada de 96 dp con esquinas de 6 dp y sombra; disco de 90 dp asomando 46 dp a la derecha | `VinylArtworkView` con proporción y escala del disco configurables; portada cargada con Glide |
| Título | Montserrat 800 14/17, mayúsculas, hasta 2 líneas | Estilo `AlbumTitle` |
| Artista | Montserrat 600 10,5/13, mayúsculas, gris `#66645E` | Estilo `Overline` |
| Género y año | Outfit 400 12,5/16, gris, "Salsa · 1984" | Estilo `Caption` |
| Chevron | 16 dp al final de la fila, gris `#8A8780` | Ícono `ic_chevron_end` |
| Botón "+" | Solo coleccionista: círculo carbón de 56 dp en una joroba de la barra inferior | `FloatingActionButton` en la barra; la joroba aparece solo cuando el botón es visible |
| Error | Anillos punteados con alerta, "No se pudo cargar el catálogo", "Revisa tu conexión e inténtalo de nuevo." y "Reintentar" | `view_state_error.xml` mejorado para todas las pantallas |

### Decisiones de diseño

- **Fila propia del catálogo:** la fila del catálogo y la de los selectores de álbum (HU11, HU15) son distintas en el mockup, por lo que el catálogo tiene su propio layout y `item_album.xml` se conserva para los selectores.
- **Sombras en Android 5 a 8:** esas versiones solo dibujan la sombra de la elevación, sin color ni desplazamiento propios; se usa la elevación más cercana y se compara con capturas.
- **Pie de la lista:** un degradado de la hoja cubre las últimas filas sobre la barra, y la lista deja espacio para que la última fila no quede bajo el botón "+".

---

## 4. Diagrama de paquetes

El diagrama muestra en qué paquete vive cada clase de la historia y cómo dependen entre sí.

```mermaid
flowchart TB
  subgraph ui["ui/albums"]
    Frag["AlbumListFragment"]
    Adapter["AlbumAdapter · AlbumViewHolder · AlbumDiff"]
    Layouts["fragment_album_list.xml · item_album_catalog.xml"]
  end
  subgraph uicommon["ui/common"]
    Sheet["PaperSheetLayout · VinylArtworkView · view_header.xml · view_state_*.xml"]
    Host["PrimaryActionHost · BottomBarHumpEdgeTreatment"]
  end
  subgraph main["raíz"]
    Main["MainActivity · activity_main.xml (botón +)"]
  end
  subgraph vm["viewmodels"]
    VM["AlbumListViewModel · AlbumListUiState · AlbumListEvent · AlbumItem"]
    Ev["Event"]
  end
  subgraph repo["repositories"]
    Repo["AlbumRepository (interfaz)"]
    RepoImpl["AlbumRepositoryImpl (caché en Room)"]
    Session["SessionRepository"]
  end
  subgraph db["database (internal)"]
    Dao["AlbumDao"]
    Entity["AlbumEntity · AlbumEntityMappers"]
  end
  subgraph net["network"]
    SA["AlbumServiceAdapter (interfaz) · AlbumServiceAdapterImpl"]
    Api["VinilosApiService"]
    Dto["dto: AlbumDto · PerformerDto · TrackDto · CommentDto · AlbumMappers"]
  end
  subgraph models["models"]
    Model["Album · PerformerSummary · Track · Comment · Genre · DataError · DataResult"]
  end
  subgraph di["di"]
    Container["AppContainer"]
  end
  Frag --> VM
  Frag --> Adapter
  Frag --> Sheet
  Frag --> Host
  Main -.implementa.-> Host
  VM --> Repo
  VM --> Session
  VM --> Ev
  RepoImpl -.implementa.-> Repo
  RepoImpl --> SA
  RepoImpl --> Dao
  Dao --> Entity
  SA --> Api
  SA --> Dto
  Repo --> Model
  Container --> RepoImpl
  Container --> SA
  Container --> Dao
```

<p align="center">
  <em>Figura 1. Paquetes de HU01 y sus dependencias.</em>
</p>

### Dependencias y decisiones de diseño

- **Capas separadas:** `ui` no importa `network` ni `repositories`; `viewmodels` no depende de vistas ni de `Context`; `models` es Kotlin puro.
- **DTO dentro de `network`:** los DTO se convierten a modelos en el Service Adapter y no salen de su paquete.
- **Entidades dentro de `database`:** las entidades de Room son `internal` y se convierten a modelos en `database`, de modo que el repositorio solo trabaja con modelos.
- **Sin acceso directo al rol desde la Activity:** `MainActivity` no consulta `SessionRepository`; el botón "+" lo controla la pantalla activa.

---

## 5. Diagrama de clases

El diagrama representa las clases principales de la historia, sus atributos y las relaciones entre ellas.

```mermaid
classDiagram
  direction LR
  class AlbumListFragment {
    -bindingOrNull: FragmentAlbumListBinding?
    -viewModel: AlbumListViewModel
    -adapter: AlbumAdapter
    +onViewCreated(view, savedInstanceState)
    +onDestroyView()
    -render(state: AlbumListUiState)
    -handle(event: AlbumListEvent)
  }
  class PrimaryActionHost {
    <<interface>>
    +showPrimaryAction(contentDescription: Int, onClick: () -> Unit)
    +hidePrimaryAction()
  }
  class MainActivity
  class AlbumAdapter {
    <<ListAdapter>>
    -onAlbumClick: Function1#lt;Int, Unit#gt;
    +onCreateViewHolder(parent, viewType) AlbumViewHolder
    +onBindViewHolder(holder, position)
  }
  class AlbumListViewModel {
    -albumRepository: AlbumRepository
    -sessionRepository: SessionRepository
    +uiState: LiveData~AlbumListUiState~
    +events: LiveData~Event~AlbumListEvent~~
    +refresh()
    +onAlbumClicked(albumId: Int)
    +onCreateAlbumClicked()
    +Factory: ViewModelProvider.Factory
  }
  class AlbumListUiState {
    +albums: List~AlbumItem~
    +isLoading: Boolean
    +isRefreshing: Boolean
    +error: DataError?
    +canEdit: Boolean
    +isEmpty: Boolean
  }
  class AlbumItem {
    +id: Int
    +position: String
    +name: String
    +artistName: String?
    +genre: Genre
    +year: Int
    +coverUrl: String
  }
  class AlbumListEvent {
    <<sealed interface>>
    OpenDetail(albumId: Int)
    ShowRefreshError(error: DataError)
    ShowCreatePending
  }
  class AlbumRepository {
    <<interface>>
    +getAlbums(forceRefresh: Boolean) DataResult#lt;List#lt;Album#gt;, DataError#gt;
    +hasCachedAlbums() Boolean
  }
  class AlbumRepositoryImpl {
    -albumDao: AlbumDao
    -serviceAdapter: AlbumServiceAdapter
    -mutex: Mutex
  }
  class AlbumDao {
    <<interface>>
    +getAll() List~AlbumEntity~
    +replaceAll(albums: List~AlbumEntity~)
  }
  class AlbumEntity {
    +id: Int
    +name: String
    +cover: String
    +releaseDate: LocalDate
    +description: String
    +genre: String
    +recordLabel: String
    +performerName: String?
  }
  class AlbumServiceAdapter {
    <<interface>>
    +getAlbums() List~Album~
  }
  class AlbumServiceAdapterImpl {
    -apiProvider: Function0#lt;VinilosApiService#gt;
    -ioDispatcher: CoroutineDispatcher
    -defaultDispatcher: CoroutineDispatcher
  }
  class VinilosApiService {
    <<interface>>
    +getAlbums() List~AlbumDto~
  }
  class Album {
    +id: Int
    +name: String
    +coverUrl: String
    +releaseDate: LocalDate
    +description: String
    +genre: Genre
    +recordLabel: String
    +performerName: String?
    +tracks: List~Track~
    +performers: List~PerformerSummary~
    +comments: List~Comment~
  }
  class DataError {
    <<sealed interface>>
    Network
    Http(code: Int)
    Serialization
    Unknown(cause)
  }
  AlbumListFragment --> AlbumListViewModel
  AlbumListFragment --> AlbumAdapter
  AlbumListFragment ..> PrimaryActionHost
  MainActivity ..|> PrimaryActionHost
  AlbumListViewModel ..> AlbumListUiState
  AlbumListViewModel ..> AlbumListEvent
  AlbumListUiState *-- AlbumItem
  AlbumListViewModel --> AlbumRepository
  AlbumRepositoryImpl ..|> AlbumRepository
  AlbumRepositoryImpl --> AlbumDao
  AlbumRepositoryImpl --> AlbumServiceAdapter
  AlbumDao ..> AlbumEntity
  AlbumServiceAdapterImpl ..|> AlbumServiceAdapter
  AlbumServiceAdapterImpl --> VinilosApiService
  AlbumRepository ..> Album
  AlbumRepository ..> DataError
```

<p align="center">
  <em>Figura 2. Clases de HU01, atributos y relaciones.</em>
</p>

### Relaciones y decisiones de diseño

- **Modelo de presentación:** `AlbumItem` contiene lo que dibuja la tarjeta. El ViewModel calcula la posición ("01"), el artista y el año; el adaptador solo combina textos de recursos, así que el ViewModel no necesita `Context`.
- **Orden alfabético:** la lista sigue el orden del `AlbumDao` (por nombre, sin distinguir mayúsculas). La numeración sigue ese orden: *A Day at the Races*, *A Night at the Opera*, *Buscando América*, *Poeta del pueblo*.
- **Caché en Room:** `AlbumEntity` incorpora `performerName` y la base de datos pasa a la versión 2. Como la base es una copia del backend, se recrea ante el cambio de esquema en lugar de migrarse.
- **Permiso de edición en el estado:** `AlbumListUiState` incluye `canEdit`, derivado del rol de `SessionRepository` con `MediatorLiveData`. El Fragment muestra u oculta el botón "+" con ese valor a través de `PrimaryActionHost`, que implementa `MainActivity`. Así el mismo botón sirve en HU02 para agregar canciones.
- **Botón "+" provisional:** mientras HU07 no exista, tocarlo muestra un aviso con `Snackbar`.
- **Service Adapter como interfaz:** `AlbumServiceAdapter` es una interfaz y `AlbumServiceAdapterImpl` la implementa con Retrofit, para que las pruebas del repositorio usen un adaptador falso.
- **Red fuera del hilo principal:** `AlbumServiceAdapterImpl` recibe por constructor un proveedor del servicio y los dispatchers. El servicio se crea en segundo plano la primera vez que se usa, porque el cliente de red prepara su caché en disco.
- **Fábrica del ViewModel:** sigue el patrón de `RoleSelectViewModel.Factory` y obtiene los repositorios desde `AppContainer`.

---

## 6. Flujo de datos

La pantalla aplica la política **"mostrar lo guardado y revalidar"**:

- **Con datos en Room:** la lista aparece de inmediato, sin indicador de carga, y el ViewModel la actualiza una vez desde el backend en segundo plano.
- **Sin datos en Room:** se muestra el indicador de carga, se consulta el backend, se guarda el resultado y se muestra la lista.
- **Fallo con lista en pantalla:** la lista se conserva y aparece un aviso: "Sin conexión. Mostrando los datos guardados" o "No se pudo actualizar el catálogo".
- **Fallo sin lista:** se muestra el estado de error con "Reintentar".

```mermaid
sequenceDiagram
  autonumber
  actor U as Usuario
  participant F as AlbumListFragment
  participant VM as AlbumListViewModel
  participant R as AlbumRepositoryImpl
  participant D as AlbumDao (Room)
  participant A as AlbumServiceAdapter
  participant B as BackVynils
  U->>F: abre la pestaña Álbumes
  F->>VM: observe(uiState) con viewLifecycleOwner
  VM->>R: hasCachedAlbums()
  alt Room tiene álbumes (con caché)
    VM->>R: getAlbums(forceRefresh = false)
    R->>D: getAll()
    D-->>R: List<AlbumEntity>
    R-->>VM: Success(álbumes guardados)
    VM-->>F: uiState con la lista, sin indicador de carga
    VM->>R: getAlbums(forceRefresh = true) en segundo plano (isRefreshing)
    R->>A: getAlbums()
    A->>B: GET /albums
    alt 200 OK
      B-->>A: List<AlbumDto>
      A-->>R: List<Album> (mapeo en Dispatchers.Default)
      R->>D: replaceAll(entidades)
      R->>D: getAll()
      R-->>VM: Success(álbumes)
      VM-->>F: uiState con la lista nueva
    else refresco fallido
      A-->>R: IOException / HttpException / error del convertidor
      R-->>VM: Failure(DataError), Room intacto
      VM-->>F: conserva la lista y emite Event(ShowRefreshError) con el aviso
    end
  else Room vacío (sin caché)
    VM-->>F: uiState = isLoading
    VM->>R: getAlbums(forceRefresh = false)
    R->>D: getAll()
    D-->>R: lista vacía
    R->>A: getAlbums()
    A->>B: GET /albums
    alt 200 OK
      B-->>A: List<AlbumDto>
      A-->>R: List<Album>
      R->>D: replaceAll(entidades)
      R->>D: getAll()
      R-->>VM: Success(álbumes)
      VM-->>F: uiState con la lista (o vacío)
    else sin red, error HTTP o JSON inválido
      A-->>R: IOException / HttpException / error del convertidor
      R-->>VM: Failure(DataError)
      VM-->>F: uiState con error y "Reintentar"
    end
  end
  U->>F: toca "Reintentar" o desliza para refrescar
  F->>VM: refresh()
  VM->>R: getAlbums(forceRefresh = true)
  alt falla y ya había álbumes
    R-->>VM: Failure(DataError)
    VM-->>F: conserva la lista y emite Event(ShowRefreshError)
  else falla y no hay lista
    R-->>VM: Failure(DataError)
    VM-->>F: uiState con error y "Reintentar"
  end
  U->>F: toca una fila
  F->>VM: onAlbumClicked(id)
  VM-->>F: Event(OpenDetail(id))
  F->>F: findNavController().navigate(...)
```

<p align="center">
  <em>Figura 3. Secuencia de carga, revalidación, reintento y navegación al detalle.</em>
</p>

### Concurrencia

- **Hilo principal libre:** Retrofit ejecuta las peticiones fuera del hilo principal, Room también, y la conversión de DTO a modelos se hace en `Dispatchers.Default`.
- **Una petición a la vez:** un `Mutex` en el repositorio evita dos peticiones simultáneas al abrir y refrescar a la vez.
- **Rotación:** el ViewModel sobrevive al cambio de orientación y no vuelve a pedir datos, así que la lista conserva su posición.

---

## 7. Estados de la pantalla

| Estado | Cuándo ocurre | Qué muestra | Caso |
|---|---|---|---|
| Cargando | Primera carga sin datos guardados | Indicador de carga | CP-HU01-04 |
| Contenido | Hay álbumes | Lista numerada en orden alfabético | CP-HU01-01, 02, 03, 11, 12 |
| Vacío | El backend responde una lista vacía | "Aún no hay álbumes en el catálogo" | CP-HU01-05 |
| Error | Falla la carga y no hay lista | Ilustración, mensaje y "Reintentar" | CP-HU01-06, 07, 09 |
| Sin conexión con lista | Falla el refresco por red y hay datos guardados | Lista guardada y aviso "Sin conexión. Mostrando los datos guardados" | CP-HU01-08 |
| Error de refresco con lista | Falla el refresco por otra causa | Lista guardada y aviso "No se pudo actualizar el catálogo" | Prueba unitaria |
| Refrescando | El usuario desliza la lista hacia abajo | Indicador sobre la lista | CP-HU01-10 |
| Botón "+" | Rol coleccionista | Botón "+" en la joroba de la barra | CP-HU01-01, 02 |

Los avisos son eventos de una sola vez, por lo que no se repiten al rotar la pantalla. Los escenarios completos están en el [Inventario de pruebas](Inventario-de-Pruebas).

---

## 8. Pruebas derivadas del diseño

| Nivel | Prueba | Qué verifica | Tarea |
|---|---|---|---|
| Unitaria | `AlbumMappersTest` | Conversión de DTO a modelo, año en UTC, primer intérprete, intérpretes vacíos y género desconocido | HU01-04 |
| Unitaria | `AlbumEntityMappersTest` | Conversión entre modelo y entidad sin perder `performerName` | HU01-04 |
| Unitaria | `AlbumServiceAdapterTest` | Respuesta real de la semilla con MockWebServer, error 500 y JSON malformado | HU01-04 |
| Unitaria | `AlbumRepositoryImplTest` | Política de caché con un DAO falso en memoria: sin red cuando hay datos, revalidación, errores y orden | HU01-04 |
| Unitaria | `AlbumListViewModelTest` | Estados, revalidación, avisos, `canEdit` según el rol, navegación y posición "01" | HU01-04 |
| Instrumentada | `AlbumDaoTest` | `performerName` con valor y nulo; orden alfabético | HU01-04 |
| E2E | `HU01AlbumCatalogTest` | Casos CP-HU01 contra BackVynils con la semilla, en API 21 y API 37 | HU01-05 |
| API | Colección Postman `HU01` | `GET /albums` responde 200 con la forma esperada | HU01-06 |

Los casos que requieren respuestas controladas (carga lenta, lista vacía, error 500 y cambio de datos) se cubren con pruebas unitarias; las E2E usan el backend real. La evidencia visual se toma en API 21 y API 37 y se compara con los mockups.

---

## 9. Riesgos y decisiones abiertas

- **Dependencias nuevas:** Glide debe declararse en el módulo de la app, y deslizar para refrescar requiere `swiperefreshlayout`. Si el equipo no acepta esta última, CP-HU01-10 se cubre con "Reintentar".
- **Joroba de la barra:** es un dibujo propio; si no queda igual al mockup en API 21, la alternativa es un fondo vectorial para la barra del coleccionista.
- **Carátulas externas:** las URL de la semilla apuntan a sitios de terceros; si alguna falla, se muestra la carátula por defecto del kit sin afectar la fila.
- **Revalidación única:** el catálogo se actualiza una vez al abrirse; después solo "Reintentar" y deslizar consultan el backend. Revalidar al volver a la pestaña queda por decidir en HU01-03.

---

## Historial

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0 | 2026-10-21 | Primera versión para Compose, Hilt y Room |
| 2.0 | 2026-10-26 | Reescritura para Vistas XML y `LiveData` tras el reinicio del proyecto |
| 2.1 | 2026-10-28 | Caché en Room con revalidación, orden alfabético, fila del catálogo con las medidas del mockup, botón "+" controlado por `canEdit` y acceso a red fuera del hilo principal |
