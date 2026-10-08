# Backlog de producto

## Orden, estimación y sprint

| Orden | HU | Nombre | Bloque | Puntos | Sprint propuesto |
|---|---|---|---|---|---|
| 1 | HU01 | Consultar catálogo de álbumes | Álbumes (lectura) | 8 | Sprint 1 |
| 2 | HU02 | Consultar el detalle de un álbum | Álbumes (lectura) | 3 | Sprint 1 |
| 3 | HU07 | Crear un álbum | Álbumes (escritura) | 5 | Sprint 1 |
| 4 | HU08 | Asociar tracks con un álbum | Álbumes (escritura) | 3 | Sprint 1 |
| 5 | HU03 | Consultar el listado de artistas | Artistas | 5 | Sprint 2 |
| 6 | HU04 | Consultar el detalle de un artista | Artistas | 5 | Sprint 2 |
| 7 | HU05 | Consultar el listado de coleccionistas | Coleccionistas | 3 | Sprint 2 |
| 8 | HU06 | Consultar el detalle de un coleccionista | Coleccionistas | 5 | Sprint 2 |
| 9 | HU09 | Comentar un álbum | Extras | 5 | Sprint 3 |
| 10 | HU15 | Agregar un álbum a un artista | Extras | 3 | Sprint 3 |
| 11 | HU12 | Agregar músicos a una banda | Extras | 3 | Sprint 3 |
| 12 | HU10 | Agregar artistas favoritos | Extras | 3 | Sprint 3 |

| Sprint | Historias | Puntos | Acumulado de historias |
|---|---|---|---|
| Sprint 1 | HU01, HU02, HU07, HU08 | 19 | 4 |
| Sprint 2 | HU03, HU04, HU05, HU06 | 18 | 8 (MVP completo) |
| Sprint 3 | HU09, HU15, HU12, HU10 | 14 | 12 |
| **Total** | 12 historias | **51** | |

## Transversales del Sprint 1 (no son historias, se incluyen en HU01)

- [ ] Configurar Retrofit con kotlinx.serialization, cliente OkHttp y `BASE_URL` por variante.
- [ ] Configurar Room (`VinilosDatabase`) como fuente única de verdad y Hilt para la inyección.
- [ ] Navegación con `NavigationBar` de tres pestañas (Álbumes, Artistas, Coleccionistas) y rutas tipadas.
- [ ] Componentes compartidos: barra superior, tarjeta de lista, estados de carga, error y vacío.
- [ ] Estrategia de pruebas, inventario de casos de prueba y runner de pruebas E2E.

## HU01 · Consultar catálogo de álbumes

Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan.

**Estimación:** 8 puntos.

**Tareas**

- [ ] Diseño: pantalla de catálogo (grilla o lista de tarjetas con carátula, nombre y artista) con estados de carga, error, vacío y sin conexión.
- [ ] Implementación: `AlbumDto` y `VinilosApi.getAlbums()`; `AlbumServiceAdapter`.
- [ ] Implementación: `AlbumEntity`, `AlbumDao` y `AlbumRepository` (Room como caché, refresco desde la red).
- [ ] Implementación: `AlbumListViewModel` con `UiState` y acción de reintento; `AlbumListScreen` con `LazyColumn` y carátulas con Coil.
- [ ] Implementación: pestaña Álbumes en la barra inferior y ruta al detalle.
- [ ] Integración: PR a `develop` con revisión y squash and merge.
- [ ] Pruebas: unitarias de ViewModel, Repository y mappers; E2E de listado con red, sin red (caché) y con error; casos CP-HU01 en el inventario.

## HU02 · Consultar el detalle de un álbum

Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él.

**Estimación:** 3 puntos.

**Tareas**

- [ ] Diseño: pantalla de detalle con carátula, nombre, artista, fecha, género, sello, descripción, lista de tracks y comentarios.
- [ ] Implementación: `getAlbum(id)` en el Service Adapter y `observeAlbum(id)` en el Repository desde Room.
- [ ] Implementación: `AlbumDetailViewModel` y `AlbumDetailScreen`; navegación desde la tarjeta del catálogo; enlace del intérprete al detalle de artista.
- [ ] Integración: PR a `develop`.
- [ ] Pruebas: unitarias del ViewModel (álbum existente e inexistente); E2E de navegación catálogo → detalle; casos CP-HU02.

## HU07 · Crear un álbum

Como coleccionista quiero agregar un álbum al listado.

**Estimación:** 5 puntos.

**Tareas**

- [ ] Diseño: formulario de creación (botón "+" en el catálogo) con selector de fecha y listas desplegables de género y sello; estados de validación y envío.
- [ ] Implementación: `createAlbum` en API, Service Adapter y Repository (guardar la respuesta en Room).
- [ ] Implementación: `CreateAlbumViewModel` con validación por campo (obligatorios, enumeraciones, fecha) y `CreateAlbumScreen`.
- [ ] Implementación: visibilidad del botón solo en el rol coleccionista.
- [ ] Integración: PR a `develop`.
- [ ] Pruebas: unitarias de validaciones y del ViewModel; E2E de creación exitosa y de errores por campo; casos CP-HU07.

