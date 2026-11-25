# Reporte de exploración sistemática: Sprint 3

[Reporte de resultados](Reporte-de-exploracion-sistematica-Sprint-3) · [Recorrido y evidencias](Evidencias-de-exploracion-sistematica-Sprint-3) · [Análisis y limitaciones](Analisis-de-exploracion-sistematica-Sprint-3)

## 1. Objetivo y alcance

Documentar la exploración automática de MobileVynils realizada con Firebase Test Lab, mediante Robo. El recorrido se registra con acciones, capturas y un mapa de estados, como complemento de las pruebas E2E con Espresso y de las pruebas aleatorias con Monkey.

**Identificación de la evidencia:** el APK exportado tiene `versionName=2.0.0` y `versionCode=2`. Aunque aparecen pantallas y datos de prueba de HU15, esa numeración no permite presentarlo como la entrega 3.0.0. No se identificó un commit verificable del APK. Esta ejecución se conserva como antecedente. La validación de 3.0.0 está completada y documentada en la sección 7.

## 2. Entorno y configuración de la ejecución inicial (2.0.0)

| Campo | Valor registrado |
|---|---|
| Aplicación / paquete | MobileVynils / `co.edu.uniandes.vinilos` |
| APK utilizado | `vinilos-sprint3-robo-tunel.apk` |
| Versión | 2.0.0, código 2 |
| Fecha de creación de la ejecución | 19/11/2026, 23:12:07, Colombia (UTC−5) |
| Proyecto / matriz | `vinilos-3a62a` / `matrix-3r60lxhaj7suh` |
| Dispositivo de Test Lab | Google Pixel 5 (`redfin`) |
| Sistema | Android 11, API 30 |
| Configuración | `en_US`, orientación vertical |
| Actividad inicial | `co.edu.uniandes.vinilos.MainActivity` |
| Modalidad | Android Robo, `ROBO_VERSION_1`, iniciado desde Firebase Console |
| Tiempo configurado | 300 s |
| Duración del proceso informada por Firebase | 310 s |
| Duración del paso completo | 441.991 s; incluye operaciones adicionales al recorrido |
| Backend | Se utilizó un APK preparado para acceso por túnel; no se acredita aquí la versión ni el estado inicial de la base de datos |

Los relojes visibles en las capturas y Logcat corresponden al dispositivo remoto y no se interpretan como hora de Colombia.

## 3. Procedimiento documentado

1. Se cargó el APK en Firebase Test Lab y se inició una prueba Robo sobre el dispositivo indicado.
2. Robo exploró controles disponibles, navegación, roles, listas, detalles y formularios.
3. Se exportaron los metadatos, el registro de acciones, las capturas originales, el mapa, Logcat y el video.
4. Se contrastaron los resultados generales con `actions.json`, las capturas y los registros conservados.

`crawlscript.json` es un artefacto generado por la herramienta para describir el recorrido; no se presenta como un script escrito ni validado manualmente por el equipo.

## 4. Resultados

| Indicador | Resultado |
|---|---|
| Estado de la matriz | `FINISHED` |
| Resultado de Firebase | `SUCCESS` |
| Eventos presentes en `actions.json` | 101; todos con `executionResult=SUCCESS` |
| Eventos de toque / deslizamiento | 82 / 8 |
| Otros eventos | 4 lanzamientos, 3 Atrás, 3 Inicio y 1 espera |
| IDs de estado referenciados | 33; incluyen pantallas de sistema y variantes de una misma vista |
| Capturas originales | 33, numeradas de 0 a 32 |
| Cierres inesperados | No se encontró `FATAL EXCEPTION` en Logcat conservado |
| ANR de la aplicación | No se encontró `ANR in co.edu.uniandes.vinilos` en Logcat conservado |

Un evento exitoso significa que Robo pudo ejecutar la acción; no equivale a un criterio de aceptación aprobado. Los IDs de estado tampoco equivalen a 33 pantallas funcionales diferentes ni a un porcentaje de cobertura.

## 5. Evidencias y análisis

El [recorrido y las 33 capturas](Evidencias-de-exploracion-sistematica-Sprint-3) se consultan directamente en esta Wiki. El [análisis](Analisis-de-exploracion-sistematica-Sprint-3) detalla el alcance observado, las advertencias y los límites del recorrido.

