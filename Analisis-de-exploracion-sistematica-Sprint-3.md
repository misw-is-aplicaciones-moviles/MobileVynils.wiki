# Análisis de exploración sistemática: Sprint 3

[Reporte de resultados](Reporte-de-exploracion-sistematica-Sprint-3) · [Recorrido y evidencias](Evidencias-de-exploracion-sistematica-Sprint-3) · [Análisis y limitaciones](Analisis-de-exploracion-sistematica-Sprint-3)

## 1. Interpretación del resultado

Firebase informa **SUCCESS** para la matriz `matrix-p6bwsecf70boa`, ejecutada el 23/11/2026 sobre **MobileVynils 3.0.0**, código 4. Los 109 eventos exportados también figuran como exitosos. No se identificaron `FATAL EXCEPTION` ni `ANR in co.edu.uniandes.vinilos` en Logcat conservado.

El resultado respalda la estabilidad del recorrido ejecutado; no valida automáticamente todas las reglas de negocio, la accesibilidad o el desempeño.

## 2. Alcance funcional observado

| Área / historia | Evidencia observada | Límite de la conclusión |
|---|---|---|
| HU01 y HU02 | Catálogo, detalles de álbum, canciones y comentarios existentes; enlaces a artistas | No sustituye todos sus casos E2E ni valida cada dato |
| HU03 y HU04 | Listado, filtros Todos/Músicos/Bandas, detalle de Queen y Rubén Blades y navegación hacia álbumes | No acredita todos los estados de error |
| HU05 y HU06 | Listado y detalles de Manolo Bellon y Jaime Monsalve; navegación hacia un álbum de colección | No acredita escrituras sobre la colección |
| HU07 | Apertura del formulario Nuevo álbum y cancelación | No acredita creación de un álbum |
| HU08 | Apertura de Nueva canción y cancelación | No acredita guardado de una canción |
| HU09 | Comentarios existentes y acción Comentar visibles | No acredita publicación de un comentario |
| HU10, HU12, HU13, HU14 y HU15 | Se observan detalles y algunas acciones de gestión disponibles para Coleccionista | No hay evidencia suficiente para declarar completadas sus operaciones de escritura |
| Roles y navegación | Ingreso con ambos roles, cambio de rol, cambios de pestaña y retorno a Android | No constituye una revisión exhaustiva de permisos |

## 3. Observaciones

| Observación | Evidencia | Interpretación |
|---|---|---|
| Fallos de carga de imágenes | **49 líneas** con `Load failed` | Son líneas del registro, no 49 defectos ni recursos únicos. Por sí solas no acreditan el efecto funcional de cada fallo |
| Sockets sin etiqueta | **24 líneas** con `UntaggedSocketViolation` | Advertencia de StrictMode; no equivale a ANR ni demuestra una escritura fallida |
| Pantallas del sistema | Estados 0 y 7; eventos de navegación y relanzamiento | No se clasifican por sí solos como cierres inesperados |

Los conteos provienen de búsquedas literales en el Logcat original. No son tasas de fallos ni métricas de rendimiento. No se confirmó un nuevo defecto funcional mediante esta exploración y no se generaron nuevos issues por estas observaciones.

## 4. Limitaciones

- Se ejecutó una configuración: Pixel 5, API 30, vertical y `en_US`.
- Los 24 estados incluyen cargas y pantallas del sistema; no equivalen a 24 pantallas funcionales distintas.
- No se dispone de un denominador verificable para calcular el porcentaje de cobertura.
- No se acredita la finalización de las cuatro escrituras nuevas de HU09, HU10, HU12 y HU15 ni la persistencia de cada operación mediante este registro.
- La procedencia de compilación identifica el código base y el ajuste local de versión. No se extrapola el resultado a commits posteriores ni se identifica el commit del backend.
- Robo complementa Espresso, Monkey, la revisión de accesibilidad y el perfilamiento; no los sustituye.

## 5. Conclusión y cierre

La exploración sistemática de **3.0.0 está completada y documentada**, con resultado **SUCCESS**, mapa, 24 capturas, acciones, Logcat y video publicados en esta Wiki. En el recorrido revisado no se identificaron cierres inesperados ni ANR. Los límites de cobertura y las advertencias están documentados en las secciones anteriores.

- [x] Ejecutar Robo sobre el APK 3.0.0 e identificar versión, hash y procedencia.
- [x] Exportar y publicar metadatos, mapa, 24 capturas, acciones, Logcat y video.
- [x] Contrastar el recorrido y documentar su alcance y limitaciones.
- [x] Revisar los registros y distinguir advertencias de defectos funcionales confirmados.

[Reporte y trazabilidad](Reporte-de-exploracion-sistematica-Sprint-3) · [Mapa y capturas](Evidencias-de-exploracion-sistematica-Sprint-3).
