# Evidencias y Reportes de pruebas automatizadas: HU01

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU01: Consultar catálogo de álbumes**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 31/10/2026

**Resultado:** 31 pruebas exitosas.

**Comando ejecutado:**

```bash
./gradlew testDebugUnitTest \
  --tests 'co.edu.uniandes.vinilos.viewmodels.AlbumListViewModelTest' \
  --tests 'co.edu.uniandes.vinilos.repositories.AlbumRepositoryImplTest.filled Room*' \
  --tests 'co.edu.uniandes.vinilos.repositories.AlbumRepositoryImplTest.empty Room*' \
  --tests 'co.edu.uniandes.vinilos.repositories.AlbumRepositoryImplTest.force refresh*' \
  --tests 'co.edu.uniandes.vinilos.repositories.AlbumRepositoryImplTest.IO failure*' \
  --tests 'co.edu.uniandes.vinilos.repositories.AlbumRepositoryImplTest.has cached*' \
  --tests 'co.edu.uniandes.vinilos.repositories.AlbumRepositoryImplTest.concurrent calls*' \
  --tests 'co.edu.uniandes.vinilos.repositories.AlbumRepositoryImplTest.network failure with empty*' \
  --tests 'co.edu.uniandes.vinilos.repositories.AlbumRepositoryImplTest.HTTP error*' \
  --tests 'co.edu.uniandes.vinilos.network.AlbumServiceAdapterTest.deserializes the backend albums' \
  --tests 'co.edu.uniandes.vinilos.network.AlbumServiceAdapterTest.empty backend list*' \
  --tests 'co.edu.uniandes.vinilos.network.AlbumServiceAdapterTest.album without performers*' \
  --tests 'co.edu.uniandes.vinilos.network.AlbumServiceAdapterTest.catalog connection*' \
  --tests 'co.edu.uniandes.vinilos.network.AlbumServiceAdapterTest.server error*' \
  --tests 'co.edu.uniandes.vinilos.network.AlbumServiceAdapterTest.malformed JSON*' \
  --tests 'co.edu.uniandes.vinilos.network.AlbumServiceAdapterTest.album without a name*' \
  --tests 'co.edu.uniandes.vinilos.network.AlbumServiceAdapterTest.api provider*' \
  --tests 'co.edu.uniandes.vinilos.network.AlbumServiceAdapterTest.constructing the adapter*' \
  --offline --console=plain
```

### **1.1. Reporte:** 31 pruebas exitosas.

<img width="1400" height="1050" alt="01-reporte-unitarias-api" src="https://github.com/user-attachments/assets/247471c5-0234-4ec7-89eb-bfb53428eb92" />

---

## 2. Pruebas E2E: Android API 31

**Dispositivo:** Tablet Huawei DBY-W09, Android 12 / API 31

**Fecha:** 31/10/2026

**Resultado:** 5 pruebas exitosas.

**Comando ejecutado:**

```bash
bash scripts/run_e2e.sh \
  '-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.AlbumListScreenTest,co.edu.uniandes.vinilos.database.AlbumDaoTest' \
  --offline --console=plain
```

### **2.1. Reporte:** 5 pruebas exitosas.

<img width="1400" height="1050" alt="02-reporte-e2e-api31" src="https://github.com/user-attachments/assets/fab0c94d-6260-498c-86e0-5275ba6c21f6" />
