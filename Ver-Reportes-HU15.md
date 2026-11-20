# Evidencias y Reportes de pruebas automatizadas: HU15

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU15: Agregar un álbum a un artista**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 18/11/2026

**Resultado:** 62 pruebas de HU15 exitosas, sin fallos ni omisiones. Se ejecutaron dentro de la suite completa de 535 pruebas exitosas que muestra el reporte.

**Comando ejecutado:**

```bash
./gradlew testDebugUnitTest
```

### 1.1. Reporte:

<img width="100%" alt="Reporte original de Gradle: 535 pruebas exitosas, incluidas las 62 de HU15" src="https://github.com/user-attachments/assets/b4c881f4-9e4c-44ee-a421-8fb0af2ec531" />

---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Android API 37

**Fecha:** 19/11/2026 (hora Colombia)

**Resultado:** 9 pruebas de HU15 exitosas, sin fallos ni omisiones.

**Comando ejecutado:**

```bash
./gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.PerformerAlbumPickerScreenTest"
```

### 2.1. Reporte:

<img width="100%" alt="Reporte original E2E HU15: 9 pruebas exitosas en Android API 37" src="https://github.com/user-attachments/assets/37db3139-e9a9-4ef5-825f-7fc6a90d6d79" />
