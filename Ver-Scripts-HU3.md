# Scripts de pruebas automatizadas: HU03

Esta página contiene los scripts de pruebas automatizadas implementados para la historia de usuario **HU03: Consultar el listado de artistas** de la aplicación Android MobileVynils.

Los archivos se encuentran en el repositorio del proyecto e incluyen pruebas E2E de la interfaz, pruebas instrumentadas de Room, pruebas unitarias de la lógica y pruebas del contrato de la API.

## Scripts implementados

| Tipo de prueba | Script | Casos asociados |
|---|---|---|
| E2E con Espresso | [PerformerListScreenTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/androidTest/java/co/edu/uniandes/vinilos/ui/PerformerListScreenTest.kt) | CP-HU03-01 a CP-HU03-11 |
| Page Object de la lista | [PerformerListRobot.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/androidTest/java/co/edu/uniandes/vinilos/robots/PerformerListRobot.kt) | Usado por la prueba E2E |
| Datos de prueba en el backend | [BackendPerformers.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/androidTest/java/co/edu/uniandes/vinilos/testing/BackendPerformers.kt) | Crea y borra los músicos, bandas y álbumes de cada prueba |
| Instrumentada de Room | [PerformerDaoTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/androidTest/java/co/edu/uniandes/vinilos/database/PerformerDaoTest.kt) | CP-HU03-20 |
| Instrumentada de la migración | [VinilosMigrationTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/androidTest/java/co/edu/uniandes/vinilos/database/VinilosMigrationTest.kt) | CP-HU03-25 |
| Unitaria del ViewModel | [PerformerListViewModelTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/test/java/co/edu/uniandes/vinilos/viewmodels/PerformerListViewModelTest.kt) | CP-HU03-03, 09, 12 a 16, 19 y 22 |
| Unitaria del Repository | [PerformerRepositoryImplTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/test/java/co/edu/uniandes/vinilos/repositories/PerformerRepositoryImplTest.kt) | CP-HU03-13, 14, 16, 17 y 20 |
| Unitaria de los mappers | [PerformerMappersTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/test/java/co/edu/uniandes/vinilos/network/dto/PerformerMappersTest.kt) | CP-HU03-18, 21 y 23 |
| API con JUnit, Retrofit y MockWebServer | [PerformerServiceAdapterTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/test/java/co/edu/uniandes/vinilos/network/PerformerServiceAdapterTest.kt) | CP-HU03-13, 17, 18, 23 y 24 |

Los enlaces permiten acceder directamente al código fuente de la versión revisada (`develop`, commit `61535e6`). La relación completa entre casos y métodos está en el [inventario de pruebas](Inventario-de-Pruebas-Sprint-2) y en `docs/06-pruebas.md` del repositorio.

**El corte de conexión se provoca con `BackendFirewall`** (CP-HU03-08 y CP-HU03-09). No se detiene el contenedor del backend. Cada prueba E2E crea sus propios artistas con nombres únicos y los borra al terminar.
