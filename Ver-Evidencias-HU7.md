
# Evidencias de pruebas automatizadas: HU07

Esta página presenta las evidencias de ejecución de las pruebas automatizadas correspondientes a la historia de usuario **HU07: Crear un álbum**.

Se incluyen los comandos utilizados, los entornos de ejecución y las capturas que permiten verificar los resultados obtenidos.

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 29/10/2026

**Resultado:** 12 pruebas exitosas.

**Comando ejecutado:**

```powershell
.\gradlew testDebugUnitTest --tests "*AlbumFormValidatorTest" --tests "*AlbumCreateViewModelTest" --tests "*NewAlbumRequestMappersTest" --tests "*AlbumRepositoryImplTest.album created*" --tests "*AlbumRepositoryImplTest.refresh that fetched*" --tests "*AlbumServiceAdapterTest.create album*"
```

**Captura de ejecución:**

![Evidencia de pruebas unitarias y API](URL_IMAGEN)

---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Android API 37

**Fecha:** Pendiente

**Resultado:** Pendiente

**Comando ejecutado:**

```powershell
.\gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.AlbumCreateScreenTest"
```

**Captura de ejecución:**

![Evidencia E2E API 37](URL_IMAGEN)

---

## 3. Pruebas E2E: Android API 21

**Dispositivo:** Emulador Android API 21

**Fecha:** Pendiente

**Resultado:** Pendiente

**Comando ejecutado:**

```powershell
.\gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.AlbumCreateScreenTest"
```

**Captura de ejecución:**

![Evidencia E2E API 21](URL_IMAGEN)
