# Evidencias de pruebas automatizadas: HU02

Esta página presenta las evidencias de ejecución de las pruebas automatizadas correspondientes a la historia de usuario **HU02: Consultar el detalle de un álbum**.

Se relacionan los comandos utilizados, los entornos de ejecución y los resultados verificados. Las capturas que todavía no se han adjuntado se indican como pendientes.

Los cuatro casos E2E automatizados corresponden a PE-08 a PE-11. PE-12, consultar un álbum inexistente, permanece manual para su comprobación visual. Las pruebas unitarias y de API constituyen cobertura técnica complementaria y no son escenarios adicionales del inventario.

## 1. Pruebas unitarias y API

**Entorno:** PC Linux (JVM), JUnit 4, repositorios y DAO falsos, Retrofit y MockWebServer.

**Fecha:** 31/10/2026.

**Resultado:** 25 pruebas exitosas, 0 fallidas y 0 omitidas: 9 del ViewModel, 6 del Repository y 10 de API. Se filtraron los casos de HU02 para excluir pruebas de otras historias.

**Comando ejecutado:**

```bash
./gradlew testDebugUnitTest \
  --tests 'co.edu.uniandes.vinilos.viewmodels.AlbumDetailViewModelTest.initial*' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.AlbumDetailViewModelTest.missing*' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.AlbumDetailViewModelTest.remote*' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.AlbumDetailViewModelTest.retry*' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.AlbumDetailViewModelTest.an album*' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.AlbumDetailViewModelTest.invalid*' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.AlbumDetailViewModelTest.session*' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.AlbumDetailViewModelTest.role*' \
  --tests 'co.edu.uniandes.vinilos.repositories.AlbumRepositoryImplTest.*detail*' \
  --tests 'co.edu.uniandes.vinilos.network.AlbumServiceAdapterTest.*detail*' \
  --offline --console=plain
```

**Captura de ejecución:** Pendiente de adjuntar una captura real de la ejecución o del reporte generado por Gradle.

<!-- Al disponer de la captura, sustituir el texto anterior por:
![Evidencia de pruebas unitarias y API de HU02](URL_IMAGEN_REAL)
-->

---

## 2. Pruebas E2E: Android API 31

**Dispositivo:** Tablet Huawei DBY-W09, Android 12 / API 31, conectada por USB; BackVynils local disponible en el puerto 3000.

**Fecha:** 31/10/2026.

**Resultado:** 4 pruebas exitosas, 0 fallidas y 0 omitidas: consulta del detalle y regreso como coleccionista, regreso como visitante, rotación y navegación, y secciones vacías.

**Preparación de la conexión USB:**

```bash
adb -s SERIAL reverse tcp:3000 tcp:3000
```

Sustituir `SERIAL` por el identificador obtenido con `adb devices`.

**Comando ejecutado:**

```bash
./gradlew connectedDebugAndroidTest \
  '-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.AlbumDetailScreenTest' \
  --offline --console=plain
```

**Captura de ejecución:** Pendiente de adjuntar una captura real de la ejecución o del reporte generado por Gradle en la tablet API 31.

<!-- Al disponer de la captura, sustituir el texto anterior por:
![Evidencia E2E de HU02 en tablet API 31](URL_IMAGEN_REAL)
-->

---

## 3. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Android API 37.

**Fecha:** Pendiente.

**Resultado:** Pendiente de ejecución para la versión actual de las pruebas de HU02.

**Comando para ejecutar:**

```bash
./gradlew connectedDebugAndroidTest \
  '-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.AlbumDetailScreenTest'
```

**Captura de ejecución:** Pendiente.

<!-- Adjuntar únicamente después de ejecutar y verificar los resultados:
![Evidencia E2E de HU02 en API 37](URL_IMAGEN_REAL)
-->

---
