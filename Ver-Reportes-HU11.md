# Evidencias y Reportes de pruebas automatizadas: HU11

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU11: Agregar un álbum a un coleccionista**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

## 1. Pruebas unitarias

**Entorno:** PC (JVM)

**Fecha:** 13/11/2026

**Resultado:** 7 pruebas exitosas (0 fallos, 0 errores, 0 omitidas).

**Comando ejecutado:**

```bash
./gradlew testDebugUnitTest --tests "co.edu.uniandes.vinilos.viewmodels.CollectorAlbumPickerViewModelTest"
```

La clase es `CollectorAlbumPickerViewModelTest`. El XML de esa corrida marca `tests=7`, `failures=0`, `errors=0`, `skipped=0`, a las 21:51 (hora de Bogotá). No hay otras clases unitarias de HU11.

### 1.1. Reporte

<img width="1440" height="478" alt="image" src="https://github.com/user-attachments/assets/52c34070-aac8-4c75-b424-4ac63dd9eae0" />


---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Pixel 9 Pro, Android API 37

**Fecha:** 12/11/2026

**Resultado:** 8 pruebas exitosas (0 fallos, 0 errores, 0 omitidas).

**Comando ejecutado:**

```bash
./gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.CollectorAlbumPickerScreenTest"
```

Corresponden a **PE-70 a PE-77**. La ejecución de la fecha corrió la suite instrumentada completa (125 pruebas, 0 fallos); de HU11 corresponden estas 8. BackVynils estaba en el puerto 3000 y el emulador usaba `vinilos.baseUrl=http://10.0.2.2:3000/`.

### 2.1. Reporte

<img width="1125" height="437" alt="image" src="https://github.com/user-attachments/assets/6e1ebf09-8b10-4265-accb-03035271444a" />

