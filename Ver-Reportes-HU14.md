# Evidencias y Reportes de pruebas automatizadas: HU14

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU14: Agregar un premio a un artista**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 08/11/2026

**Resultado:** 37 pruebas exitosas (0 fallos, 0 errores, 0 omitidas).

**Comando ejecutado:**

```bash
JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 \
./gradlew testDebugUnitTest \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PrizePickerViewModelTest.restoring an uncertain write allows review but never another automatic submission' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PrizePickerViewModelTest.empty catalog and failed loads recover without duplicating or losing valid entries' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PrizePickerViewModelTest.saved selection query and date survive a new ViewModel without a write' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PrizePickerViewModelTest.search is local and already assigned prizes cannot be selected' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PrizePickerViewModelTest.missing date prevents a write and selecting a date enables it' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PrizePickerViewModelTest.definite validation failure preserves the date and permits retry' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PrizePickerViewModelTest.new prize remains visible despite an earlier catalog response' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PrizePickerViewModelTest.changing the selected prize clears its date and rejects an unknown prize' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PrizePickerViewModelTest.changing role before saving returns to the selector and never writes' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PrizePickerViewModelTest.visitor and invalid artist do not load prizes' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PrizePickerViewModelTest.reselecting the same prize preserves the chosen date' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PrizePickerViewModelTest.success sends the correct type and date only once while saving' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PrizePickerViewModelTest.uncertain write preserves entries and cannot repeat the POST' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.unresolved association fails instead of falsely showing no prizes' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.empty catalog is successful' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.assignment preserves backend HTTP errors' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.missing response date or identities are serialization errors' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.assignment rejects a different prize artist or date in the response' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.inconsistent association date fails instead of returning an unrelated prize' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.assignment and catalog preserve the UTC day under Bogota timezone' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.artist without assignments does not query the catalog' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.forced catalog refresh revalidates HTTP' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.catalog HTTP and transport failures recover only after an explicit refresh' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.assignment timeout is a network error and never resends the POST' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.musician assignment sends only the mandatory date and returns the confirmed association' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.artist prizes resolve by association ID with one catalog request' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.a repeated association ID across different prizes is rejected as ambiguous' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.invalid IDs do not initialize the HTTP client' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.invalid success bodies are not confirmed assignments' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.catalog maps prizes and association IDs independently' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.band assignment uses the band endpoint' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.null catalog entries and missing required fields are serialization errors' \
  --tests 'co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest.a lost POST response is a network error without an automatic retry' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.prize failure preserves biography and blocks assignment until forced revalidation succeeds' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.confirmed assignment updates detail once and rejects another artist result' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.prizes are visible to visitors but only collectors can open assignment' \
  --tests 'co.edu.uniandes.vinilos.network.PerformerDetailServiceAdapterTest.invalid prize references fail instead of silently showing an empty section' \
  -Dorg.gradle.java.home=/usr/lib/jvm/java-17-openjdk-amd64 \
  '-Dorg.gradle.jvmargs=-Xmx2g -Dfile.encoding=UTF-8' \
  --offline \
  --console=plain \
  --max-workers=1 \
  -Dorg.gradle.parallel=false
```

Resultado por clase: `PrizePickerViewModelTest` 13, `PrizeRepositoryImplTest` 20, `PerformerDetailViewModelTest` 3 y `PerformerDetailServiceAdapterTest` 1. Son los 37 métodos relacionados con HU14. Se filtraron los métodos para excluir las pruebas de HU04 y HU13 presentes en las mismas clases; Repository y contrato HTTP se verifican conjuntamente en `PrizeRepositoryImplTest`.

### 1.1. Reporte

<img width="1400" height="900" alt="unitarias-api" src="https://github.com/user-attachments/assets/047964cc-dbef-4461-adc4-14d8e319345e" />

---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Medium_Phone_API_37.0, Android 17 / API 37; BackVynils local en el puerto 3000.

**Fecha:** 08/11/2026

**Resultado:** 5 pruebas exitosas (0 fallos, 0 errores, 0 omitidas) en la última ejecución completa.

**Comando ejecutado:**

```bash
/home/kausaustralis/Android/Sdk/platform-tools/adb -s emulator-5554 reverse tcp:3000 tcp:3000

ANDROID_SERIAL=emulator-5554 JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 \
./gradlew connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.PrizePickerScreenTest \
  -Pandroid.injected.androidTest.leaveApksInstalledAfterRun=true \
  -Dorg.gradle.java.home=/usr/lib/jvm/java-17-openjdk-amd64 \
  '-Dorg.gradle.jvmargs=-Xmx2g -Dfile.encoding=UTF-8' \
  --offline \
  --console=plain \
  --max-workers=1 \
  -Dorg.gradle.parallel=false
```

Antes de ejecutar Gradle se detuvo el Compose de BackVynils local, se eliminó `pgdata`, se levantaron sus contenedores y se cargó `sql/data.sql` mediante `psql -U postgres -d vinyls`, después de comprobar HTTP 200 en `/albums`. Esta preparación reproduce la receta indicada; no se añadió el ajuste de secuencias de las ejecuciones anteriores. Se guardó una copia de los datos anteriores fuera de `pgdata`.

Corresponden a los cinco métodos de `PrizePickerScreenTest`: asignación a músico, asignación a banda, búsqueda y premios ya asignados, fecha/recreación/cancelación y revisión de resultado incierto con recuperación. La ejecución se limitó a esta clase.

Con esta preparación hubo primero un intento de 4 aprobadas y 1 fallida por `RootViewWithoutFocusException` en la recreación. El caso aislado pasó y la confirmación completa posterior aprobó las cinco. Se conservan ambos reportes; la intermitencia de foco sigue registrada para seguimiento. Los errores de eliminación de asociaciones de las ejecuciones anteriores no aparecieron en la confirmación.

### 2.1. Reporte

<img width="1400" height="900" alt="e2e-api37" src="https://github.com/user-attachments/assets/e5643581-86a7-4dc3-b0ae-8bcadb3e4780" />

---
