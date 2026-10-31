
# Evidencias y Reportes de pruebas automatizadas: HU01

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU01: Consultar catálogo de álbumes**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 30 /10/2026

**Resultado:**  pruebas exitosas.

**Comando ejecutado:** 

```powershell
.\gradlew testDebugUnitTest --tests "co.edu.uniandes.vinilos.viewmodels.AlbumListViewModelTest" --tests "co.edu.uniandes.vinilos.network.AlbumServiceAdapterTest" --tests "co.edu.uniandes.vinilos.repositories.AlbumRepositoryImplTest" --tests "co.edu.uniandes.vinilos.network.dto.AlbumMappersTest"
```

### **1.1. Reporte:** 

<img width="70%" alt="image" src="" />


### **1.2. Captura de ejecución:**

<img width="70%" alt="image" src="h7" />


---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Android API 37

**Fecha:** 30 /10/2026

**Resultado:** 6 pruebas exitosas.

**Comando ejecutado:**

```powershell
.\gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.AlbumListScreenTest,co.edu.uniandes.vinilos.ui.AlbumDetailScreenTest#catalog_card_opens_its_detail_and_returns_without_collector_actions"
```


### **2.1. Reporte:** 

 
<img width="%70"  alt="image" src="" />


### **2.2. Captura de ejecución:**

<img width="70%" alt="image" src="" />

 