## HU08 · Asociar tracks con un álbum

Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo.


**Estimación:** 3 puntos.

**Tareas**

- [ ] Diseño: hoja inferior "Agregar track" desde el detalle del álbum con nombre y duración.
- [ ] Implementación: `addTrack` en API, Service Adapter y Repository; actualización del álbum en Room.
- [ ] Implementación: ViewModel y hoja de formulario con validación (obligatorios, formato de duración `mm:ss`).
- [ ] Integración: PR a `develop`.
- [ ] Pruebas: unitarias de validación y ViewModel; E2E de agregar track y verlo en la lista; casos CP-HU08.

## HU03 · Consultar el listado de artistas

Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan.

**Estimación:** 5 puntos.

**Tareas**

- [ ] Diseño: lista de artistas con filtro Músicos / Bandas / Todos y tarjetas con imagen, nombre y tipo.
- [ ] Implementación: `MusicianDto`, `BandDto`, endpoints y `ArtistServiceAdapter` que une ambas listas en el modelo `Artist` con su tipo.
- [ ] Implementación: `ArtistEntity` con tipo, DAO y `ArtistRepository` (dos llamadas, una caché).
- [ ] Implementación: `ArtistListViewModel` con filtro y `ArtistListScreen`; pestaña Artistas.
- [ ] Integración: PR a `develop`.
- [ ] Pruebas: unitarias de la unión de listas y del filtro; E2E de listado y filtro; casos CP-HU03.

## HU04 · Consultar el detalle de un artista

Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él.

**Estimación:** 5 puntos.

**Tareas**

- [ ] Diseño: detalle de músico (foto, descripción, fecha de nacimiento, álbumes) y de banda (igual, más integrantes); espacio para los botones de HU12, HU14 y HU15.
- [ ] Implementación: `getMusician(id)` y `getBand(id)` en API y Service Adapter; `observeArtist(id, type)` en el Repository.
- [ ] Implementación: `ArtistDetailViewModel` y `ArtistDetailScreen` con ruta que lleva id y tipo; navegación desde la lista y desde el detalle de álbum.
- [ ] Integración: PR a `develop`.
- [ ] Pruebas: unitarias del ViewModel por tipo; E2E de detalle de músico y de banda; casos CP-HU04.

## HU05 · Consultar el listado de coleccionistas

Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese.

**Estimación:** 3 puntos.

**Tareas**

- [ ] Diseño: lista de coleccionistas con avatar de iniciales, nombre y correo.
- [ ] Implementación: `CollectorDto`, endpoint, `CollectorServiceAdapter`, `CollectorEntity`, DAO y `CollectorRepository`.
- [ ] Implementación: `CollectorListViewModel` y `CollectorListScreen`; pestaña Coleccionistas.
- [ ] Integración: PR a `develop`.
- [ ] Pruebas: unitarias del ViewModel y mappers; E2E de listado; casos CP-HU05.

## HU06 · Consultar el detalle de un coleccionista

Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales.

**Estimación:** 5 puntos.

**Tareas**

- [ ] Diseño: detalle con datos de contacto, sección de artistas favoritos y sección de álbumes con precio y estado ("Disponible / No disponible"); espacio para los botones de HU10 y HU11.
- [ ] Implementación: `getCollector(id)` y `getCollectorAlbums(id)` en API y Service Adapter; `CollectorAlbumDto`; Repository que combina ambas respuestas.
- [ ] Implementación: `CollectorDetailViewModel` y `CollectorDetailScreen`; navegación desde la lista.
- [ ] Integración: PR a `develop`.
- [ ] Pruebas: unitarias de la combinación de respuestas; E2E de detalle con favoritos y álbumes; casos CP-HU06.

## HU09 · Comentar un álbum

Como coleccionista quiero comentar un álbum para dar a conocer mi opinión.


**Estimación:** 5 puntos.

**Tareas**

- [ ] Verificar en Postman la respuesta del endpoint y si el comentario trae el autor.
- [ ] Diseño: hoja inferior "Comentar" desde el detalle del álbum con coleccionista, estrellas (0 a 5) y texto.
- [ ] Implementación: `addComment` en API, Service Adapter y Repository; refresco del álbum en Room.
- [ ] Implementación: ViewModel con validación (rating en rango, texto obligatorio, coleccionista elegido) y hoja de comentario; componente de estrellas accesible.
- [ ] Integración: PR a `develop`.
- [ ] Pruebas: unitarias de validación; E2E de comentar y ver el comentario en el detalle; casos CP-HU09.

## HU15 · Agregar un álbum a un artista

Como coleccionista quiero agregar un álbum a un artista para actualizar su información.

**Estimación:** 3 puntos.

**Tareas**

