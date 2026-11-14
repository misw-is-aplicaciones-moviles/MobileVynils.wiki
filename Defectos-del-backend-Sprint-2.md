# Defectos del backend · Sprint 2

**Proyecto:** MobileVynils / BackVynils  
**Fecha de verificación:** 14/11/2026  
**Estado:** dos defectos confirmados; correcciones pendientes.  
**Página de Wiki:** `Defectos-del-backend-Sprint-2`.

## 1. Objetivo y alcance

Documentar dos defectos de BackVynils que afectan la preparación y limpieza de las pruebas E2E de MobileVynils. Se contrastaron los resultados de ejecuciones anteriores con el código fuente, el código compilado del contenedor activo, consultas a PostgreSQL y el comportamiento del ORM instalado.

La última verificación fue **de solo lectura**: no se ejecutaron POST ni DELETE, no se consumieron valores de secuencias mediante `nextval`, no se ajustaron secuencias y no se reiniciaron ni eliminaron contenedores o datos. Las consultas con TypeORM utilizaron una conexión con `default_transaction_read_only=on`.

No se reprodujo una nueva escritura fallida ni una eliminación real durante esta revisión. Los errores HTTP y de limpieza citados provienen de registros anteriores; la condición actual de las secuencias y la selección incorrecta de asociaciones sí se comprobaron nuevamente.

## 2. Entorno verificado

| Elemento | Valor observado |
|---|---|
| API | BackVynils, disponible en `http://localhost:3000/` |
| Contenedor de aplicación | `backvynils-web-1` |
| Contenedor de base de datos | `backvynils-db-1` |
| Imagen de PostgreSQL | `postgres:17` |
| ORM dentro del contenedor de aplicación | TypeORM `0.2.21` |
| Repositorio local inspeccionado | BackVynils, rama `master`, commit `7178f83662022904dc9e88b8a2292568954b56cf` |
| Persistencia PostgreSQL | Directorio `BackVynils/pgdata` montado en `/var/lib/postgresql/data` |

El commit identifica el repositorio local inspeccionado; no constituye, por sí solo, una identificación del commit con el que se construyó la imagen Docker. Se inspeccionó también el código compilado del servicio en ejecución para comprobar la lógica relevante.

## 3. Resumen de los defectos

Los identificadores siguientes son locales a este documento; no son números de issues de GitHub.

| ID | Defecto | Impacto | Estado |
|---|---|---|---|
| BE-01 | Secuencia de IDs de álbumes desalineada con los registros existentes | Creación de álbumes puede fallar con HTTP 500 por clave duplicada; bloquea preparación de pruebas | Confirmado; pendiente de corrección |
| BE-02 | Selección de asociaciones sin filtro antes de eliminarlas | Puede eliminar un vínculo ajeno y conservar el solicitado; altera los datos de otras pruebas | Confirmado en selección y código; sin ejecutar una nueva eliminación |

## 4. BE-01 · Creación de álbumes falla por secuencia de IDs desalineada

### 4.1. Comportamiento esperado

Crear un álbum válido mediante `POST /albums` debe asignar un identificador disponible y conservar los álbumes existentes.

### 4.2. Evidencia observada

La revisión de PostgreSQL produjo el siguiente estado:

| Dato | Valor |
|---|---:|
| `album_id_seq.last_value` | 101 |
| `album_id_seq.is_called` | `true` |
| Incremento de la secuencia | 1 |
| Caché de la secuencia | 1 |
| Próximo ID calculado, sin consumir la secuencia | 102 |
| Máximo ID en `album` | 103 |
| Cantidad de álbumes | 43 |

Los siguientes registros ya ocupan los IDs que la secuencia alcanzará:

| ID | Álbum |
|---|---|
| 100 | Buscando América |
| 101 | Poeta del pueblo |
| 102 | A Night at the Opera |
| 103 | A Day at the Races |

Los logs históricos de la aplicación contienen:

```text
duplicate key value violates unique constraint "PK_58e0b4b8a31bb897e6959fe3206"
```

Se consultó `pg_constraint` y se confirmó que esa restricción corresponde a la tabla `album`.

En una ejecución E2E previa, dos casos de `TrackCreateScreenTest` fallaron al preparar sus datos:

```text
POST /albums para preparar "Tracks 1794373033850" expected:<200> but was:<500>
POST /albums para preparar "Tracks 1794373034303" expected:<200> but was:<500>
```

Estos fallos ocurrieron al crear el álbum de preparación; no demuestran un defecto en el guardado de canciones de la aplicación Android.

### 4.3. Causa comprobada

`Album.id` utiliza `@PrimaryGeneratedColumn()`. El servicio crea un álbum sin asignar manualmente su ID y lo guarda con el repositorio.

