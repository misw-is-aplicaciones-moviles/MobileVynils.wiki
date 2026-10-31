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
 
<img width="1117" height="811" alt="diagramas_arquitectura_moviles-Diagrama de componentes drawio (1)" src="" />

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

Incluye los **Fragments, ViewModels, repositorios, adaptadores y modelos de datos** (`Album` y `Track`).

### Relaciones y decisiones de diseño

- **Single Activity:** `MainActivity` utiliza Navigation Component para gestionar la navegación entre los diferentes Fragments.
- **Un ViewModel por pantalla:** cada Fragment se relaciona con su propio ViewModel, permitiendo gestionar de forma independiente los datos, estados de carga y errores.
- **Encapsulación del estado:** los ViewModels exponen `LiveData` para que las vistas observen los cambios sin modificar directamente los datos.
- **Repositorios especializados:** `AlbumRepository` y `TrackRepository` separan las operaciones según el tipo de información.
- **Servicio de red compartido:** `NetworkServiceAdapter` se plantea como un singleton utilizado por los repositorios.
- **Modelos de datos:** `Album` y `Track` representan las entidades de la aplicación, manteniendo una relación en la que un álbum puede contener múltiples tracks.

Estas relaciones buscan reducir el acoplamiento entre clases y facilitar su mantenimiento y reutilización.

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/5fd53b0c-eef5-4718-9c97-c7dda0808c47"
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
| --- | --- |
| `ui` | Activities, Fragments e interfaz de usuario. |
| `ui.adapters` | Adaptadores para mostrar listas mediante RecyclerView. |
| `viewmodels` | Gestión del estado y lógica de presentación. |
| `repositories` | Acceso y gestión de datos. |
| `network` | Comunicación con la API REST. |
| `models` | Modelos de datos compartidos entre las capas. |

### Dependencias y decisiones de diseño

- **Organización por capas:** los paquetes mantienen la separación entre View, ViewModel y Model.
- **Dependencias unidireccionales:** los paquetes siguen el flujo `ui → viewmodels → repositories → network`, evitando dependencias circulares.
- **Modelos compartidos:** las clases del paquete `models` pueden utilizarse en las diferentes capas para representar la información.
- **Aislamiento de dependencias externas:** los componentes de Android Jetpack se utilizan en las capas de presentación, mientras que Volley se concentra en el paquete `network`.
- **Extensibilidad:** nuevas funcionalidades pueden incorporarse agregando clases a los paquetes existentes sin modificar la organización principal.

Esta estructura facilita la localización del código, el trabajo en equipo y la evolución de la aplicación en los siguientes sprints.

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/9d2abfd2-318a-41a4-aff0-d9be5a39a42d"
    alt="Diagrama de paquetes de Vinilos"
    width="950"
  />
</p>

<p align="center">
  <em>Figura 4. Organización de paquetes y dependencias de la aplicación.</em>
</p>