- [ ] Diseño: botón "Agregar álbum" en el detalle del artista que abre el selector de álbumes (catálogo de HU01 en modo "elegir").
- [ ] Implementación: componente genérico de selector reutilizable (lista existente en modo selección) para HU10, HU11, HU12, HU14 y HU15.
- [ ] Implementación: `addAlbumToArtist(type, artistId, albumId)` en API, Service Adapter y Repository; refresco del artista.
- [ ] Integración: PR a `develop`.
- [ ] Pruebas: unitarias del ViewModel por tipo; E2E de asociar un álbum y verlo en el detalle; casos CP-HU15.

## HU12 · Agregar músicos a una banda

Como coleccionista quiero agregar músicos a una banda para actualizar su información.

**Estimación:** 3 puntos.

**Tareas**

- [ ] Diseño: botón "Agregar integrante" en el detalle de banda que abre el selector de músicos (lista de artistas filtrada a músicos).
- [ ] Implementación: `addMusicianToBand(bandId, musicianId)` en API, Service Adapter y Repository; refresco de la banda y del músico.
- [ ] Implementación: aviso en la UI cuando el músico ya pertenece a otra banda.
- [ ] Integración: PR a `develop`.
- [ ] Pruebas: unitarias del ViewModel; E2E de agregar integrante; casos CP-HU12.

## HU10 · Agregar artistas favoritos

Como coleccionista quiero agregar mis artistas favoritos para que los demás usuarios conozcan mis gustos musicales.

**Estimación:** 3 puntos.

**Tareas**

- [ ] Verificar en Postman el comportamiento al repetir un favorito.
- [ ] Diseño: botón "Agregar favorito" en el detalle del coleccionista que abre el selector de artistas.
- [ ] Implementación: `addFavoritePerformer(collectorId, type, artistId)` en API, Service Adapter y Repository; refresco de favoritos.
- [ ] Integración: PR a `develop`.
- [ ] Pruebas: unitarias del ViewModel; E2E de agregar favorito y verlo en el detalle; casos CP-HU10.

## Backlog alterno (historias opcionales)

HU13, HU14 y HU11 quedan fuera del compromiso de los sprints. Se toman solo si el Sprint 3 avanza según lo planeado, en este orden, y se mueven al tablero como issues cuando el equipo lo decida. HU14 depende de HU13 (o de que existan premios en el backend) y HU11 requiere acordar con el profesor la interpretación de vender o intercambiar.

| Orden | HU | Nombre | Bloque | Puntos |
|---|---|---|---|---|
| A1 | HU13 | Crear premios | Opcional | 3 |
| A2 | HU14 | Agregar un premio a un artista | Opcional | 5 |
| A3 | HU11 | Agregar álbum a coleccionista | Opcional | 5 |
| **Total** | 3 historias | | | **13** |

### HU13 · Crear premios

Como coleccionista quiero crear nuevos premios para poder asociarlos a los artistas.

**Estimación:** 3 puntos.

**Tareas**

- [ ] Diseño: formulario "Nuevo premio" de tres campos (estructura de HU07), accesible desde el selector de premios.
- [ ] Implementación: `PrizeDto`, `getPrizes()` y `createPrize()` en API y `PrizeServiceAdapter`; `PrizeRepository` (sin caché local o con caché simple).
- [ ] Implementación: `CreatePrizeViewModel` con validación y pantalla de formulario.
- [ ] Integración: PR a `develop`.
- [ ] Pruebas: unitarias de validación; E2E de crear premio y verlo en el selector; casos CP-HU13.

### HU14 · Agregar un premio a un artista

Como coleccionista quiero agregar un premio a un artista para actualizar su información.

**Estimación:** 5 puntos.

**Tareas**

- [ ] Diseño: botón "Agregar premio" en el detalle del artista, selector de premios (lista de `GET /prizes`) con acceso a "Nuevo premio", y hoja inferior para la fecha de premiación opcional.
- [ ] Implementación: `addPrizeToArtist(prizeId, type, artistId, premiationDate?)` en API, Service Adapter y Repository; refresco del artista.
- [ ] Implementación: ViewModel y flujo selector → fecha → confirmación.
- [ ] Integración: PR a `develop`.
- [ ] Pruebas: unitarias del ViewModel con y sin fecha; E2E de asociar premio; casos CP-HU14.

### HU11 · Agregar álbum a coleccionista

Como coleccionista quiero agregar un álbum para poder venderlo o intercambiarlo.

**Estimación:** 5 puntos.

**Tareas**

- [ ] Diseño: botón "Agregar álbum" en el detalle del coleccionista, selector de álbumes y formulario corto de precio y estado; edición de precio y estado desde la lista.
- [ ] Implementación: `addCollectorAlbum` y `updateCollectorAlbum` en API, Service Adapter y Repository; refresco de los álbumes del coleccionista.
- [ ] Implementación: ViewModel con validación (precio numérico positivo, estado) y pantallas.
- [ ] Integración: PR a `develop`.
- [ ] Pruebas: unitarias de validación y del ViewModel; E2E de agregar y editar un álbum del coleccionista; casos CP-HU11.
