# Evidencias y Reportes de pruebas automatizadas: HU13

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU13: Crear premios**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución. Todas las ejecuciones corresponden a la rama `develop` en el commit `61535e6`.

**Preparación del backend.** Antes de ejecutar cada clase E2E, en cada dispositivo, se restauró BackVynils local a su semilla original. No se usan los scripts de la carpeta `scripts/`:

```bash
# En la carpeta de BackVynils: base nueva con la semilla original
docker compose down -v
docker compose up -d
```

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM), JUnit 4, repositorio falso, Retrofit y MockWebServer.

**Fecha:** 08/11/2026

**Resultado:** 53 pruebas exitosas, 0 fallidas y 0 omitidas: 5 de la validación, 18 del ViewModel y 30 del Repository con MockWebServer. `PrizeRepositoryImplTest` incluye también los casos de HU14, porque las dos historias comparten ese Repository.

**Comando ejecutado:**

```bash
./gradlew testDebugUnitTest \
  --tests "co.edu.uniandes.vinilos.viewmodels.PrizeFormValidatorTest" \
  --tests "co.edu.uniandes.vinilos.viewmodels.PrizeCreateViewModelTest" \
  --tests "co.edu.uniandes.vinilos.repositories.PrizeRepositoryImplTest"
```

### **1.1. Reporte:**

<img width="100%" alt="Reporte de Gradle de las pruebas unitarias y de API de HU13: 53 pruebas exitosas" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/hu13-01-unitarias-api.png" />

---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Android API 37 (Medium Phone).

**Fecha:** 08/11/2026

**Resultado:** 6 pruebas exitosas, 0 fallidas.

**Comando ejecutado:**

```bash
./gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.PrizeCreateScreenTest"
```

### **2.1. Reporte:**

<img width="80%" alt="Reporte de Gradle de PrizeCreateScreenTest en API 37: 6 pruebas exitosas" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/hu13-02-e2e-api37.png" />

---

## 3. Pruebas E2E: Android API 21

**Dispositivo:** Emulador Vinilos_API_21, Android 5.0 (API 21).

**Fecha:** 08/11/2026

**Resultado:** 6 pruebas exitosas, 0 fallidas.

**Comando ejecutado:** en API 21 se usa `am instrument`, porque `connectedDebugAndroidTest` puede terminar sin ejecutar ninguna prueba. Antes se instalan los APK.

```bash
./gradlew installDebug installDebugAndroidTest
adb shell am instrument -w -r -e class co.edu.uniandes.vinilos.ui.PrizeCreateScreenTest co.edu.uniandes.vinilos.test/co.edu.uniandes.vinilos.testing.VinilosTestRunner
```

### **3.1. Reporte:**

`am instrument` no genera un reporte HTML. La tabla resume su salida, prueba por prueba.

<img width="80%" alt="Resultado de am instrument de PrizeCreateScreenTest en API 21: 6 pruebas exitosas" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/hu13-03-e2e-api21.png" />

---

## 4. Limpieza de datos de la prueba

`BackendPrizes` borra al terminar, con `DELETE /prizes/:prizeId/musicians/:musicianId`, la asignación que creó la prueba, y después comprueba que se haya quitado y que la semilla siga intacta. En estas ejecuciones la semilla conservó sus dos asignaciones (`100,101`) y se borraron los datos de la prueba.

El endpoint de BackVynils es defectuoso: `deletePrizePerformer` busca la asignación con `where: { prizeId, performerId }`, pero la entidad `PerformerPrize` no tiene esas columnas, sino relaciones, así que TypeORM ignora la condición y borra la primera asignación de la tabla. Con la base recién restaurada, la asignación de la prueba es la primera y se borra la correcta. Si antes de la ejecución se avanzan las secuencias de la base, como hacía `scripts/preparar_backend_e2e.sql`, la primera pasa a ser una de la semilla: en ese caso se borró la asignación 100 y la prueba falló en la comprobación. Por eso estas pruebas se ejecutan con la base restaurada y sin ese script.

---

## 5. Evidencias visuales del flujo

Capturas tomadas por las pruebas E2E el 05/11/2026, durante la integración de HU13, en API 37 y API 21. Siguen el orden de los mockups 70 a 75.

| Paso | API 37 | API 21 |
|---|---|---|
| Elegir premio, con la tarjeta "Crear un premio nuevo" | <img width="220" alt="Elegir premio en API 37" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/app/api37-70-picker.png" /> | <img width="220" alt="Elegir premio en API 21" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/app/api21-70-picker.png" /> |
| Formulario "Nuevo premio" vacío | <img width="220" alt="Formulario vacío en API 37" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/app/api37-71a-form.png" /> | <img width="220" alt="Formulario vacío en API 21" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/app/api21-71a-form.png" /> |
| Errores "Campo obligatorio" | <img width="220" alt="Errores por campo en API 37" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/app/api37-71-errores.png" /> | <img width="220" alt="Errores por campo en API 21" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/app/api21-71-errores.png" /> |
| Formulario completo | <img width="220" alt="Formulario completo en API 37" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/app/api37-72-completo.png" /> | <img width="220" alt="Formulario completo en API 21" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/app/api21-72-completo.png" /> |
| Premio creado y seleccionado | <img width="220" alt="Premio creado en API 37" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/app/api37-73-creado.png" /> | <img width="220" alt="Premio creado en API 21" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/app/api21-73-creado.png" /> |
| Premio asignado al artista | <img width="220" alt="Premio asignado en API 37" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/app/api37-75-asignado.png" /> | <img width="220" alt="Premio asignado en API 21" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/sprint-2/hu13/app/api21-75-asignado.png" /> |
