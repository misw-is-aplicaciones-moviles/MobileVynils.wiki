# Burndown Chart y reflexión del Sprint 2

## 1. Resumen del sprint

Para el segundo sprint planeamos implementar siete historias de usuario relacionadas con la consulta y detalle de artistas y coleccionistas, la creación y asignación de premios, y la asociación de álbumes a coleccionistas. Además, continuamos utilizando la estructura técnica y los mecanismos de pruebas establecidos en el Sprint 1.

A partir de la experiencia de la primera iteración, aumentamos el alcance de 16 a 29 puntos de historia, incorporando las historias HU13, HU14 y HU11 del backlog alterno. Para cada historia organizamos actividades de diseño técnico, datos, interfaz de usuario, pruebas unitarias, pruebas E2E y pruebas de API.

| Dato | Valor |
|---|---|
| Periodo | 02/11/2026 – 15/11/2026 (2 semanas) |
| Historias planeadas | 7 (HU03, HU04, HU05, HU06, HU13, HU14, HU11) |
| Historias completadas | 7 |
| Puntos de historia planeados | 29 |
| Puntos de historia completados | 29 |
| Tareas | 42 (6 por historia) |
| Horas estimadas | 80,5 h |
| Horas reales | 68,4 h |
| Desviación total | −12,1 h (−15,0 %) |
| Fecha de cierre real registrada | 09/11/2026 (6 días antes del fin del sprint) |

**Velocidad del Sprint 2: 29 puntos de historia.**

> **Nota sobre el alcance de los datos:** las 42 tareas del registro proporcionado están marcadas como completadas. Los 29 puntos corresponden al alcance previsto para las siete historias, según la planeación del Sprint 2. La fecha de cierre corresponde a la última fecha de finalización registrada en las tareas, no necesariamente a la fecha de aceptación formal o de entrega.

## 2. Gráfica de Burn Down

<p align="center">
  <img width="80%" alt="Burndown Chart del Sprint 2" src="https://github.com/user-attachments/assets/fda01e74-2632-4c92-92e8-a74cd9bfb4df" />
</p>

Para construir la gráfica utilizamos las horas estimadas de las tareas y sus fechas de cierre en el tablero del proyecto. Esto nos permite comparar el avance esperado con el avance registrado durante la iteración.

- **Eje X (Fecha):** días del sprint.
- **Eje Y (Horas estimadas pendientes):** horas estimadas de trabajo pendiente.
- **Línea azul (avance ideal):** representa una disminución constante de las 80,5 horas planeadas, aproximadamente 6,2 horas por día, hasta llegar a cero.
- **Línea naranja (avance registrado):** representa las horas estimadas de las tareas que permanecían abiertas en el tablero cada día. No representa las horas reales utilizadas.

| Fecha | Tareas cerradas ese día | Horas pendientes según avance registrado | Horas pendientes (ideal) |
|---|---|---:|---:|
| 02/11 – 03/11 | 0 | 80,5 | 80,5 → 74,3 |
| 04/11 | 12 (HU03 y HU04 completas) | 56,5 | 68,1 |
| 05/11 | 12 (HU05 y HU14 completas) | 34,5 | 61,9 |
| 06/11 – 08/11 | 0 | 34,5 | 55,7 → 43,3 |
| 09/11 | 18 (HU06, HU13 y HU11 completas) | 0,0 | 37,2 |
| 10/11 – 15/11 | 0 | 0,0 | 31,0 → 0,0 |

*Los valores ideales están redondeados a una cifra decimal. La disminución de las horas pendientes se calcula con el esfuerzo **estimado** de las tareas cerradas, mientras que las horas reales se analizan en la siguiente sección.*

## 3. Comparación entre lo planeado y lo ejecutado

Además del avance registrado en el Burn Down Chart, comparamos las horas que estimamos durante la planeación con las horas que realmente dedicamos a cada actividad. Esto nos permite identificar qué tan acertadas fueron nuestras estimaciones y contar con una referencia para los siguientes sprints.

### Por historia de usuario

| Grupo | Puntos | Estimado (h) | Real (h) | Desviación (h) | Desviación (%) |
|---|---:|---:|---:|---:|---:|
| HU03 · Consultar catálogo de artistas | — | 12,0 | 7,1 | −4,9 | −40,8 % |
| HU04 · Consultar detalle de un artista | — | 12,0 | 12,0 | 0,0 | 0,0 % |
| HU05 · Consultar catálogo de coleccionistas | — | 8,0 | 8,0 | 0,0 | 0,0 % |
| HU06 · Consultar detalle de un coleccionista | — | 11,5 | 9,6 | −1,9 | −16,5 % |
| HU13 · Crear un premio | — | 11,0 | 8,2 | −2,8 | −25,5 % |
| HU14 · Asignar un premio a un artista | — | 14,0 | 14,0 | 0,0 | 0,0 % |
| HU11 · Agregar un álbum a un coleccionista | — | 12,0 | 9,5 | −2,5 | −20,8 % |
| **Total** | **29** | **80,5** | **68,4** | **−12,1** | **−15,0 %** |

