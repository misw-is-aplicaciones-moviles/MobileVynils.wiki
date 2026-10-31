
# Scripts de pruebas automatizadas: HU07

Esta página contiene los scripts de pruebas automatizadas implementados para la historia de usuario **HU07: Crear un álbum** de la aplicación Android MobileVynils.

Los archivos se encuentran en el repositorio del proyecto y permiten consultar las pruebas implementadas.

## Scripts implementados

| Tipo de prueba | Script | Casos asociados |
|---|---|---|
| E2E: Espresso | [AlbumCreateScreenTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/main/app/src/androidTest/java/co/edu/uniandes/vinilos/ui/AlbumCreateScreenTest.kt) | CP-HU07-01 a 06 |
| Page Object | [AlbumCreateRobot.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/main/app/src/androidTest/java/co/edu/uniandes/vinilos/robots/AlbumCreateRobot.kt) | Soporte E2E |
| Validaciones | [AlbumFormValidatorTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/main/app/src/androidTest/java/co/edu/uniandes/vinilos/robots/AlbumCreateRobot.kt) | CP-HU07-08, 09 |
| ViewModel | [AlbumCreateViewModelTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/main/app/src/test/java/co/edu/uniandes/vinilos/viewmodels/AlbumCreateViewModelTest.kt) | CP-HU07-10 a 12 |
| Repositorio | [AlbumRepositoryImplTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/main/app/src/test/java/co/edu/uniandes/vinilos/repositories/AlbumRepositoryImplTest.kt) | CP-HU07-13, 14 |
| API | [AlbumServiceAdapterTest.kt][(URL](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/main/app/src/test/java/co/edu/uniandes/vinilos/network/AlbumServiceAdapterTest.kt)) | CP-HU07-15 a 18 |
| Mappers | [NewAlbumRequestMappersTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/main/app/src/test/java/co/edu/uniandes/vinilos/network/AlbumServiceAdapterTest.kt) | CP-HU07-19 |

Los enlaces permiten acceder directamente al código fuente de cada script en GitHub.
