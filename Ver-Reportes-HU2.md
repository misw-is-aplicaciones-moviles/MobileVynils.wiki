# Reportes de pruebas automatizadas: HU02

Esta página contiene los reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU02: Consultar el detalle de un álbum**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

| Tipo de prueba | Entorno | Reporte |
|---|---|---|
| E2E con Espresso | Tablet Huawei DBY-W09, Android 12 / API 31; BackVynils local mediante USB | [Descargar reportes](https://uniandes-my.sharepoint.com/:f:/g/personal/y_morenob2_uniandes_edu_co/IgAKRF7FexRwQpvurBlN0Ij5AdsoU9d3bvLw8QGYoKFu4S8?e=Z5z2Qi). Abrir `reportes/e2e/index.html`: 4 pruebas aprobadas, 0 fallidas y 0 omitidas. |
| Unitaria del ViewModel | JVM local, JUnit 4 y repositorios falsos | [Descargar reportes](https://uniandes-my.sharepoint.com/:f:/g/personal/y_morenob2_uniandes_edu_co/IgAKRF7FexRwQpvurBlN0Ij5AdsoU9d3bvLw8QGYoKFu4S8?e=Z5z2Qi). Abrir `reportes/unitarias/co.edu.uniandes.vinilos.viewmodels.AlbumDetailViewModelTest/index.html`: 9 pruebas aprobadas, 0 fallidas y 0 omitidas. |
| Unitaria del Repository | JVM local, JUnit 4, adaptador y DAO falsos | [Descargar reportes](https://uniandes-my.sharepoint.com/:f:/g/personal/y_morenob2_uniandes_edu_co/IgAKRF7FexRwQpvurBlN0Ij5AdsoU9d3bvLw8QGYoKFu4S8?e=Z5z2Qi). Abrir `reportes/unitarias/co.edu.uniandes.vinilos.repositories.AlbumRepositoryImplTest/index.html`: 6 pruebas aprobadas, 0 fallidas y 0 omitidas. |
| API con Retrofit y MockWebServer | JVM local y respuestas HTTP controladas | [Descargar reportes](https://uniandes-my.sharepoint.com/:f:/g/personal/y_morenob2_uniandes_edu_co/IgAKRF7FexRwQpvurBlN0Ij5AdsoU9d3bvLw8QGYoKFu4S8?e=Z5z2Qi). Abrir `reportes/unitarias/co.edu.uniandes.vinilos.network.AlbumServiceAdapterTest/index.html`: 10 pruebas aprobadas, 0 fallidas y 0 omitidas. |

Los reportes corresponden a los archivos HTML generados por Gradle durante las ejecuciones realizadas el **31/10/2026**. Para consultarlos, descargar y descomprimir `Reportes-HU02.zip`, entrar en la carpeta `Reportes-HU02` y abrir las rutas indicadas.

Las cuatro pruebas E2E corresponden a los escenarios automatizados PE-08 a PE-11. Las 25 pruebas unitarias y de API constituyen cobertura técnica complementaria; PE-12 permanece manual para la comprobación visual.