*La columna de puntos por historia se deja sin desagregar porque el registro de actividades recibido incluye horas y fechas, pero no contiene los puntos individuales asignados a cada HU. Se conserva el total de 29 puntos de la planeación del sprint.*

### Por tipo de tarea (solo historias de usuario)

| Tipo | Estimado (h) | Real (h) | Desviación (%) |
|---|---:|---:|---:|
| -01 Diseño técnico | 7,0 | 6,1 | −12,9 % |
| -02 Datos | 18,0 | 14,0 | −22,2 % |
| -03 UI | 23,0 | 20,5 | −10,9 % |
| -04 Pruebas unitarias | 11,5 | 9,5 | −17,4 % |
| -05 Pruebas E2E | 14,0 | 11,9 | −15,0 % |
| -06 Pruebas de API | 7,0 | 6,4 | −8,6 % |
| **Total** | **80,5** | **68,4** | **−15,0 %** |

## 4. Reflexión sobre las estimaciones y el avance del Sprint 2

### ¿Cómo fue nuestro avance durante el sprint?

Iniciamos el Sprint 2 con una base técnica ya construida y con mayor familiaridad con Android, los componentes del proyecto y las herramientas de pruebas. A diferencia del Sprint 1, no necesitábamos dedicar el mismo esfuerzo inicial a la configuración del entorno, por lo que pudimos concentrarnos en nuevas funcionalidades.

También asumimos un alcance más exigente: pasamos de cuatro a siete historias de usuario, incluidos tres elementos que habíamos agregado desde el backlog alterno. Esto implicó desarrollar y validar funcionalidades de artistas, coleccionistas, premios y asociaciones entre entidades.

El avance registrado en el Burn Down Chart se concentró en tres fechas:

- **Del 2 al 3 de noviembre** mantuvimos las 80,5 horas pendientes en el tablero, aunque la línea ideal empezó a descender.
- **El 4 de noviembre** cerramos las 12 tareas de HU03 y HU04, y las horas pendientes disminuyeron de 80,5 a 56,5.
- **El 5 de noviembre** cerramos otras 12 tareas correspondientes a HU05 y HU14, reduciendo el pendiente a 34,5 horas.
- **Del 6 al 8 de noviembre** la línea registrada permaneció estable en 34,5 horas, porque no aparecen nuevas tareas cerradas en esos días.
- **El 9 de noviembre** cerramos las 18 tareas restantes de HU06, HU13 y HU11, y el trabajo pendiente llegó a cero, seis días antes del cierre previsto.

A diferencia del Sprint 1, en el que la mayoría de las tareas se registraron como completadas durante los últimos días, en este sprint ya observamos cierres desde la primera semana. Esto nos dio mayor visibilidad sobre el avance y permitió evidenciar una reducción importante del trabajo pendiente antes de llegar a la mitad de la iteración.

Sin embargo, seguimos observando descensos agrupados y periodos sin cambios. La gráfica confirma las fechas de cierre registradas, pero no permite establecer por sí sola si el trabajo se ejecutó exactamente en esos días o si algunas actualizaciones se realizaron en bloque. Por eso debemos continuar mejorando la frecuencia con la que registramos los avances.

### ¿Qué tan acertadas fueron nuestras estimaciones?

Inicialmente estimamos 80,5 horas para completar las siete historias y al finalizar registramos 68,4 horas. Es decir, utilizamos 12,1 horas menos de lo previsto, una diferencia del 15,0 % respecto a la estimación inicial. De las 42 tareas planeadas:

- 21 tomaron menos tiempo del estimado.
- 21 coincidieron exactamente con su estimación.
- Ninguna registró un tiempo superior al planeado.

Al revisar las historias por separado, la **HU03**, correspondiente a la consulta del catálogo de artistas, tuvo la mayor diferencia: estimamos 12 horas y utilizamos 7,1, lo que representa una reducción del 40,8 %. Dentro de esta historia destaca la actividad de integración de datos, estimada en 3 horas y registrada en 0,5 horas. Esta diferencia puede indicar que parte del trabajo fue más sencilla de lo previsto o que aprovechamos componentes existentes, aunque el registro de horas por sí solo no permite confirmar la causa.