La ejecución terminó sin un cierre o ANR identificado en la evidencia revisada. Se observaron consultas y formularios, pero no se acredita la finalización de las cuatro operaciones de escritura del Sprint 3 ni la cobertura completa de sus criterios de aceptación.

## 6. Trazabilidad de archivos

Los archivos de respaldo también se almacenan en el repositorio de esta Wiki; no es necesario acceder a Firebase para leer los resultados y las capturas.

| Archivo | Consulta |
|---|---|
| Metadatos resumidos | [JSON](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-3r60lxhaj7suh/metadatos.json) |
| Configuración y estado originales | [Matriz](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-3r60lxhaj7suh/matrix-3r60lxhaj7suh.json) · [Paso](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-3r60lxhaj7suh/steps-matrix-3r60lxhaj7suh.json) |
| Acciones | [actions.json](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-3r60lxhaj7suh/actions.json) |
| Recorrido generado | [crawlscript.json](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-3r60lxhaj7suh/crawlscript.json) |
| Registro original | [Logcat, 12.7 MB](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-3r60lxhaj7suh/logcat.txt) |
| Grabación original | [Video MP4, 46.2 MB](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-3r60lxhaj7suh/video.mp4) |
| Integridad de archivos publicados | [SHA-256](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-3r60lxhaj7suh/SHA256SUMS.txt) |

SHA-256 del APK original: `a7c08387a3eaecba351b38b8b11abdd51164036ea709b405771b571586d85b68`. El APK no se duplica en esta Wiki; su hash identifica el archivo ensayado.

## 7. Validación de la versión 3.0.0 — completada

Se ejecutó la exploración sistemática con Firebase Robo sobre **MobileVynils 3.0.0** y finalizó con **SUCCESS**. Con esta ejecución se cierra el seguimiento de exploración de la versión 3.0.0; la ejecución 2.0.0 y sus evidencias anteriores se conservan como antecedente.

| Campo | Evidencia verificada |
|---|---|
| Proyecto / matriz | `vinilosv3` / `matrix-p6bwsecf70boa` |
| Ejecución | `5649744902706047542` |
| Fecha | 23/11/2026, 20:15:01, Colombia (UTC−5) |
| APK / versión | `vinilos-v3.0.0.apk` / 3.0.0, código 4 |
| Dispositivo | Google Pixel 5 (`redfin`), Android 11 / API 30 |
| Configuración | `en_US`, vertical; Robo `ROBO_VERSION_1` |
| Tiempo configurado / proceso registrado | 300 s / 312 s |
| Estado / resultado | `FINISHED` / `SUCCESS` |
| Eventos exportados | 109; todos con `executionResult=SUCCESS` |
| Estados / capturas | 24 IDs de estado y 24 capturas originales, incluidos estados de carga y del sistema |
| Cierres inesperados / ANR | Sin `FATAL EXCEPTION` ni `ANR in co.edu.uniandes.vinilos` identificados en Logcat conservado |
| Procedencia del APK | Su SHA-256 coincide con el registro local de compilación desde `1641c8764e0d87f1a5b842d8a6cd3168cd3c0a07`, con ajuste local de versión a 3.0.0/código 4; build debug |

SHA-256 del APK descargado de esta ejecución: `bcffbe9536f297345dbf793f4e6ab59619afe7ede0336e64ae74000cfe98534f`.

El [mapa y las 24 capturas de 3.0.0](Evidencias-de-exploracion-sistematica-Sprint-3#5-evidencias-de-la-versión-300) y el [análisis actualizado](Analisis-de-exploracion-sistematica-Sprint-3#6-análisis-de-la-ejecución-300-y-cierre-del-seguimiento) están en esta Wiki. El resultado acredita la estabilidad del recorrido explorado, no cobertura total de las historias ni la aprobación automática de sus criterios funcionales.

Respaldo original en esta Wiki: [ejecución](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/ejecuciones.json), [matriz](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/matriz.json), [pasos](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/pasos.json), [acciones](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/actions.json), [recorrido](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/crawlscript.json), [Logcat](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/logcat.txt), [video](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/video.mp4), [procedencia de compilación](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/procedencia-compilacion.json) y [SHA-256 de archivos](https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/evidencias/exploracion-sistematica-sprint-3/matrix-p6bwsecf70boa/SHA256SUMS.txt).
