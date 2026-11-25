# Acta Reunión Semana 8

## Acta de reunión: Planeación semanal

**Proyecto:** App Vinilos

**Curso:** Ingeniería de Software para Aplicaciones Móviles

**Fecha:** Martes, 24 de noviembre de 2026

**Iteración:** Sprint 3 (cierre)

**Periodo:** 23 al 29 de noviembre de 2026

## 1. Participantes (Equipo 3)

- Daniela Mesa Muñoz
- Yoimar Moreno Bertel
- Jhon Jairo Rincón Castro
- Manfred Ariel Martínez Bastos

## 2. Objetivo de la semana

Cerrar el Sprint 3 terminando las actividades que quedaron pendientes de la semana 7: completar las pruebas aleatorias, revisar el reporte de accesibilidad, completar el perfilamiento de la aplicación en todos los dispositivos y realizar el cierre del sprint y del avance semanal.

Se priorizará terminar primero las actividades técnicas (pruebas aleatorias y perfilamiento) para disponer de tiempo suficiente para consolidar evidencias, actualizar la Wiki y publicar el avance antes del cierre de la entrega, el viernes 27 de noviembre.

## 3. Pendientes heredados de la semana 7

- Pruebas aleatorias en ejecución, sin terminar.
- Mejoras de accesibilidad terminadas; queda pendiente revisar el reporte.
- Perfilamiento realizado de forma parcial; falta cubrir todos los dispositivos.
- Cierre formal del Sprint 3 y del avance semanal.

## 4. Actividades de la semana

### Pruebas aleatorias

- Terminar la ejecución de las pruebas aleatorias sobre la aplicación con las cuatro historias de usuario integradas.
- Registrar la configuración utilizada en cada ejecución (número de eventos, semilla y dispositivo) para que los resultados sean reproducibles.
- Analizar los fallos y cierres inesperados encontrados y registrarlos como defectos.
- Corregir los defectos y volver a ejecutar las pruebas para confirmar las correcciones.
- Consolidar las evidencias (registros, capturas y resultados) en la Wiki.

### Accesibilidad

- Revisar el reporte de accesibilidad y verificar que refleje las mejoras aplicadas y la comparación antes y después.
- Confirmar que el reporte esté publicado y enlazado en la Wiki.

### Perfilamiento

- Completar el perfilamiento de la aplicación en todos los dispositivos definidos para el proyecto.
- Ejecutar los mismos escenarios de uso en cada dispositivo para que los resultados sean comparables.
- Medir y registrar el consumo de CPU, memoria y red en cada escenario.
- Consolidar los resultados en una tabla comparativa por dispositivo y redactar el análisis correspondiente.
- Identificar problemas de rendimiento y proponer o aplicar las mejoras necesarias.

### Cierre del Sprint 3

- Verificar que las cuatro historias de usuario estén terminadas, integradas y probadas.
- Sincronizar las ramas `develop` y `main` siguiendo GitFlow y generar la versión de cierre del sprint.
- Actualizar el reporte de horas y el seguimiento de actividades en el documento compartido.
- Revisar los entregables y criterios de evaluación de la tercera entrega.

### Cierre del avance semanal

- [x] Revisar el avance publicado de la semana 7.
- [x] Verificar burndown, análisis, retrospectiva, estrategia, arquitectura y evidencia de reunión.
- [x] Registrar el avance de las cuatro HU y los resultados de las pruebas ya ejecutadas.
- [x] Registrar pendientes y bloqueos de la semana 8 con responsable y fecha.
- [ ] Comprobar los enlaces y publicar antes de las 11:59 p. m., hora Colombia, del viernes 27 de noviembre (fecha máxima oficial).

## 5. Temas por revisar durante la semana

- Resultados de las pruebas aleatorias y estado de los defectos encontrados.
- Lista de dispositivos y métricas para completar el perfilamiento.
- Revisión del reporte de accesibilidad.
- Sincronización de las ramas `main` y `develop` para el cierre del sprint.
- Retroalimentación de las entregas anteriores disponible en la plataforma del curso.

## 6. Seguimiento

- **Martes, 24 de noviembre:** Planeación semanal y revisión del avance publicado de la semana 7.
- **Miércoles, 25 de noviembre:** Pruebas aleatorias terminadas, revisión del reporte de accesibilidad y avance del perfilamiento.
- **Jueves, 26 de noviembre:** Perfilamiento completo en todos los dispositivos, cierre del Sprint 3, consolidación de evidencias y actualización de la Wiki.
- **Viernes, 27 de noviembre:** Fecha límite. Revisión final de entregables y enlaces, y publicación del avance antes de las 11:59 p. m., hora Colombia, cuando cierra la entrega.

## 7. Resultado esperado

A más tardar el viernes 27 de noviembre, se espera contar con las pruebas aleatorias terminadas y sus defectos corregidos, el reporte de accesibilidad revisado, y el perfilamiento completo en todos los dispositivos con su análisis comparativo.

Asimismo, dejar cerrado el Sprint 3, con las cuatro historias de usuario integradas, las ramas sincronizadas y el reporte de horas actualizado.

Finalmente, publicar el avance semanal con los enlaces verificados antes de las 11:59 p. m., hora Colombia, del viernes 27 de noviembre, consolidando la documentación de la **tercera entrega del proyecto App Vinilos**.

## 8. Cierre de la semana

**Actualizado el miércoles 25 de noviembre de 2026.**

| Actividad | Estado | Evidencia |
|---|---|---|
| Pruebas aleatorias | ✅ Terminadas | Monkey con tres semillas sobre el APK `3.0.0b`. La primera ejecución encontró un cierre al navegar del catálogo al detalle; se corrigió en el PR #180 y la segunda ejecución pasó sin cierres. [Informe de pruebas aleatorias](Reporte-de-reconocimiento-aleatorio-Sprint-3) |
| Reporte de accesibilidad | ✅ Revisado y publicado | Mejoras integradas en el PR #178 y hallazgos registrados en los issues #158 a #176. [Reporte de accesibilidad](Revision-de-accesibilidad) |
| Perfilamiento | ✅ Completo en los tres dispositivos | Redmi Note 13 Pro (Android 15), Huawei P20 (Android 10) y emulador API 21 (Android 5.0): 140 escenarios, con análisis consolidado, optimizaciones, mejoras y trade-offs. [Reporte de perfilamiento](Reporte-de-perfilamiento-de-desempeño-Sprint-3) |
| Seguimiento del Sprint 3 | ✅ Actualizado | [Sprint 3](Sprint-3) y [Milestone 3](MILESTONE_3) |

### Pendientes para el cierre de la entrega (viernes 27 de noviembre)

- Sincronizar `develop` con `main`, publicar el release 3.0.0 con su tag y dejar el APK final en `main`.
- Registrar como issues el cierre encontrado en las pruebas aleatorias (ya corregido en el PR #180) y el defecto de la hoja «Comentar álbum» en API 21 identificado en el perfilamiento.
- Repetir la exploración sistemática con Firebase Robo sobre el APK final 3.0.0; la ejecución publicada corresponde al APK 2.0.0.
- Actualizar la página del APK de avance y la Home con el enlace al release final.
- Comprobar los enlaces de la Wiki y publicar antes de las 11:59 p. m., hora Colombia.
