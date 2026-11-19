# Evidencias y Reportes de pruebas automatizadas: HU12

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU12: Agregar músicos a una banda**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 18/11/2026

**Resultado:** 42 pruebas exitosas.

**Comando ejecutado:**

```bash
./gradlew testDebugUnitTest --tests "co.edu.uniandes.vinilos.viewmodels.BandMemberPickerViewModelTest" --tests "co.edu.uniandes.vinilos.network.BandMemberServiceAdapterTest" --tests "co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.add member*" --tests "co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.visitors and musicians*" --tests "co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.added member*" --tests "co.edu.uniandes.vinilos.viewmodels.PerformerDetailViewModelTest.duplicate or foreign*" --tests "co.edu.uniandes.vinilos.viewmodels.PerformerListViewModelTest.showing the list again*" --tests "co.edu.uniandes.vinilos.repositories.PerformerRepositoryImplTest.added musician*" --tests "co.edu.uniandes.vinilos.repositories.PerformerRepositoryImplTest.applying the same membership*" --tests "co.edu.uniandes.vinilos.repositories.PerformerRepositoryImplTest.Room failure after the POST*" --tests "co.edu.uniandes.vinilos.repositories.PerformerRepositoryImplTest.not found returns*" --tests "co.edu.uniandes.vinilos.repositories.PerformerRepositoryImplTest.IO failure returns*" --tests "co.edu.uniandes.vinilos.repositories.PerformerRepositoryImplTest.unexpected musician identity*" --tests "co.edu.uniandes.vinilos.repositories.PerformerRepositoryImplTest.non positive ids*" --tests "co.edu.uniandes.vinilos.repositories.PerformerRepositoryImplTest.refresh fetched before the POST*" --tests "co.edu.uniandes.vinilos.network.PerformerServiceAdapterTest.members of a band are joined*"

```

### **1.1. Reporte:**

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/8e88cbdc-4055-4fde-9ba7-0f6e05d10742"  />


---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Android API 37

**Fecha:** 18/11/2026

**Resultado:** 14 pruebas exitosas.

**Comando ejecutado:**

```bash
./gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.BandMemberPickerScreenTest"

```

### **2.1. Reporte:**

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/744cc0e3-cfd0-4276-934d-d9dc07fd43a4" />
 
