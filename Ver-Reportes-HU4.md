# Evidencias y Reportes de pruebas automatizadas: HU04

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU04: Consultar el detalle de un artista**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 08/11/2026

**Resultado:** 30 pruebas exitosas (0 fallos, 0 errores, 0 omitidas).

**Comando ejecutado:**

```bash
JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 \
./gradlew testDebugUnitTest \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.loading and unknown positive identities cannot open unrelated content' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.role changes update the header without reloading and the chip clears the session' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.errors finish loading and explicit retry revalidates the same artist' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.retries while loading and new observers do not duplicate the request' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.only visible album and member identities navigate and double taps are ignored' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.clearing the ViewModel cancels a pending load without publishing its result' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.empty sections preserve musician and band content without navigation' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.invalid identity shows a safe state without querying or retrying' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.initial load preserves the requested type content and role' \
  --tests 'co.edu.uniandes.vinilos.network.PerformerDetailServiceAdapterTest.a detail for another artist or endpoint is a serialization failure' \
  --tests 'co.edu.uniandes.vinilos.network.PerformerDetailServiceAdapterTest.malformed null empty and 204 bodies are serialization failures' \
  --tests 'co.edu.uniandes.vinilos.network.PerformerDetailServiceAdapterTest.404 and 500 retain their HTTP status for both endpoints' \
  --tests 'co.edu.uniandes.vinilos.network.PerformerDetailServiceAdapterTest.read timeout is a network error' \
  --tests 'co.edu.uniandes.vinilos.network.PerformerDetailServiceAdapterTest.disconnection is a network error and the next explicit request recovers' \
  --tests 'co.edu.uniandes.vinilos.network.PerformerDetailServiceAdapterTest.absent relationships become empty sections and a missing image is allowed' \
  --tests 'co.edu.uniandes.vinilos.network.PerformerDetailServiceAdapterTest.retry revalidates even a fresh HTTP cache for both types' \
  --tests 'co.edu.uniandes.vinilos.network.PerformerDetailServiceAdapterTest.band detail includes typed members and albums without extra requests' \
  --tests 'co.edu.uniandes.vinilos.network.PerformerDetailServiceAdapterTest.musician detail includes biography date and full albums with one GET' \
  --tests 'co.edu.uniandes.vinilos.network.PerformerDetailServiceAdapterTest.artist and album dates retain the UTC day under Bogota timezone' \
  --tests 'co.edu.uniandes.vinilos.network.PerformerDetailServiceAdapterTest.null albums and null members become serialization failures instead of crashes' \
  --tests 'co.edu.uniandes.vinilos.network.PerformerDetailServiceAdapterTest.missing identity dates and related fields reject incomplete details' \
  --tests 'co.edu.uniandes.vinilos.repositories.PerformerRepositoryImplTest.non positive detail ids are rejected before invoking the adapter' \
  --tests 'co.edu.uniandes.vinilos.repositories.PerformerRepositoryImplTest.detail bypasses list cache forwards refresh and leaves saved artists intact' \
  --tests 'co.edu.uniandes.vinilos.repositories.PerformerRepositoryImplTest.detail rejects a mismatched id or type without touching Room' \
  --tests 'co.edu.uniandes.vinilos.repositories.PerformerRepositoryImplTest.cancelling a detail propagates cancellation and never modifies the list cache' \
  --tests 'co.edu.uniandes.vinilos.network.dto.PerformerSummaryMappersTest.old album responses keep their content without guessing an artist type' \
  --tests 'co.edu.uniandes.vinilos.network.dto.PerformerSummaryMappersTest.album performer preserves musician or band type from the backend date fields' \
  --tests 'co.edu.uniandes.vinilos.network.dto.PerformerSummaryMappersTest.conflicting date fields do not guess an endpoint' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.AlbumDetailViewModelTest.missing or untyped album artists cannot open a guessed endpoint' \
  --tests 'co.edu.uniandes.vinilos.viewmodels.AlbumDetailViewModelTest.typed artist navigation is emitted once until returning' \
  -Dorg.gradle.java.home=/usr/lib/jvm/java-17-openjdk-amd64 \
  '-Dorg.gradle.jvmargs=-Xmx2g -Dfile.encoding=UTF-8' \
  --offline \
  --console=plain \
  --max-workers=1 \
  -Dorg.gradle.parallel=false
```

Resultado por clase: `PerformerDetailViewModelTest` 9, `PerformerDetailServiceAdapterTest` 12, `PerformerRepositoryImplTest` 4, `PerformerSummaryMappersTest` 3 y `AlbumDetailViewModelTest` 2. Son los 30 métodos relacionados con HU04, incluidos los dos de navegación desde el álbum. Se filtraron los métodos para dejar fuera las pruebas de otras historias presentes en las mismas clases.

### 1.1. Reporte
<img width="1400" height="900" alt="unitarias-api" src="https://github.com/user-attachments/assets/010c590e-4bf4-4bdf-9d84-174ef4218e45" />


---

## 2. Pruebas E2E: Android API 31

**Dispositivo:** Tablet Huawei DBY-W09, Android 12 / API 31, conectada por USB; BackVynils local mediante redirección del puerto 3000 de la tablet al puerto 3302 del equipo.

**Fecha:** 08/11/2026

**Resultado:** 6 pruebas exitosas (0 fallos, 0 errores, 0 omitidas).

**Comando ejecutado:**

```bash
JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 ANDROID_SERIAL=QEPBB21911200132 \
./gradlew connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.PerformerDetailScreenTest \
  -Pandroid.injected.androidTest.leaveApksInstalledAfterRun=true \
  -Dorg.gradle.java.home=/usr/lib/jvm/java-17-openjdk-amd64 \
  '-Dorg.gradle.jvmargs=-Xmx2g -Dfile.encoding=UTF-8' \
  --offline \
  --console=plain \
  --max-workers=1 \
  -Dorg.gradle.parallel=false
```

Corresponden a los seis recorridos de `PerformerDetailScreenTest`: músico y álbum con regreso/recreación, banda e integrante como Coleccionista, secciones vacías, entrada desde el álbum y variante sin artista, cambio de rol y artista eliminado con HTTP 404 y reintento. La ejecución de esta fecha se limitó a esta clase.

### 2.1. Reporte

<img width="1400" height="900" alt="e2e-api31" src="https://github.com/user-attachments/assets/cfc5c3fe-c022-4812-a4dd-e9bcb4e8419d" />

---
