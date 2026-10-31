# Arquitectura

La aplicación móvil **Vinilos** utiliza el patrón arquitectónico **MVVM (Model-View-ViewModel)**, que permite separar las responsabilidades de la interfaz de usuario, la lógica de presentación y el acceso a los datos.

La aplicación está desarrollada en **Kotlin**, utiliza componentes de **Android Jetpack** y se comunica con la API REST externa **BackVynils**.

Los diagramas presentados corresponden al **Sprint 1**, que contempla las historias de usuario HU01 (consultar álbumes), HU02 (consultar detalle de un álbum), HU07 (crear álbum) y HU08 (asociar tracks a un álbum).

---

## 1. Arquitectura general

La arquitectura se organiza en tres capas principales:

- **View:** muestra la información y gestiona las interacciones del usuario mediante Activities y Fragments.
- **ViewModel:** administra el estado de las pantallas y expone los cambios mediante `LiveData`.
- **Model:** gestiona el acceso a los datos mediante repositorios, modelos y servicios de red.

La comunicación sigue el flujo **View → ViewModel → Model → API REST**, mientras que los resultados regresan a la interfaz mediante los estados observables.

Esta separación permite mantener la lógica de presentación independiente del acceso a datos, facilitando el mantenimiento, las pruebas y la incorporación de nuevas funcionalidades.

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/0d6c4ab8-f9f4-4863-afa2-934b1b5d5fd8"
    alt="Arquitectura general de Vinilos"
    width="760"
  />
</p>

<p align="center">
  <em>Figura 1. Arquitectura general de la aplicación móvil Vinilos.</em>
</p>

---

## 2. Diagrama de componentes


El diagrama presenta los principales componentes de la aplicación y las interacciones entre las capas del patrón MVVM.

Cada funcionalidad cuenta con una vista encargada de la interfaz (un Fragment, o un BottomSheet en el caso de agregar canciones) y un ViewModel que administra su estado. Los ViewModels acceden a los datos mediante AlbumRepository, que gestiona álbumes y canciones, y SessionRepository, que mantiene el rol del usuario. AlbumRepository combina una caché local en Room con AlbumServiceAdapter, que centraliza las solicitudes HTTP hacia BackVynils.

**Comunicación y decisiones de diseño**
- **View y ViewModel:** las vistas observan los cambios de estado mediante LiveData, evitando que los ViewModels dependan directamente de ellas. El detalle del álbum abre la hoja de agregar canción y recibe su resultado mediante FragmentResult.
- **ViewModel y Repository:** los repositorios centralizan el acceso a los datos y permiten reutilizar las operaciones entre diferentes funcionalidades.
- **Repository, caché y Service Adapter:** AlbumRepository consulta primero la caché local en Room y recurre a la red cuando hace falta. AlbumServiceAdapter concentra las peticiones HTTP y el procesamiento de respuestas JSON, evitando duplicar la lógica de comunicación.
- **API externa:** BackVynils se considera un sistema independiente, por lo que la aplicación solo necesita conocer los servicios que consume.
 
<p align="center">
  <img
    src="https://github.com/user-attachments/assets/7b0d576c-e92b-4ac0-b0b6-7189f404c2c4"
    alt="Diagrama de componentes de Vinilos"
    width="850"
  />
</p>

<p align="center">
  <em>Figura 2. Componentes y comunicación entre las capas MVVM.</em>
</p>

---

## 3. Diagrama de clases

El diagrama representa las clases principales de la aplicación, sus atributos y las relaciones entre ellas, manteniendo la separación de responsabilidades establecida por MVVM.

Incluye los Fragments, los ViewModels, los repositorios, el adaptador de servicio, los adaptadores de listas y los modelos de datos (Album y Track).

