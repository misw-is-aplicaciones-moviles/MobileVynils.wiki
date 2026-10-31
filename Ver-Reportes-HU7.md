
# Evidencias y Reportes de pruebas automatizadas: HU07

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU07: Crear un álbum**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 30 /10/2026

**Resultado:** 12 pruebas exitosas.

**Comando ejecutado:** 

```powershell
.\gradlew testDebugUnitTest --tests "*AlbumFormValidatorTest" --tests "*AlbumCreateViewModelTest" --tests "*NewAlbumRequestMappersTest" --tests "*AlbumRepositoryImplTest.album created*" --tests "*AlbumRepositoryImplTest.refresh that fetched*" --tests "*AlbumServiceAdapterTest.create album*"
```

### **1.1. Reporte:** 12 pruebas exitosas.

<img width="70%" alt="image" src="https://github.com/user-attachments/assets/d979254b-f7de-4075-ad10-6b28037c3631" />


### **1.2. Captura de ejecución:**

<img width="70%" alt="image" src="https://github.com/user-attachments/assets/42eda671-de25-40a8-90fb-1826f30b0317" />


---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Android API 37

**Fecha:** 30 /10/2026

**Resultado:** 6 pruebas exitosas.

**Comando ejecutado:**

```powershell
.\gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.AlbumCreateScreenTest"
```


### **1.1. Reporte:** 6 pruebas exitosas.

 
<img width="%70"  alt="image" src="https://github.com/user-attachments/assets/a949e3c7-9e6d-4b37-a9cf-59b36e0c656f" />


### **1.2. Captura de ejecución:**

<img width="70%" alt="image" src="https://github.com/user-attachments/assets/42eda671-de25-40a8-90fb-1826f30b0317" />

 