La HU13 y la HU11 también terminaron por debajo de lo estimado, con reducciones del 25,5 % y 20,8 %, respectivamente. En cambio, las HU04, HU05 y HU14 coincidieron exactamente con sus estimaciones en todas sus actividades.

Por tipo de tarea, encontramos dos comportamientos destacados:

- **Datos** presentó la mayor diferencia porcentual, con una reducción del 22,2 %. Es un resultado que nos invita a revisar las estimaciones de integración con API, Service Adapter y Repository, teniendo en cuenta los componentes que ya podemos reutilizar.
- **Pruebas de API e interfaz de usuario** estuvieron relativamente cerca de sus estimaciones, con desviaciones del 8,6 % y 10,9 %, respectivamente. Las pruebas unitarias y E2E registraron diferencias mayores, del 17,4 % y 15,0 %.

También debemos prestar atención a la calidad del registro: que exactamente la mitad de las tareas haya coincidido con su estimación, y que 18 de ellas pertenezcan a las HU04, HU05 y HU14, merece una revisión. Esto no significa que los tiempos sean incorrectos, pero sí conviene verificar que las horas reales correspondan al esfuerzo efectivamente utilizado y no a la estimación inicial.

Al comparar ambos sprints, encontramos que el Sprint 1 tuvo una desviación del **−17,3 %** y el Sprint 2 del **−15,0 %**. Aunque las estimaciones siguen siendo superiores al tiempo registrado, la diferencia porcentual se redujo en 2,3 puntos. Al mismo tiempo, el equipo completó un alcance mayor, pasando de 16 a 29 puntos de historia. Estos resultados son positivos, pero debemos interpretarlos junto con la calidad del registro y la validación de las funcionalidades, no únicamente como una mejora de velocidad.

### ¿Qué aprendimos de esta segunda iteración?

En términos generales, el registro del Sprint 2 muestra el cumplimiento del 100 % de las siete historias y de sus 42 tareas, con las 80,5 horas estimadas agotadas en el Burndown Chart antes de finalizar el periodo. De esta iteración destacamos tres aprendizajes:

- **Aprovechar la experiencia acumulada nos permitió asumir un mayor alcance.** La base desarrollada durante el Sprint 1 facilitó abordar las funcionalidades de artistas, coleccionistas y premios sin repetir toda la preparación inicial.
- **La distribución del esfuerzo sigue siendo útil para planear.** Separar cada historia en diseño técnico, datos, interfaz y tres tipos de pruebas nos permitió identificar dónde se concentraron las principales diferencias entre las horas estimadas y las reales.
- **El registro oportuno sigue siendo un aspecto por mejorar.** Aunque hubo más cierres durante la primera semana, todavía observamos periodos sin cambios y finalizaciones agrupadas. Debemos mantener el tablero actualizado para que el Burn Down Chart sea una herramienta de seguimiento y no solamente un reporte al cierre.

El Sprint 2 nos mostró que podemos completar un alcance mayor con la estructura de trabajo que hemos consolidado. Para la siguiente iteración, debemos mantener ese nivel de coordinación y fortalecer la confiabilidad de los registros de esfuerzo y avance.

## 5. Ajustes para el Sprint 3

A partir de los resultados del Sprint 2, planteamos los siguientes ajustes para nuestra tercera iteración:

1. **Estimar con base en los resultados de las dos primeras iteraciones.** Ya contamos con referencias de 56,0 horas estimadas frente a 46,3 reales en el Sprint 1 y 80,5 estimadas frente a 68,4 reales en el Sprint 2. Utilizaremos esas diferencias para revisar especialmente las tareas de datos y las historias que se apoyen en componentes existentes, evitando aumentar el alcance únicamente porque terminamos antes.

2. **Actualizar oportunamente el tablero y registrar las horas realmente utilizadas.** Cada integrante deberá cambiar el estado de sus tareas conforme avance el trabajo y registrar el tiempo efectivamente dedicado. También revisaremos las tareas cuyo tiempo real coincide exactamente con el estimado para mejorar la confiabilidad de la información.

3. **Revisar el avance durante las reuniones de seguimiento.** Mantendremos el seguimiento del trabajo pendiente y de los posibles bloqueos, con especial atención a los periodos en que el Burndown Chart permanezca sin cambios. Si detectamos desviaciones, ajustaremos la distribución de tareas oportunamente.

Con estos ajustes esperamos mantener la capacidad de entrega mostrada durante el Sprint 2, mejorar la precisión de las estimaciones y contar con una visión más constante y confiable del avance durante el Sprint 3.
