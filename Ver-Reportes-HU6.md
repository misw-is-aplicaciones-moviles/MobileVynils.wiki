# Evidencias y Reportes de pruebas automatizadas: HU06

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU06: Consultar el detalle de un coleccionista**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 08/11/2026

**Resultado:** 26 pruebas exitosas (0 fallos, 0 errores, 0 omitidas).

**Comando ejecutado:**

```bash
./gradlew testDebugUnitTest --tests "co.edu.uniandes.vinilos.viewmodels.CollectorDetailViewModelTest" --tests "co.edu.uniandes.vinilos.network.dto.CollectorMappersTest.detail joins*" --tests "co.edu.uniandes.vinilos.network.dto.CollectorMappersTest.empty or absent*" --tests "co.edu.uniandes.vinilos.network.dto.CollectorMappersTest.a detail without*" --tests "co.edu.uniandes.vinilos.network.dto.CollectorMappersTest.a favorite without identity*" --tests "co.edu.uniandes.vinilos.network.dto.CollectorMappersTest.an album link without*" --tests "co.edu.uniandes.vinilos.repositories.CollectorRepositoryImplTest.detail does not*" --tests "co.edu.uniandes.vinilos.repositories.CollectorRepositoryImplTest.a mismatched*" --tests "co.edu.uniandes.vinilos.repositories.CollectorRepositoryImplTest.a detail IO failure*" --tests "co.edu.uniandes.vinilos.repositories.CollectorRepositoryImplTest.a non positive detail id*" --tests "co.edu.uniandes.vinilos.repositories.CollectorRepositoryImplTest.cancelling a detail*" --tests "co.edu.uniandes.vinilos.network.CollectorServiceAdapterTest.GET collector joins*" --tests "co.edu.uniandes.vinilos.network.CollectorServiceAdapterTest.force refresh sends no-cache*" --tests "co.edu.uniandes.vinilos.network.CollectorServiceAdapterTest.one failing call*" --tests "co.edu.uniandes.vinilos.network.CollectorServiceAdapterTest.invalid album JSON*" --tests "co.edu.uniandes.vinilos.network.CollectorServiceAdapterTest.a missing collector*" --tests "co.edu.uniandes.vinilos.network.CollectorServiceAdapterTest.an empty collection*" --tests "co.edu.uniandes.vinilos.network.CollectorServiceAdapterTest.a non positive collector id*"
```

Resultado por clase: `CollectorDetailViewModelTest` 9, `CollectorServiceAdapterTest` 7, `CollectorRepositoryImplTest` 5 y `CollectorMappersTest` 5. Son las 26 de HU06; no incluye las 20 de HU05 que comparten esas clases.

### 1.1. Reporte

<img width="1269" height="630" alt="image" src="https://github.com/user-attachments/assets/8fdc4634-6610-4500-b962-ba754c6213f6" />

---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Pixel 9 Pro, Android API 37

**Fecha:** 08/11/2026

**Resultado:** 7 pruebas exitosas (0 fallos, 0 errores, 0 omitidas).

**Comando ejecutado:**

```bash
./gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.CollectorDetailScreenTest"
```

Corresponden a **PE-27 a PE-33**. La ejecución de la fecha corrió la suite instrumentada completa (119 pruebas, 0 fallos); de HU06 corresponden estas 7.

### 2.1. Reporte

<img width="943" height="659" alt="image" src="https://github.com/user-attachments/assets/a0c231bf-9600-4416-8c42-136d1de1afca" />

---