# Reporte de exploración sistemática: Sprint 3

[Reporte de resultados](Reporte-de-exploracion-sistematica-Sprint-3) · [Recorrido y evidencias](Evidencias-de-exploracion-sistematica-Sprint-3) · [Análisis y limitaciones](Analisis-de-exploracion-sistematica-Sprint-3)

## 1. Objetivo y alcance

Documentar la exploración automática de **MobileVynils 3.0.0** con Firebase Test Lab, mediante Robo. Se revisan el recorrido, las acciones, las capturas y los registros como complemento de las pruebas E2E con Espresso y las pruebas aleatorias con Monkey.

**Estado: completada.** Firebase informa **SUCCESS**. No se identificaron cierres inesperados ni ANR en los registros revisados del recorrido ejecutado.

## 2. Entorno y configuración

| Campo | Valor registrado |
|---|---|
| Aplicación / paquete | MobileVynils / `co.edu.uniandes.vinilos` |
| APK / versión | `vinilos-v3.0.0.apk` / **3.0.0**, código **4** |
| Tipo de compilación | Debug |
| Fecha de creación | 23/11/2026, 20:15:01, Colombia (UTC−5) |
| Proyecto / matriz | `vinilosv3` / `matrix-p6bwsecf70boa` |
| Ejecución | `5649744902706047542` |
| Dispositivo | Google Pixel 5 (`redfin`), Android 11 / API 30 |
| Configuración | `en_US`, orientación vertical |
| Actividad inicial | `co.edu.uniandes.vinilos.MainActivity` |
| Modalidad | Android Robo, `ROBO_VERSION_1`, iniciado desde Firebase Console |
| Tiempo configurado / proceso registrado | 300 s / 312 s |
| Duración del paso completo | 440.357 s; incluye operaciones adicionales al recorrido |
| Backend | Backend local accesible por túnel HTTPS; registro de preparación con datos sintéticos de semilla en contenedores exclusivos |
| Procedencia del APK | SHA-256 coincidente con el registro local de compilación desde `1641c8764e0d87f1a5b842d8a6cd3168cd3c0a07`, con ajuste local de versión a 3.0.0/código 4 |

SHA-256 del APK descargado de Firebase: `bcffbe9536f297345dbf793f4e6ab59619afe7ede0336e64ae74000cfe98534f`.

Los relojes de las capturas y Logcat corresponden al dispositivo remoto; no se interpretan como hora de Colombia. La procedencia identifica el código base y el ajuste local de versión, no un commit adicional de release.

## 3. Procedimiento

1. Cargar el APK en Firebase Test Lab e iniciar Robo sobre el dispositivo indicado.
2. Permitir la exploración de controles, roles, listas, detalles, formularios y navegación.
3. Exportar los metadatos, acciones, capturas originales, mapa, Logcat y video.
4. Contrastar el resultado general con el recorrido y los registros conservados.

`crawlscript.json` es el artefacto de recorrido generado por la herramienta; no se presenta como un script escrito por el equipo.

## 4. Resultados

| Indicador | Resultado |
|---|---|
| Estado / resultado de Firebase | `FINISHED` / **`SUCCESS`** |
| Eventos exportados | **109**, todos con `executionResult=SUCCESS` |
| Toques / deslizamientos / otros eventos | 86 / 5 / 18 |
| IDs de estado referenciados | **24**, incluidos estados de carga y pantallas del sistema |
| Capturas originales | **24**, numeradas de 0 a 23 |
| Cierres inesperados | Sin `FATAL EXCEPTION` en Logcat conservado |
| ANR de la aplicación | Sin `ANR in co.edu.uniandes.vinilos` en Logcat conservado |

Un evento exitoso indica que Robo ejecutó la acción; no equivale a un criterio de aceptación aprobado. Los estados no representan necesariamente pantallas funcionales diferentes ni un porcentaje de cobertura.

## 5. Conclusión

La exploración sistemática de **3.0.0 está realizada, exportada y documentada**. El recorrido finalizó correctamente, sin cierres inesperados ni ANR identificados en los registros revisados. Incluyó roles, consultas, navegación y apertura/cancelación de formularios.

El [recorrido y las 24 capturas](Evidencias-de-exploracion-sistematica-Sprint-3) y el [análisis de hallazgos y limitaciones](Analisis-de-exploracion-sistematica-Sprint-3) se consultan directamente en esta Wiki. No se declara cobertura exhaustiva ni ejecución completa de todas las operaciones de escritura.

## 6. Trazabilidad de archivos

Los archivos originales se almacenan en el repositorio de esta Wiki. No se requiere acceder a Firebase para consultar el reporte y las capturas.

| Archivo | Consulta |
|---|---|
| Metadatos originales | [Ejecución](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/ejecuciones.json) · [Matriz](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/matriz.json) · [Pasos](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/pasos.json) |
| Acciones y recorrido | [actions.json](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/actions.json) · [crawlscript.json](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/crawlscript.json) |
| Registro | [Logcat](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/logcat.txt) |
| Grabación | [Video MP4](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/video.mp4) |
| Procedencia de compilación | [Registro de compilación](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/procedencia-compilacion.json) |
| Integridad | [SHA-256 de los archivos](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/SHA256SUMS.txt) |