La semilla `sql/data.sql` inserta álbumes con IDs explícitos `100` a `103`, pero no incluye un ajuste de sus secuencias. Además, sus sentencias `DELETE` no reinician dichas secuencias. El estado actual confirma que la generación automática puede alcanzar un ID ya ocupado.

Esto explica por qué el backend puede funcionar durante varias creaciones y fallar posteriormente. Reiniciar los contenedores conservando `pgdata` no elimina el estado persistente; recrear y sembrar una base limpia sin corregir la gestión de secuencias puede volver a introducir el riesgo.

### 4.4. Cómo verificar la condición sin modificar datos

Ejecutar desde el entorno que tenga acceso al contenedor PostgreSQL:

```bash
docker exec -i backvynils-db-1 psql -U postgres -d vinyls -X <<'SQL'
BEGIN READ ONLY;

SELECT
    s.last_value,
    s.is_called,
    q.seqincrement,
    CASE
        WHEN s.is_called THEN s.last_value + q.seqincrement
        ELSE s.last_value
    END AS siguiente_id_calculado
FROM album_id_seq s
CROSS JOIN pg_sequence q
WHERE q.seqrelid = 'album_id_seq'::regclass;

SELECT MAX(id) AS maximo_id, COUNT(*) AS cantidad
FROM album;

SELECT id, name
FROM album
WHERE id BETWEEN 100 AND 103
ORDER BY id;

COMMIT;
SQL
```

Este procedimiento no ejecuta `nextval` ni crea registros. Los valores podrán cambiar si otra ejecución modifica el backend.

### 4.5. Archivos relacionados y corrección propuesta

- `BackVynils/sql/data.sql`: inserción de IDs explícitos y ausencia de ajuste de secuencias.
- `BackVynils/src/album/album.entity.ts`: ID generado automáticamente.
- `BackVynils/src/album/album.service.ts`: método `create()`.

**Corrección propuesta, no aplicada:** establecer una política consistente de carga de semillas y sincronización de secuencias, verificando todas las entidades sembradas con IDs explícitos. La revisión actual confirmó el estado concreto de álbumes; no se afirma que todas las demás secuencias estén fallando.

**Criterio de aceptación:** en un backend aislado, sembrar la base y crear suficientes álbumes válidos para atravesar los IDs reservados por la semilla, sin claves duplicadas ni sobrescrituras. Verificar también la política definida para volver a cargar la semilla.

## 5. BE-02 · Eliminación de asociaciones puede seleccionar un vínculo ajeno

### 5.1. Comportamiento esperado

Eliminar una asociación debe afectar únicamente el par solicitado y conservar todas las asociaciones ajenas. Si el vínculo no existe, debe responder según el contrato definido, sin eliminar otro registro.

### 5.2. Endpoints afectados por la lógica inspeccionada

```text
DELETE /collectors/:collectorId/albums/:albumId
DELETE /prizes/:prizeId/musicians/:musicianId
DELETE /prizes/:prizeId/bands/:bandId
```

Las rutas de músicos y bandas utilizan el mismo método de eliminación de asociaciones de premios.

### 5.3. Causa y comportamiento comprobados

El servicio de coleccionistas busca el vínculo de esta manera:

```typescript
const collectoralbum = await this.collectorAlbumRepository.findOne({
    where: { collectorId, albumId },
    relations: ["album"]
});

return await this.collectorAlbumRepository.remove(collectoralbum);
```

El servicio de premios utiliza el mismo patrón:

```typescript
const performerprize = await this.performerPrizeRepository.findOne({
    where: { prizeId, performerId },
    relations: ["performer"]
});

return await this.performerPrizeRepository.remove(performerprize);
```

En las entidades, las propiedades mapeadas son las relaciones `collector`, `album`, `prize` y `performer`. Los nombres `collectorId`, `albumId`, `prizeId` y `performerId` corresponden a columnas de base de datos, pero no están declarados como propiedades independientes de esas entidades.

Se comprobó con **TypeORM 0.2.21 del contenedor activo** que el filtro por esos objetos genera una consulta sin `WHERE` y sin parámetros de filtrado. Al ejecutar únicamente la lectura del repositorio, con la base en modo de solo lectura, se obtuvieron estos resultados:

| Consulta solicitada | Vínculo que debía seleccionar | Vínculo realmente seleccionado |
|---|---|---|
| Coleccionista 13 / álbum 39 | Asociación ID 12: coleccionista 13 / álbum 39 | Asociación ID 11: coleccionista 12 / álbum 38 |
| Premio 101 / artista 101 | Asociación ID 101: premio 101 / artista 101 | Asociación ID 100: premio 100 / artista 100 |

El vínculo solicitado existía en ambos ejemplos. La selección de otro registro demuestra que los parámetros no están restringiendo la consulta.

**No debe asumirse que siempre seleccionará el mismo registro:** una consulta sin filtro ni orden no garantiza cuál devolverá. El problema es que el servicio pasa posteriormente esa selección incorrecta a `remove()`.

