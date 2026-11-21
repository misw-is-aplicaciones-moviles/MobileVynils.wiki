# Evidencias y Reportes de pruebas automatizadas: HU10

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU10: Agregar artistas favoritos a un coleccionista**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 18/11/2026 (hora Colombia)

**Resultado:** 26 pruebas de HU10 exitosas, sin fallos ni omisiones: 19 de `CollectorFavoritePickerViewModelTest` y 7 de API en `CollectorServiceAdapterTest` (CP-HU10-06 a CP-HU10-12). Se ejecutaron dentro de la suite completa de 561 pruebas exitosas que muestra el reporte.

**Comando ejecutado:**

```bash
./gradlew testDebugUnitTest
```

### 1.1. Reporte:

<img width="1423" height="511" alt="image" src="https://github.com/user-attachments/assets/3247fde7-6b61-41b6-9c6d-5dba525eefc4" />

---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Pixel 9 Pro, Android API 37

**Fecha:** 17/11/2026 (hora Colombia)

**Resultado:** 5 pruebas de HU10 exitosas, sin fallos ni omisiones. PE-78 a PE-82.

**Comando ejecutado:**

```bash
./gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.CollectorFavoritePickerScreenTest"
```

### 2.1. Reporte:
<img width="1121" height="410" alt="image" src="https://github.com/user-attachments/assets/33b484a6-546a-47e3-a07a-85ed44e165b4" />

---
