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
  