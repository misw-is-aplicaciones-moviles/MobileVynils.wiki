# Arquitectura: Sprint 2

La aplicación móvil **Vinilos** utiliza el patrón arquitectónico **MVVM (Model-View-ViewModel)**, que permite separar las responsabilidades de la interfaz de usuario, la lógica de presentación y el acceso a los datos.

La aplicación está desarrollada en **Kotlin**, utiliza componentes de **Android Jetpack** y se comunica con la API REST externa **BackVynils**.

Los diagramas presentados corresponden al **Sprint 2**, que contempla las historias de usuario HU03 (consultar el listado de artistas), HU04 (consultar el detalle de un artista), HU05 (consultar el listado de coleccionistas), HU06 (consultar el detalle de un coleccionista), HU13 (crear premios), HU14 (agregar un premio a un artista) y HU11 (agregar un álbum a un coleccionista).

---

## 1. Arquitectura general

La arquitectura se organiza en tres capas principales:

- **View:** muestra la información y gestiona las interacciones del usuario mediante Activities y Fragments.
- **ViewModel:** administra el estado de las pantallas y expone los cambios mediante `LiveData`.
- **Model:** gestiona el acceso a los datos mediante repositorios, modelos y servicios de red.

La comunicación sigue el flujo **View → ViewModel → Model → API REST**, mientras que los resultados regresan a la interfaz mediante los estados observables.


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

_Por completar: vistas, ViewModels, repositorios y Service Adapters de artistas y coleccionistas, y su relación con los componentes del Sprint 1._

**Comunicación y decisiones de diseño**
- **View y ViewModel:** _Por completar._
- **ViewModel y Repository:** _Por completar._
- **Repository, caché y Service Adapter:** _Por completar._
- **API externa:** BackVynils se considera un sistema independiente, por lo que la aplicación solo necesita conocer los servicios que consume.

<p align="center">

<img width="1220" height="720" alt="image" src="https://github.com/user-attachments/assets/4b63068a-c6cf-4a04-92b1-9fdf16e22cdc" />

  <em>Figura 2. Componentes y comunicación entre las capas MVVM.</em>
</p>

---

## 3. Diagrama de clases

El diagrama representa las clases principales de la aplicación, sus atributos y las relaciones entre ellas, manteniendo la separación de responsabilidades establecida por MVVM.

_Por completar: Fragments, ViewModels, repositorios, adaptadores y modelos de datos que agrega el Sprint 2 (artista, músico, banda, coleccionista)._

**Relaciones y decisiones de diseño**
- **Single Activity:** MainActivity aloja un NavHostFragment y utiliza Navigation Component para gestionar la navegación entre los Fragments.
- **Un ViewModel por pantalla:** cada vista se relaciona con su propio ViewModel, que gestiona de forma independiente los datos, los estados de carga y los errores.
- **Repositorios:** _Por completar._
- **Modelos de datos:** _Por completar._



<p align="center">
<img width="1220" height="720" alt="image" src="https://github.com/user-attachments/assets/ee03e58f-2ecc-4671-9347-e1dd1316dec2" />
  <em>Figura 3. Clases principales, atributos y relaciones de la aplicación.</em>
</p>

---

## 4. Diagrama de paquetes

El diagrama muestra la organización del código fuente dentro del proyecto Android, agrupando las clases de acuerdo con sus responsabilidades.

| Paquete | Responsabilidad |
|---|---|
| *(raíz)* | MainActivity (actividad única) y VinilosApplication (inicializa la app). |
| ui.albums | Fragments, BottomSheet, adaptadores de RecyclerView y vistas propias de las funcionalidades de álbumes y canciones. |
| _Por completar_ | _Paquetes de interfaz de artistas y coleccionistas._ |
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
- **Dependencias hacia capas inferiores:** las dependencias siguen el flujo ui → viewmodels → repositories → network / database.
- _Por completar: cambios del Sprint 2._


<p align="center">
<img width="1220" height="720" alt="image" src="https://github.com/user-attachments/assets/cc19c577-a8f5-41aa-ad2a-8a6a5f2d92cc" />

  <em>Figura 4. Organización de paquetes y dependencias de la aplicación.</em>
</p>
