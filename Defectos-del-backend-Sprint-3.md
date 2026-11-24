# Reporte de defectos · Sprint 3

**Proyecto:** MobileVynils / BackVynils  
**Fecha de revisión del seguimiento:** 23/11/2026  
**Última verificación técnica citada:** 14/11/2026  
**Estado:** dos defectos de backend heredados del Sprint 2, con issues abiertos en el milestone 3.  
**Página de Wiki propuesta:** `Reporte-de-Defectos-Sprint-3`.

## 1. Objetivo y alcance

Registrar el seguimiento durante el Sprint 3 de los dos defectos de BackVynils documentados en el [reporte del Sprint 2](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/wiki/Defectos-del-backend-Sprint-2).

**Son los mismos defectos, no dos hallazgos nuevos del Sprint 3.** Se conservan sus identificadores BE-01 y BE-02 y sus issues existentes, sin crear duplicados. Su asociación al milestone 3 corresponde al seguimiento pendiente.

Esta actualización revisó el contenido y estado de los issues #145 y #146 en GitHub. **No constituye una nueva reproducción técnica del backend**: no se ejecutaron escrituras, eliminaciones ni consultas a PostgreSQL para volver a comprobarlos en esta revisión.

El alcance de este documento son esos dos pendientes del backend. La lista de issues abiertos no representa todos los defectos detectados durante el Sprint 3: los hallazgos de accesibilidad ya cerrados y los que resulten de otras pruebas requieren su propia trazabilidad si se incorporan al reporte general.

## 2. Resumen y estado de seguimiento

