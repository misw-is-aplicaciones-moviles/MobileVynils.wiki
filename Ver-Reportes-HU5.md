# Evidencias y Reportes de pruebas automatizadas: HU05

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU05: Consultar el listado de coleccionistas.**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 08/11/2026

**Resultado:** 6 pruebas exitosas.

**Comando ejecutado:**

```bash
./gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.CollectorListScreenTest"
```

### **1.1. Reporte:**  

<img width="1290" height="633" alt="image" src="https://github.com/user-attachments/assets/d07af57f-cac8-4758-9618-2be48c0064ae" />

---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Android API 37

**Fecha:** 08/11/2026

**Resultado:** 3 pruebas exitosas.

**Comando ejecutado:**

```bash
./gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.CollectorAdapterTest,co.edu.uniandes.vinilos.database.CollectorDaoTest"

```

### **2.1. Reporte:**

<img width="1255" height="447" alt="image" src="https://github.com/user-attachments/assets/6e7486ac-4364-45b6-8168-11ebe674f9d2" />