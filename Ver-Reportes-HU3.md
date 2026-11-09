# Evidencias y Reportes de pruebas automatizadas: HU03

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU03: Consultar el listado de artistas**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución. Todas las ejecuciones corresponden a la rama `develop` en el commit `61535e6`.

**Preparación del backend.** Antes de cada ejecución de la suite E2E se restauró BackVynils local a su semilla original:

```bash
# En la carpeta de BackVynils: base nueva con la semilla original
docker compose down -v
docker compose up -d
```

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM), JUnit 4, repositorio y DAO falsos, Retrofit y MockWebServer.

**Fecha:** 08/11/2026

**Resultado:** 61 pruebas exitosas, 0 fallidas y 0 omitidas: 20 del ViewModel, 15 del Repository, 14 de API y 12 de los mappers.

**Comando ejecutado:**

```bash
./gradlew testDebugUnitTest \
  --tests "co.edu.uniandes.vinilos.viewmodels.PerformerListViewModelTest" \
  --tests "co.edu.uniandes.vinilos.repositories.PerformerRepositoryImplTest" \
  --tests "co.edu.uniandes.vinilos.network.PerformerServiceAdapterTest" \
  --tests "co.edu.uniandes.vinilos.network.dto.PerformerMappersTest"
```

### **1.1. Reporte:**

<img width="100%" alt="Reporte de Gradle de las pruebas unitarias y de API de HU03: 61 pruebas exitosas" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu03/hu03-01-unitarias-api.png" />

---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Android API 37 (Medium Phone).

**Fecha:** 08/11/2026

**Resultado:** 11 pruebas exitosas, 0 fallidas.

**Comando ejecutado:**

```bash
bash scripts/run_e2e.sh "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.PerformerListScreenTest"
```

### **2.1. Reporte:**

<img width="80%" alt="Reporte de Gradle de PerformerListScreenTest en API 37: 11 pruebas exitosas" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu03/hu03-02-e2e-api37.png" />

**Observación.** En una ejecución anterior, sobre el backend sin restaurar, falló `failing_load_without_saved_artists_shows_the_error_and_retry_loads_the_list` (CP-HU03-08): el mensaje de error no apareció dentro de los 15 s que espera la prueba. Al repetirla sola, pasó 2 de 3 veces. Es una falla intermitente de la prueba, cuya causa no se ha determinado.

---

## 3. Pruebas E2E: Android API 21

**Dispositivo:** Emulador Vinilos_API_21, Android 5.0 (API 21).

**Fecha:** 08/11/2026

**Resultado:** 11 pruebas exitosas, 0 fallidas.

**Comando ejecutado:** en API 21 se usa `am instrument`, porque `connectedDebugAndroidTest` puede terminar sin ejecutar ninguna prueba. Antes se instalan los APK y se preparan las secuencias de la base.

```bash
./gradlew installDebug installDebugAndroidTest
docker exec -i backvynils-db-1 sh -c 'exec psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < scripts/preparar_backend_e2e.sql
adb shell am instrument -w -r -e class co.edu.uniandes.vinilos.ui.PerformerListScreenTest co.edu.uniandes.vinilos.test/co.edu.uniandes.vinilos.testing.VinilosTestRunner
```

### **3.1. Reporte:**

`am instrument` no genera un reporte HTML. La tabla resume su salida, prueba por prueba.

<img width="80%" alt="Resultado de am instrument de PerformerListScreenTest en API 21: 11 pruebas exitosas" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu03/hu03-03-e2e-api21.png" />