| ID | Defecto | Issue de seguimiento | Origen | Estado consultado el 23/11/2026 |
|---|---|---|---|---|
| **BE-01** | `POST /albums` puede fallar por secuencia de IDs desalineada | [#145](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/145) | Sprint 2 | **Abierto**; no consta una corrección validada en el issue |
| **BE-02** | `DELETE` de asociaciones puede seleccionar un vínculo ajeno | [#146](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/146) | Sprint 2 | **Abierto**; no consta una corrección validada en el issue |

Los dos issues están registrados en **MobileVynils** para dar seguimiento al impacto de la dependencia; la corrección del servicio corresponde a **BackVynils**. Ambos están asociados al milestone 3.

| Indicador de este seguimiento | Cantidad |
|---|---:|
| Defectos heredados del Sprint 2 | 2 |
| Issues abiertos revisados | 2 |
| Nuevos defectos registrados mediante esta actualización | 0 |
| Correcciones verificadas mediante esta actualización | 0 |

Estos conteos se refieren exclusivamente a los dos issues revisados, no a todos los defectos de la iteración.

## 3. BE-01 · Secuencia de IDs de álbumes desalineada

### Comportamiento esperado

Crear un álbum válido mediante `POST /albums` debe asignar un ID disponible, sin colisionar con los registros existentes ni sobrescribirlos.

### Evidencia técnica heredada

En la verificación del **14/11/2026**, `album_id_seq.last_value` era 101, con `is_called = true` e incremento 1. El siguiente ID calculado era 102, pero ya existían álbumes con los IDs 102 y 103. Los registros históricos conservaban errores de clave duplicada y dos respuestas HTTP 500 al preparar álbumes para `TrackCreateScreenTest`.

La semilla inserta IDs explícitos sin sincronizar la secuencia de generación automática. La restricción de clave duplicada se identificó como perteneciente a `album`.

**Estos son valores históricos del entorno revisado, no lecturas actuales ni evidencia del estado de Heroku.** El detalle de la causa, las consultas de solo lectura y los errores transcritos están en el [issue #145](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/145).

### Impacto y seguimiento en el Sprint 3

- Puede impedir la creación de datos de preparación de las pruebas que usan `POST /albums`.
- Un fallo en esa preparación no demuestra un defecto del guardado de canciones ni de otra operación Android que todavía no se alcanzó a ejecutar.
- Completar pruebas con un conjunto reducido de datos o con una base recién sembrada no demuestra que la secuencia esté corregida: puede no haberse alcanzado el ID ocupado.

**Estado:** pendiente de corrección y de validación técnica; issue abierto. No se repitió la creación fallida durante esta actualización.

### Criterios para verificar y cerrar

- [ ] Corregir y documentar la política de carga de semillas y sincronización de secuencias en BackVynils.
- [ ] En una base aislada, sembrar y crear suficientes álbumes para atravesar los IDs reservados sin errores de clave duplicada.
- [ ] Verificar que se conservan los álbumes existentes y que la recarga de la semilla mantiene la política definida.
- [ ] Reejecutar las pruebas afectadas y adjuntar evidencia accesible al issue #145.
- [ ] Enlazar la corrección y cerrar el issue después de validar los resultados.

## 4. BE-02 · Selección incorrecta antes de eliminar asociaciones

### Comportamiento esperado

Eliminar una asociación debe afectar exclusivamente el par solicitado. Si no existe, la operación no debe modificar vínculos ajenos.

### Evidencia técnica heredada

En la revisión del **14/11/2026**, con TypeORM `0.2.21` del contenedor activo, los filtros basados en `collectorId`/`albumId` y `prizeId`/`performerId` generaban consultas sin `WHERE` y podían seleccionar otra asociación. Los servicios pasan posteriormente el registro seleccionado a `remove()`.

La selección incorrecta se comprobó mediante lecturas; **no se ejecutó una nueva eliminación en esa revisión**. Los errores de limpieza citados en el informe son históricos. La causa, los pares observados y los pasos para comprobar la selección están en el [issue #146](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/146).

Endpoints identificados en la lógica inspeccionada:

```text
DELETE /collectors/:collectorId/albums/:albumId
DELETE /prizes/:prizeId/musicians/:musicianId
DELETE /prizes/:prizeId/bands/:bandId
```

### Impacto y seguimiento en el Sprint 3

- Puede dejar datos de una prueba sin limpiar y afectar asociaciones de otra prueba o de la semilla.
- Puede producir fallos posteriores dependientes del orden de ejecución.
- Una limpieza exitosa en un caso aislado no demuestra que el filtro respete ambos IDs en todos los casos.
- Reiniciar o restaurar el entorno limita la contaminación entre corridas, pero no corrige la consulta del servicio.

**Estado:** pendiente de corrección y validación técnica; issue abierto. Se conserva la **prioridad alta propuesta** por el riesgo para la integridad de datos ajenos. Esta actualización no ejecutó `DELETE` ni confirmó un borrado adicional.

### Criterios para verificar y cerrar

- [ ] Corregir el filtro mediante relaciones reconocidas por el ORM o una consulta explícita con ambas claves; revisar el SQL generado.
- [ ] Crear dos asociaciones diferentes y eliminar la segunda: la primera debe permanecer intacta.
- [ ] Verificar que solo desaparece el vínculo solicitado.
- [ ] Solicitar un par inexistente cuyos extremos existan: no debe eliminarse ningún vínculo ajeno.
- [ ] Cubrir coleccionista–álbum, premio–músico y premio–banda, con distintos órdenes e IDs.
- [ ] Reejecutar las pruebas de limpieza afectadas y adjuntar evidencia accesible al issue #146.
- [ ] Enlazar la corrección y cerrar el issue después de validar los resultados.

## 5. Manejo del riesgo durante las pruebas

La [documentación de pruebas del proyecto](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/1641c87/docs/06-pruebas.md) describe la preparación del backend, el manejo de fixtures y las limitaciones de las secuencias y la limpieza.

Para las ejecuciones del equipo se debe registrar qué backend y datos se usaron, mantener las pruebas sobre entornos aislados y comprobar que la preparación y limpieza conservaron las asociaciones ajenas. La restauración de la base o el uso de lotes limitados son medidas de control del entorno, **no correcciones de estos defectos**.

No se trasladan al Sprint 3 como resultados actuales las **91 pruebas, 83 exitosas y 8 fallidas** del reporte anterior: pertenecen a una ejecución histórica. Los resultados de las ejecuciones del Sprint 3 deben enlazarse desde sus reportes, indicando versión, dispositivo y fecha.

En particular, la aprobación de una suite o de recorridos de perfilamiento no basta para cerrar estos issues si no se verifican sus criterios específicos.

## 6. Evidencias y trazabilidad

| Fuente | Qué acredita |
|---|---|
| [Reporte de defectos del backend · Sprint 2](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/wiki/Defectos-del-backend-Sprint-2) | Investigación técnica e impacto histórico que originaron ambos defectos |
| [Issue #145](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/145) | Evidencia transcrita de BE-01, causa, alcance y criterios de aceptación; estado abierto consultado |
| [Issue #146](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/146) | Evidencia transcrita de BE-02, endpoints, alcance y criterios de aceptación; estado abierto consultado |
| [Documentación de pruebas](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/blob/1641c87/docs/06-pruebas.md) | Procedimiento y limitaciones del entorno E2E documentados por el equipo |

Los archivos locales citados en el Sprint 2 no se convierten automáticamente en adjuntos públicos por mencionarlos aquí. Si se añaden nuevas evidencias, deben publicarse y comprobarse sus permisos antes de enlazarlas para los evaluadores.

## 7. Conclusión y pendientes

Los issues **#145 y #146 corresponden a los mismos defectos documentados en el Sprint 2**. En el Sprint 3 se mantiene su seguimiento porque siguen abiertos; no se presentan como defectos descubiertos nuevamente ni como fallos atribuibles al motor Docker.

La revisión del 23/11/2026 confirma el estado de seguimiento en GitHub. No aporta una nueva reproducción, no valida una corrección y no permite afirmar que todos los despliegues del backend tengan actualmente el mismo estado.

| Actividad | Estado |
|---|---|
| Relacionar BE-01 con #145 y BE-02 con #146 | Completada |
| Consultar estado de ambos issues y su milestone | Completada el 23/11/2026: abiertos, milestone 3 |
| Reproducir nuevamente los defectos en una base aislada | No realizado en esta actualización |
| Corregir BackVynils y enlazar la solución | Pendiente de validación y registro en los issues |
| Verificar los criterios de aceptación y publicar resultados | Pendiente |
| Publicar esta actualización en la Wiki del Sprint 3 | Pendiente |

Se continúa trabajando sobre los issues existentes. No es necesario crear otros dos issues por el cambio de sprint.