**Relaciones y decisiones de diseño**
- **Single Activity:** MainActivity aloja un NavHostFragment y utiliza Navigation Component para gestionar la navegación entre los Fragments. La creación de canciones se presenta como un BottomSheet que se abre desde el detalle del álbum y le devuelve el resultado mediante FragmentResult.
- **Un ViewModel por pantalla:** cada vista se relaciona con su propio ViewModel, que gestiona de forma independiente los datos, los estados de carga y los errores.
- **Encapsulación del estado:** cada ViewModel expone un único `uiState` (LiveData de una data class inmutable) y un flujo de eventos de un solo uso, de modo que las vistas observan los cambios sin modificar directamente los datos. Los repositorios devuelven DataResult, que distingue el éxito de los errores de red, HTTP o de formato (DataError), para que el ViewModel los traduzca a estados de la interfaz.
- **Repositorios:** AlbumRepository centraliza las operaciones de álbumes y de sus canciones, y combina una caché local en Room con el servicio de red. SessionRepository mantiene el rol del usuario (visitante o coleccionista).
- **Servicio de red compartido:** AlbumServiceAdapter concentra las peticiones HTTP y la conversión de JSON a modelos. Se apoya en un NetworkClient (Retrofit y OkHttp) del que existe una única instancia, gestionada por AppContainer.
- **Modelos de datos:** Album y Track representan las entidades de la aplicación. Un álbum contiene múltiples tracks, relación que también se conserva en la caché local.

Estas relaciones buscan reducir el acoplamiento entre clases y facilitar su mantenimiento y reutilización.
 


<p align="center">
  <img
    src="https://github.com/user-attachments/assets/f9a0db30-63cd-46c3-bf89-1105e02e1f15"
    alt="Diagrama de clases de Vinilos"
    width="950"
  />
</p>

<p align="center">
  <em>Figura 3. Clases principales, atributos y relaciones de la aplicación.</em>
</p>

---

## 4. Diagrama de paquetes

 El diagrama muestra la organización del código fuente dentro del proyecto Android, agrupando las clases de acuerdo con sus responsabilidades.

| Paquete | Responsabilidad |
|---|---|
| *(raíz)* | MainActivity (actividad única) y VinilosApplication (inicializa la app). |
| ui.albums | Fragments, BottomSheet, adaptadores de RecyclerView y vistas propias de las funcionalidades de álbumes y canciones. |
| ui.role | Pantallas de selección de rol. |
| ui.common | Componentes de interfaz reutilizables y contratos compartidos entre pantallas. |
| viewmodels | Gestión del estado de cada pantalla, validación y lógica de presentación. |
| repositories | Acceso y gestión de datos, combinando caché local y red, y gestión de la sesión. |
| network | Comunicación con la API REST y conversión entre JSON (DTO) y modelos. |
| database | Caché local con Room: base de datos, DAO y entidades. |
| models | Modelos de datos compartidos entre las capas, sin dependencias de Android. |
| di | Contenedor de dependencias (AppContainer) que construye repositorios, red y base de datos. |

**Dependencias y decisiones de diseño**
- **Organización por capas:** los paquetes mantienen la separación entre View (ui), ViewModel (viewmodels) y Model (repositories, network, database, models).
- **Dependencias hacia capas inferiores:** las dependencias siguen el flujo ui → viewmodels → repositories → network / database. El paquete di es el único que conoce las implementaciones concretas y las conecta. (ui.common) accede directamente a SessionRepository, y las fábricas de los ViewModels obtienen sus dependencias a través de VinilosApplication.
- **Modelos compartidos:** las clases del paquete models se utilizan en todas las capas para representar la información y no dependen de Android.
- **Aislamiento de dependencias externas:** los componentes de interfaz de Android Jetpack, Material Components y Glide se concentran en ui. Lifecycle (ViewModel y LiveData) se usa en viewmodels y repositories. Retrofit, OkHttp y Gson se concentran en network, y Room en database.
- **Extensibilidad:** nuevas funcionalidades pueden incorporarse agregando subpaquetes en ui y clases en los paquetes existentes, sin modificar la organización principal.

  

<p align="center">
  <img
    src=src="https://github.com/user-attachments/assets/3ab53b97-084e-404f-af73-a2398e8d1b97"
    alt="Diagrama de paquetes de Vinilos"
    width="950"
  />
</p>

<p align="center">
  <em>Figura 4. Organización de paquetes y dependencias de la aplicación.</em>
</p>