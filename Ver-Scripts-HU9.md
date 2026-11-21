# Scripts de pruebas automatizadas: HU09

Esta página relaciona los ocho escenarios E2E automatizados de **HU09: Comentar un álbum** con los identificadores del [inventario del Sprint 3](Inventario-de-Pruebas-Sprint-3).

Los enlaces apuntan al commit `226df877a72653c7aa9727fefe0c1f98e730c339`. La clase es [CommentCreateScreenTest.kt](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/226df877a72653c7aa9727fefe0c1f98e730c339/app/src/androidTest/java/co/edu/uniandes/vinilos/ui/CommentCreateScreenTest.kt).

| ID del inventario | Caso técnico | Método E2E |
|---|---|---|
| **PE-78** | CP-HU09-01 | `publishes_a_comment_that_appears_last_with_its_author_and_is_saved_once` |
| **PE-79** | CP-HU09-02 | `required_errors_clear_per_field_and_blank_text_is_still_required` |
| **PE-80** | CP-HU09-03 | `cancel_and_close_write_nothing_and_reopen_an_empty_form` |
| **PE-81** | CP-HU09-04 | `network_failure_keeps_the_form_and_a_retry_publishes_once` |
| **PE-82** | CP-HU09-05 | `visitor_sees_the_comments_heading_without_the_comment_button` |
| **PE-83** | CP-HU09-06 | `recreation_keeps_the_chosen_collector_rating_and_text` |
| **PE-84** | CP-HU09-07 | `comments_and_a_track_added_in_both_orders_show_on_the_same_album` |
| **PE-85** | CP-HU09-08 | `comment_authors_keep_their_names_after_reopening_the_detail` |

**PE-86 es manual** y no tiene un método E2E asociado. Los ocho escenarios automatizados crean su álbum y sus coleccionistas con `BackendCollectors`; usan `CommentCreateRobot` para la hoja y `BackendFirewall` para el corte de conexión. No dependen de los datos iniciales.

Los códigos CP-HU09-09 a CP-HU09-17 agrupan las pruebas de validación, ViewModel, repositorios, API, mapeadores, Room y migración. Apoyan estos escenarios y se contabilizan por separado de los ocho métodos E2E.

La correspondencia técnica y el procedimiento se encuentran en [Casos de HU09 en docs/06-pruebas.md](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/226df877a72653c7aa9727fefe0c1f98e730c339/docs/06-pruebas.md#casos-de-hu09). Esta página documenta la cobertura de los scripts; no constituye un reporte de nuevas ejecuciones.
