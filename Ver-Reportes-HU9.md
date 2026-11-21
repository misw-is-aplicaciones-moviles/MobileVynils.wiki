# Evidencias y Reportes de pruebas automatizadas: HU09

Esta página contiene las evidencias y reportes generados durante la ejecución de las pruebas automatizadas para la historia de usuario **HU09: Comentar un álbum**.

Los reportes permiten consultar los resultados obtenidos, incluyendo las pruebas exitosas, fallidas y los detalles de cada ejecución.

Todas las ejecuciones son sobre `develop` en el commit `226df877a72653c7aa9727fefe0c1f98e730c339`. Antes de cada ejecución instrumentada se restauró la semilla de BackVynils (`docker compose down -v` y `docker compose up -d`) y se desinstaló la app. Los scripts están en [Ver scripts HU09](Ver-Scripts-HU9).

## Reportes de ejecución

## 1. Pruebas unitarias y API

**Entorno:** PC (JVM)

**Fecha:** 20/11/2026 (hora Colombia)

**Resultado:** 60 pruebas de HU09 exitosas, sin fallos ni omisiones: 5 de `CommentCreateValidatorTest`, 18 de `CommentCreateViewModelTest`, 1 de `CommentAuthorEntityMappersTest` y 36 de comentarios y autores en clases compartidas (CP-HU09-09 a CP-HU09-16). Se ejecutaron dentro de la suite completa de 561 pruebas exitosas que muestra el reporte.

**Comando ejecutado:**

```bash
./gradlew testDebugUnitTest --rerun
```

### 1.1. Reporte:

<img width="100%" alt="Reporte de Gradle: 561 pruebas unitarias exitosas, incluidas las 60 de HU09" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/reportes-hu09/1-unitarias.png" />

---

## 2. Pruebas E2E: Android API 37

**Dispositivo:** Emulador Medium Phone, Android API 37

**Fecha:** 20/11/2026 (hora Colombia)

**Resultado:** 8 pruebas de HU09 exitosas, sin fallos ni omisiones, en 2 min 50 s. PE-78 a PE-85, equivalentes a CP-HU09-01 a CP-HU09-08.

**Comando ejecutado:**

```bash
./gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.class=co.edu.uniandes.vinilos.ui.CommentCreateScreenTest"
```

### 2.1. Reporte:

<img width="880" alt="Reporte E2E de HU09: 8 pruebas exitosas en Android API 37" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/reportes-hu09/2-e2e-api37.png" />

---

## 3. Pruebas instrumentadas de Room: Android API 37

**Dispositivo:** Emulador Medium Phone, Android API 37

**Fecha:** 20/11/2026 (hora Colombia)

**Resultado:** 32 pruebas del paquete `database` exitosas, sin fallos ni omisiones. Las de HU09 (CP-HU09-17) son las 3 de `CommentAuthorDaoTest` y la migración 4 → 5 de `VinilosMigrationTest`; el resto comprueba que las tablas anteriores siguen funcionando con la versión 5.

**Comando ejecutado:**

```bash
./gradlew connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.package=co.edu.uniandes.vinilos.database"
```

### 3.1. Reporte:

<img width="900" alt="Reporte del paquete database: 32 pruebas exitosas en Android API 37" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/reportes-hu09/3-room-api37.png" />

---

## 4. Pruebas E2E y de Room: Android API 21

**Dispositivo:** Emulador Vinilos_API_21, Android 5.0 (API 21)

**Fecha:** 20/11/2026 (hora Colombia)

**Resultado:** 15 pruebas exitosas, sin fallos ni omisiones, en 65 s: las 8 E2E de `CommentCreateScreenTest`, las 3 de `CommentAuthorDaoTest` y las 4 de `VinilosMigrationTest`.

En API 21 se ejecuta con `am instrument`, porque `connectedDebugAndroidTest` no termina en Android 5: el ejecutor de Gradle usa un subcomando de `am` que esa versión no tiene. Por eso esta sección muestra la salida del ejecutor en lugar del reporte HTML.

**Comando ejecutado:**

```bash
adb shell am instrument -w -r --no-window-animation \
  -e class co.edu.uniandes.vinilos.ui.CommentCreateScreenTest,co.edu.uniandes.vinilos.database.CommentAuthorDaoTest,co.edu.uniandes.vinilos.database.VinilosMigrationTest \
  co.edu.uniandes.vinilos.test/co.edu.uniandes.vinilos.testing.VinilosTestRunner
```

### 4.1. Resultado por prueba:

```text
passed  ui.CommentCreateScreenTest.cancel_and_close_write_nothing_and_reopen_an_empty_form
passed  ui.CommentCreateScreenTest.network_failure_keeps_the_form_and_a_retry_publishes_once
passed  ui.CommentCreateScreenTest.comments_and_a_track_added_in_both_orders_show_on_the_same_album
passed  ui.CommentCreateScreenTest.publishes_a_comment_that_appears_last_with_its_author_and_is_saved_once
passed  ui.CommentCreateScreenTest.required_errors_clear_per_field_and_blank_text_is_still_required
passed  ui.CommentCreateScreenTest.recreation_keeps_the_chosen_collector_rating_and_text
passed  ui.CommentCreateScreenTest.visitor_sees_the_comments_heading_without_the_comment_button
passed  ui.CommentCreateScreenTest.comment_authors_keep_their_names_after_reopening_the_detail
passed  database.CommentAuthorDaoTest.upsert_all_adds_new_rows_and_keeps_the_ones_it_does_not_mention
passed  database.CommentAuthorDaoTest.upsert_adds_a_new_row_and_updates_the_author_of_an_existing_comment
passed  database.CommentAuthorDaoTest.upsert_all_with_more_than_999_rows_does_not_hit_the_sqlite_variable_limit
passed  database.VinilosMigrationTest.migrating_from_2_to_3_keeps_albums_and_tracks_and_creates_an_empty_performers_table
passed  database.VinilosMigrationTest.room_opens_the_migrated_file_without_recreating_it_and_the_new_dao_works
passed  database.VinilosMigrationTest.migrating_from_4_to_5_keeps_every_table_and_creates_an_empty_comment_authors_table
passed  database.VinilosMigrationTest.migrating_from_3_to_4_keeps_albums_tracks_and_performers_and_creates_an_empty_collectors_table

Time: 64.821
OK (15 tests)
```

---

## 5. Prueba manual

**PE-86**, la presentación de la hoja "Comentar álbum" con los datos iniciales en vertical y en horizontal, es manual y no forma parte de estos reportes. Se ejecutó en el emulador de API 37 el 17/11/2026; sus pasos y el resultado esperado están en el [inventario del Sprint 3](Inventario-de-Pruebas-Sprint-3).