### 5.4. Impacto en las pruebas

La ejecución E2E anterior conserva cuatro fallos de limpieza:

```text
DELETE /collectors/11/albums/37 no quitó ese álbum
DELETE /collectors/13/albums/39 no quitó ese álbum
DELETE /collectors/14/albums/41 no quitó ese álbum
DELETE /collectors/18/albums/45 no quitó ese álbum
```

Este defecto puede:

- Dejar los datos creados por una prueba sin limpiar.
- Eliminar asociaciones de otras pruebas o de la semilla.
- Provocar fallos posteriores en cadena y dependencia del orden de ejecución.

La última revisión **no ejecutó un DELETE**: confirmó la selección incorrecta y la llamada posterior a `remove()` en el código. No se atribuye un borrado concreto adicional a esta verificación.

### 5.5. Archivos relacionados y corrección propuesta

- `BackVynils/src/collectoralbum/collectoralbum.entity.ts`.
- `BackVynils/src/collectoralbum/collectoralbum.service.ts`: `deleteAlbumCollector()`.
- `BackVynils/src/performerprize/performerprize.entity.ts`.
- `BackVynils/src/performerprize/performerprize.service.ts`: `deletePrizePerformer()`.
- Controladores de ambos módulos, que conectan las rutas con esos métodos.

**Corrección propuesta, no aplicada:** filtrar mediante propiedades/relaciones reconocidas por el ORM o una consulta explícita que restrinja ambas claves. Verificar el SQL generado, manejar la ausencia del vínculo y revisar otros métodos que reutilicen el mismo patrón, como la actualización de álbumes de coleccionista.

**Criterios de aceptación, sobre una base aislada:**

1. Crear dos asociaciones diferentes y eliminar la segunda: la primera permanece intacta.
2. Comprobar que el vínculo solicitado desaparece y que el resto de asociaciones no cambia.
3. Intentar eliminar un par inexistente cuyos extremos sí existen: no se elimina ningún vínculo ajeno.
4. Cubrir coleccionista–álbum, premio–músico y premio–banda.
5. Ejecutar los escenarios en órdenes distintos y con IDs generados diferentes de los de la semilla.

Por el riesgo de afectar datos ajenos, este defecto merece prioridad alta de investigación y corrección.

## 6. Relación con los resultados E2E

En la ejecución histórica de interfaz sobre Huawei P20 se registraron **91 pruebas: 83 exitosas y 8 fallidas**.

| Grupo de fallos | Cantidad | Interpretación |
|---|---:|---|
| Limpieza de asociaciones coleccionista–álbum | 4 | Relacionados con BE-02 |
| Preparación de álbumes mediante POST con HTTP 500 | 2 | Coherentes con BE-01 y los errores de clave duplicada conservados |
| Interacción de Espresso / inyección de eventos | 2 | No atribuidos a estos defectos del backend |

No deben presentarse los ocho fallos como una única falla de la app Android, del backend o de Docker.

Los resultados históricos locales se encuentran en:

```text
reports/e2e-huawei-p20/suite-interfaz-completa/resumen.json
reports/e2e-huawei-p20/suite-interfaz-completa/resultados/TEST-EML-L09 - 10.xml
```

**Publicación de evidencias:** estas rutas identifican archivos locales; no son enlaces públicos ni se ha comprobado que estén publicados en la Wiki. Antes de enlazarlos para otros integrantes, subirlos al mecanismo acordado y comprobar el acceso. Los logs del contenedor usados en la revisión tampoco cuentan todavía con un enlace público en esta página.

## 7. Conclusión y seguimiento

Se confirmaron **dos causas independientes**: desalineación de la secuencia de álbumes y filtros de asociaciones que el ORM no aplica antes de eliminar. La evidencia no apunta a un fallo del motor Docker. Reiniciar o limpiar el entorno no constituye una corrección de ambos defectos.

En el último perfilamiento se reutilizaron álbumes y coleccionistas reservados, sin crear nuevos álbumes ni limpiar asociaciones mediante DELETE. Esto permitió completar los recorridos, pero **no corrigió los defectos del backend**.

| Actividad | Estado |
|---|---|
| Verificar secuencia e IDs ocupados | Completada, solo lectura |
| Verificar restricción de los errores históricos | Completada |
| Confirmar filtros y selección con ORM del contenedor | Completada, solo lectura |
| Ejecutar nuevas escrituras o eliminaciones para reproducción destructiva | No realizado en esta revisión |
| Corregir el backend | Pendiente |
| Validar correcciones en un entorno aislado | Pendiente |
| Crear issues de seguimiento en BackVynils | Pendiente de registrar/enlazar |
| Publicar evidencias accesibles para el equipo | Pendiente |

Se recomienda registrar un issue por defecto en BackVynils y enlazarlos desde esta página. No se han creado issues ni aplicado correcciones como parte de esta verificación.
