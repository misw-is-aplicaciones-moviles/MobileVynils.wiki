# Análisis de exploración sistemática: Sprint 3

[Reporte de resultados](Reporte-de-exploracion-sistematica-Sprint-3) · [Recorrido y evidencias](Evidencias-de-exploracion-sistematica-Sprint-3) · [Análisis y limitaciones](Analisis-de-exploracion-sistematica-Sprint-3)

## 1. Interpretación del resultado

Firebase informa `SUCCESS` para la matriz `matrix-3r60lxhaj7suh`. Los 101 eventos exportados también figuran como exitosos. En el Logcat conservado no se encontró `FATAL EXCEPTION` ni `ANR in co.edu.uniandes.vinilos`.

Esto respalda que el recorrido registrado terminó sin esos fallos identificables. No demuestra ausencia de fallos en otras condiciones ni valida automáticamente reglas de negocio, accesibilidad o desempeño.

## 2. Alcance funcional observado

| Área / historia | Evidencia observada | Límite de la conclusión |
|---|---|---|
| HU01 y HU02 | Catálogo, desplazamiento, detalles de álbum y enlace al artista | No sustituye sus casos E2E ni valida todos los datos |
| HU03 y HU04 | Filtros Todos/Músicos/Bandas y detalles de banda y músicos | Se acredita navegación explorada, no todos los errores o estados |
| HU05 y HU06 | Listado de coleccionistas y detalle de Jaime Monsalve | No se acredita escritura sobre la colección |
| HU07 | Formulario Nuevo álbum, desplazamiento y cancelación/cierre | No se acredita creación de un álbum |
| HU08 | Hoja Nueva canción y cancelación | No se acredita guardado de canción |
| HU09 | Comentario existente y botón Comentar visibles | No se acredita apertura y envío del formulario |
| HU15 | Botón Agregar álbum y selector Elegir álbum | No se acredita elección y confirmación de una asociación |
| HU10, HU12, HU13 y HU14 | No hay evidencia suficiente de sus operaciones de escritura | No se declaran cubiertas por esta ejecución |
| Roles y navegación | Ingreso con ambos roles, cambio de rol y retorno a Android | No constituye una revisión exhaustiva de permisos |

La galería muestra datos llamados «HU15 …». Su presencia no demuestra que Robo los haya creado ni que la aplicación ensayada corresponda al release 3.0.0.

## 3. Observaciones en los registros

| Observación | Evidencia | Interpretación y seguimiento |
|---|---|---|
| Recursos de imagen de prueba no disponibles | 120 líneas con `Load failed`; entre ellas, Glide intenta cargar `https://example.com/hu15.jpg` | Son líneas de registro, no 120 defectos ni recursos únicos. Verificar URLs de los datos de prueba y su efecto visual antes de abrir un defecto nuevo |
| Sockets sin etiqueta | 50 líneas con `UntaggedSocketViolation` | Advertencia de StrictMode; no equivale a ANR ni demuestra una escritura fallida. Revisar el etiquetado si se investiga |
| Salida a la pantalla de Android | Estado 16 y eventos BACK/HOME seguidos de lanzamiento | Esos eventos explican salidas del recorrido; no se clasifican por sí solos como cierres inesperados |
| Versión distinta a la candidata final | Metadatos: `versionName=2.0.0`, código 2 | Ejecutar Robo sobre el APK final 3.0.0 y registrar su hash y commit |

Fragmentos originales de Logcat (hora del dispositivo remoto):

```text
11-19 20:13:13.944 26064 26304 D StrictMode: StrictMode policy violation: android.os.strictmode.UntaggedSocketViolation: Untagged socket detected; use TrafficStats.setThreadSocketTag() to track all network usage
11-19 20:13:14.140 26064 26064 W Glide   : Load failed for [https://example.com/hu15.jpg] with dimensions [264x264]
```

Los conteos se obtuvieron buscando literalmente esos patrones en el archivo completo exportado. No son tasas de fallos ni métricas de rendimiento. Esta documentación no registra nuevos issues por estas observaciones sin una reproducción funcional que lo justifique.

## 4. Limitaciones

- Una ejecución, un dispositivo y una configuración: Pixel 5, API 30, vertical, `en_US`.
- 33 IDs de estado no representan 33 pantallas funcionales distintas. Incluyen cargas y pantallas del sistema.
- No se dispone de un denominador de pantallas/controles previstos para calcular un porcentaje verificable de cobertura.
- No se acredita el commit del APK ni la versión del backend o el estado inicial de sus datos.
- El archivo de acciones no contiene una validación independiente de las respuestas HTTP ni de la persistencia de cada escritura.
- Las capturas muestran formularios y selectores, pero no la finalización de las cuatro historias nuevas.
- Robo complementa Espresso, Monkey, la revisión de accesibilidad y el perfilamiento; esta ejecución no sustituye esas actividades.

## 5. Conclusión y seguimiento

Se conserva una ejecución exploratoria finalizada con resultado exitoso y evidencia de navegación por roles, consultas y algunos formularios. Hay advertencias de imágenes y sockets que deben interpretarse en su contexto. No se acredita cobertura funcional completa del Sprint 3 ni de la candidata 3.0.0.

- [x] Exportar metadatos, mapa, 33 capturas, acciones, Logcat y video.
- [x] Publicar el reporte y la evidencia en páginas del mismo repositorio de la Wiki.
- [x] Distinguir el resultado de Robo del cumplimiento de criterios de aceptación.
- [ ] Repetir la exploración sobre el APK final 3.0.0 con hash y commit identificados.
- [ ] Contrastar el nuevo recorrido con los flujos esperados y ampliar los que no se alcancen.
- [ ] Registrar como issues los defectos funcionales que se reproduzcan, si los hay.
