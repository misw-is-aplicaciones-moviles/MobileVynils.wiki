# Evidencias y Reportes de pruebas automatizadas: HU08

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU08: Asociar tracks con un álbum**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 31/10/2026

**Resultado:** 19 pruebas exitosas.

**Comando ejecutado:**

```powershell
./gradlew testDebugUnitTest --tests "co.edu.uniandes.vinilos.viewmodels.TrackCreateViewModelTest" --tests "co.edu.uniandes.vinilos.viewmodels.AlbumDetailViewModelTest.created track is appended*" --tests "co.edu.uniandes.vinilos.repositories.AlbumRepositoryImplTest.created track*" --tests "co.edu.uniandes.vinilos.repositories.AlbumRepositoryImplTest.track*" --tests "co.edu.uniandes.vinilos.repositories.AlbumRepositoryImplTest.invalid track*" --tests "co.edu.uniandes.vinilos.network.AlbumServiceAdapterTest.add track*"
```

### **1.1. Reporte:** 19 pruebas exitosas.
<img width="1290" height="633" alt="image" src="https://github.com/user-attachments/assets/d07af57f-cac8-4758-9618-2be48c0064ae" />

---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Android API 37

**Fecha:** 31/10/2026

**Resultado:** 7 pruebas exitosas.

**Comando ejecutado:**

```powershell
.\gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.TrackCreateScreenTest"
```

### **2.1. Reporte:** 7 pruebas exitosas.

<img width="1255" height="447" alt="image" src="https://github.com/user-attachments/assets/6e7486ac-4364-45b6-8168-11ebe674f9d2" />