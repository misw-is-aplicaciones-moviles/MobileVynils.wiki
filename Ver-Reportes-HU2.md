# Evidencias y Reportes de pruebas automatizadas: HU02

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU02: Consultar el detalle de un álbum**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 31/10/2026

**Resultado:** 25 pruebas exitosas.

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

### **1.1. Reporte:** 25 pruebas exitosas.

<img width="1440" height="1000" alt="01-reporte-unitarias-api" src="https://github.com/user-attachments/assets/eaf05a8a-a839-4fe2-a6dc-801cb21d5c26" />

---

## 2. Pruebas E2E: Android API 31

**Dispositivo:** Tablet Huawei DBY-W09, Android 12 / API 31

**Fecha:** 31/10/2026

**Resultado:** 4 pruebas exitosas.

**Comando ejecutado:**

```bash
./gradlew connectedDebugAndroidTest \
  '-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.AlbumDetailScreenTest' \
  '-Pandroid.testInstrumentationRunnerArguments.captureScreenshots=true' \
  -Pandroid.injected.androidTest.leaveApksInstalledAfterRun=true \
  --offline --console=plain
```

### **2.1. Reporte:** 4 pruebas exitosas.
<img width="1440" height="1000" alt="02-reporte-e2e-api31" src="https://github.com/user-attachments/assets/e76d677f-b9e2-451b-a437-ac823c4c5261" />

Esta página contiene los reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU02: Consultar el detalle de un álbum**.
