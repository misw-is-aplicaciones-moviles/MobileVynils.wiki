# Evidencias y Reportes de pruebas automatizadas: HU05

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU05: Consultar el listado de coleccionistas.**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 08/11/2026

**Resultado:** 22 pruebas exitosas.

**Comando ejecutado:**

```bash
./gradlew testDebugUnitTest --tests "co.edu.uniandes.vinilos.viewmodels.CollectorListViewModelTest" --tests "co.edu.uniandes.vinilos.viewmodels.CollectorInitialsTest" --tests "co.edu.uniandes.vinilos.network.dto.CollectorMappersTest.the counts*" --tests "co.edu.uniandes.vinilos.network.dto.CollectorMappersTest.missing lists*" --tests "co.edu.uniandes.vinilos.network.dto.CollectorMappersTest.a collector without*" --tests "co.edu.uniandes.vinilos.database.CollectorEntityMappersTest" --tests "co.edu.uniandes.vinilos.repositories.CollectorRepositoryImplTest.filled Room*" --tests "co.edu.uniandes.vinilos.repositories.CollectorRepositoryImplTest.force refresh*" --tests "co.edu.uniandes.vinilos.repositories.CollectorRepositoryImplTest.an empty backend*" --tests "co.edu.uniandes.vinilos.repositories.CollectorRepositoryImplTest.a failed load*" --tests "co.edu.uniandes.vinilos.network.CollectorServiceAdapterTest.GET collectors*" --tests "co.edu.uniandes.vinilos.network.CollectorServiceAdapterTest.a failing call*" --tests "co.edu.uniandes.vinilos.network.CollectorServiceAdapterTest.constructing*" --tests "co.edu.uniandes.vinilos.network.CollectorServiceAdapterTest.api provider*"

```

### **1.1. Reporte:**  

<img width="1290" height="633" alt="image" src="https://github.com/user-attachments/assets/d07af57f-cac8-4758-9618-2be48c0064ae" />

---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Android API 37

**Fecha:** 08/11/2026

**Resultado:** 6 pruebas exitosas.

**Comando ejecutado:**

```bash
./gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.CollectorListScreenTest"

```

### **2.1. Reporte:**

<img width="1255" height="447" alt="image" src="https://github.com/user-attachments/assets/6e7486ac-4364-45b6-8168-11ebe674f9d2" />