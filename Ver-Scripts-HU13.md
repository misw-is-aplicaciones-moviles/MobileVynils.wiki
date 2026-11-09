# Scripts de pruebas automatizadas: HU13

Esta página contiene los scripts de pruebas automatizadas implementados para la historia de usuario **HU13: Crear premios** de la aplicación Android MobileVynils.

Los archivos se encuentran en el repositorio del proyecto e incluyen pruebas E2E de la interfaz, pruebas unitarias de la validación y de la lógica de la pantalla, y pruebas del contrato de la API.

## Scripts implementados

| Tipo de prueba | Script | Casos asociados |
|---|---|---|
| E2E con Espresso | [PrizeCreateScreenTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/androidTest/java/co/edu/uniandes/vinilos/ui/PrizeCreateScreenTest.kt) | CP-HU13-01 a CP-HU13-06 |
| Page Object del formulario | [PrizeCreateRobot.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/androidTest/java/co/edu/uniandes/vinilos/robots/PrizeCreateRobot.kt) | Usado por la prueba E2E |
| Datos de prueba en el backend | [BackendPrizes.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/androidTest/java/co/edu/uniandes/vinilos/testing/BackendPrizes.kt) | Crea el artista de cada prueba y, al terminar, borra por API sus premios y vínculos |
| Unitaria de la validación | [PrizeFormValidatorTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/test/java/co/edu/uniandes/vinilos/viewmodels/PrizeFormValidatorTest.kt) | CP-HU13-07 y CP-HU13-08 |
| Unitaria del ViewModel | [PrizeCreateViewModelTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/test/java/co/edu/uniandes/vinilos/viewmodels/PrizeCreateViewModelTest.kt) | CP-HU13-09 a CP-HU13-16 |
| API con JUnit, Retrofit y MockWebServer | [PrizeRepositoryImplTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/61535e6aedfc3b25aa9a1d24f9a0d06bfdffd798/app/src/test/java/co/edu/uniandes/vinilos/repositories/PrizeRepositoryImplTest.kt) | CP-HU13-17 a CP-HU13-20 |

Los enlaces permiten acceder directamente al código fuente de la versión revisada (`develop`, commit `61535e6`). La relación completa entre casos y métodos está en el [inventario de pruebas](Inventario-de-Pruebas-Sprint-2) y en `docs/06-pruebas.md` del repositorio.

`PrizeRepositoryImplTest` contiene también los casos de HU14, porque la creación y la asignación de premios comparten el mismo Repository. **El resultado incierto (CP-HU13-06) se provoca con `BackendFirewall`**, que corta la conexión con el backend sin detener su contenedor.
