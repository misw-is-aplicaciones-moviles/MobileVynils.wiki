# Reporte de exploración sistemática: Sprint 3

[Reporte de resultados](Reporte-de-exploracion-sistematica-Sprint-3) · [Recorrido y evidencias](Evidencias-de-exploracion-sistematica-Sprint-3) · [Análisis y limitaciones](Analisis-de-exploracion-sistematica-Sprint-3)

## 1. Objetivo y alcance

Documentar la exploración automática de MobileVynils realizada con Firebase Test Lab, mediante Robo. El recorrido se registra con acciones, capturas y un mapa de estados, como complemento de las pruebas E2E con Espresso y de las pruebas aleatorias con Monkey.

**Identificación de la evidencia:** el APK exportado tiene `versionName=2.0.0` y `versionCode=2`. Aunque aparecen pantallas y datos de prueba de HU15, esa numeración no permite presentarlo como la entrega 3.0.0. No se identificó un commit verificable del APK. Esta ejecución aporta evidencia exploratoria durante el Sprint 3; queda pendiente ejecutar y documentar la versión candidata final.

## 2. Entorno y configuración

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

El [recorrido y las 33 capturas](Evidencias-de-exploracion-sistematica-Sprint-3) se consultan directamente en esta Wiki. El [análisis](Analisis-de-exploracion-sistematica-Sprint-3) detalla el alcance observado, las advertencias y las validaciones pendientes.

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
