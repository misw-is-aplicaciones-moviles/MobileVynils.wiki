# Burdown Chart y reflexión del Sprint 1

## 1. Resumen del sprint

Para el primer sprint planeamos implementar cuatro historias de usuario relacionadas con la consulta, creación y detalle de álbumes, además de la asociación de canciones. También incluimos las tareas transversales necesarias para establecer la estructura inicial del proyecto y preparar el entorno de desarrollo y pruebas.

| Dato | Valor |
|---|---|
| Periodo | 19/10/2026 – 01/11/2026 (2 semanas) |
| Historias planeadas | 4 (HU01, HU02, HU07, HU08) |
| Historias completadas | 4 |
| Puntos de historia planeados | 16 |
| Puntos de historia completados | 16 |
| Tareas | 30 (6 transversales + 24 de historias) |
| Horas estimadas | 56,0 h |
| Horas reales | 46,3 h |
| Desviación total | −9,7 h (−17,3 %) |
| Fecha de cierre real | 30/10/2026 (2 días antes del fin del sprint) |

**Velocidad del Sprint 1: 16 puntos de historia.**

## 2. Gráfica de Burn Down

<p align="center">
  <img width="80%" alt="image" src="https://github.com/user-attachments/assets/5bee019e-d18c-4ef9-b94f-81f948205239" />
</p>

Para construir la gráfica utilizamos las horas estimadas de las tareas y sus fechas de cierre en el tablero del proyecto. Esto nos permite comparar el avance esperado con el avance registrado durante la iteración.

- **Eje X (Fecha):** días del sprint.
- **Eje Y (Horas estimadas pendientes):** horas estimadas de trabajo pendiente.
- **Línea azul (avance ideal):** representa una disminución constante de las 56 horas planeadas, aproximadamente 4,3 horas por día, hasta llegar a cero.
- **Línea naranja (avance registrado):** representa las horas estimadas de las tareas que permanecían abiertas en el tablero cada día.

| Fecha | Tareas cerradas ese día | Horas pendientes según avance registrado | Horas pendientes (ideal) |
|---|---|---:|---:|
| 19/10 – 26/10 | 0 | 56,0 | 56,0 → 25,8 |
| 27/10 | 1 (TR-03) | 53,0 | 21,5 |
| 28/10 | 8 (TR-01, TR-02, TR-04, TR-05, TR-06, HU01-01 a HU01-03) | 33,5 | 17,2 |
| 29/10 | 9 (HU01-04 a HU01-06, HU07 completa) | 19,5 | 12,9 |
| 30/10 | 12 (HU02 y HU08 completas) | 0,0 | 8,6 |
| 31/10 – 01/11 | 0 | 0,0 | 4,3 → 0,0 |

## 3. Comparación entre lo planeado y lo ejecutado

Además del avance registrado en el Burn Down Chart, comparamos las horas que estimamos durante la planeación con las horas que realmente dedicamos a cada actividad. Esto nos permite identificar qué tan acertadas fueron nuestras estimaciones y contar con una referencia para los siguientes sprints.

### Por historia de usuario

| Grupo | Puntos | Estimado (h) | Real (h) | Desviación (h) | Desviación (%) |
|---|---:|---:|---:|---:|---:|
| Tareas transversales (TR-01 a TR-06) | — | 17,0 | 13,8 | −3,2 | −18,8 % |
| HU01 · Consultar catálogo de álbumes | 5 | 8,0 | 4,5 | −3,5 | −43,8 % |
| HU07 · Crear un álbum | 5 | 11,5 | 10,5 | −1,0 | −8,7 % |
| HU02 · Consultar el detalle de un álbum | 3 | 11,0 | 11,0 | 0,0 | 0,0 % |
| HU08 · Asociar tracks con un álbum | 3 | 8,5 | 6,5 | −2,0 | −23,5 % |
| **Total** | **16** | **56,0** | **46,3** | **−9,7** | **−17,3 %** |

### Por tipo de tarea (solo historias de usuario)

| Tipo | Estimado (h) | Real (h) | Desviación (%) |
|---|---:|---:|---:|
| -01 Diseño técnico | 4,0 | 3,7 | −7,5 % |
| -02 Datos | 9,5 | 7,5 | −21,1 % |
| -03 UI | 11,0 | 8,0 | −27,3 % |
| -04 Pruebas unitarias | 5,0 | 4,5 | −10,0 % |
| -05 Pruebas E2E | 6,5 | 5,8 | −10,8 % |
| -06 Pruebas de API | 3,0 | 3,0 | 0,0 % |
| **Total** | **39,0** | **32,5** | **−16,7 %** |

## 4. Reflexión sobre las estimaciones y el avance del Sprint 1

### ¿Cómo fue nuestro avance durante el sprint?

Cuando iniciamos el Sprint 1, todavía teníamos varias tareas de configuración y preparación del proyecto. Antes de avanzar con las historias de usuario necesitábamos tener listos:

- El proyecto Android, con su tema visual y la navegación principal.
- El backend corriendo en local con Docker.
- La base de datos local con Room.
- El entorno de pruebas unitarias, E2E y de API.

A esto se sumó el tiempo que dedicamos a familiarizarnos con las herramientas y tecnologías del desarrollo.

Durante esos primeros días estuvimos trabajando, pero no fuimos actualizando el estado de las tareas en el tablero con la misma frecuencia. Esto se refleja claramente en el Burn Down Chart:

- **Del 19 al 26 de octubre** la gráfica se mantuvo en 56 horas pendientes, mientras la línea ideal seguía descendiendo.
- **Del 27 al 30 de octubre** registramos la finalización de las 30 actividades planeadas.
- **El 30 de octubre** completamos las cuatro historias de usuario y las tareas transversales, dos días antes de finalizar el sprint.

Aunque cumplimos con todo lo planeado, al revisar la gráfica nos dimos cuenta de que durante la primera semana no era fácil conocer el estado real del trabajo. Si alguna actividad hubiera presentado dificultades o retrasos importantes, habría sido complicado identificarlos a tiempo usando solo la información del tablero.

Para nosotros, este es uno de los principales aprendizajes del sprint: no basta con terminar las tareas antes de la entrega, también necesitamos registrar el avance conforme vamos trabajando.

### ¿Qué tan acertadas fueron nuestras estimaciones?

Inicialmente estimamos 56 horas para completar el trabajo del sprint y al finalizar registramos 46,3 horas. Es decir, usamos 9,7 horas menos de lo previsto, una diferencia del 17,3 % respecto a la estimación inicial. De las 30 tareas planeadas:

- 13 tomaron menos tiempo del estimado.
- 17 coincidieron exactamente con su estimación.
- Ninguna registró un tiempo superior al planeado.

Al revisar las historias por separado, la HU01 fue la que presentó la mayor diferencia: habíamos estimado ocho horas para consultar el catálogo de álbumes y terminamos usando cuatro horas y media. En cambio, la HU02, correspondiente al detalle de un álbum, tomó exactamente las 11 horas estimadas.

Por tipo de tarea, encontramos dos comportamientos distintos:

- **Interfaz de usuario y datos** tuvieron las mayores diferencias, con reducciones del 27,3 % y 21,1 % respectivamente. Creemos que esto se debe a que pudimos reutilizar componentes y aprovechar la estructura construida en las tareas iniciales. A medida que avanzábamos, ya no teníamos que resolver los mismos problemas de configuración e implementación para cada historia.
- **Pruebas unitarias, E2E y de API** estuvieron mucho más cerca del tiempo estimado, por lo que estas estimaciones nos sirven como una buena referencia para la siguiente iteración.

Otro aspecto que debemos revisar es la forma en que registramos las horas reales. Que 17 tareas coincidan exactamente con su estimación nos lleva a preguntarnos si en todos los casos registramos el tiempo efectivamente trabajado. No necesariamente significa que los datos sean incorrectos, pero sí es algo a tener en cuenta para que las próximas estimaciones sean más confiables.

### ¿Qué aprendimos de esta primera iteración?

En términos generales, cumplimos con el 100 % del alcance planeado, completamos los 16 puntos de historia y terminamos antes de la fecha prevista. De este primer sprint nos quedamos con tres aprendizajes:

- **Dividir las historias en tareas** de diseño técnico, datos, interfaz y pruebas nos permitió organizar mejor el trabajo y comparar el esfuerzo de cada funcionalidad. Vale la pena mantener esta forma de trabajo en las siguientes iteraciones.
- **Construir primero una base común** facilitó el desarrollo de las historias posteriores. Esto es importante para las próximas estimaciones, porque ya contamos con componentes, servicios y conocimientos que no teníamos en la planeación inicial.
- **El seguimiento importa tanto como la entrega.** Debemos mejorar el registro del avance y de las horas para que nuestras estimaciones no solo nos permitan cumplir, sino también saber cómo vamos durante el sprint.

Estos resultados nos dieron la confianza para incorporar más historias en el Sprint 2.

## 5. Ajustes para el Sprint 2

A partir de los resultados del Sprint 1, planteamos los siguientes ajustes para nuestra segunda iteración:

1. **Aprovechar la capacidad que mostramos en el Sprint 1.** Al terminar dos días antes y con un 17 % menos de horas de lo estimado, decidimos incorporar al Sprint 2 tres historias del backlog alterno: HU13, HU14 y HU11. Con esto pasamos de 16 puntos en el Sprint 1 a 29 puntos en el Sprint 2, que cubren las historias HU03, HU04, HU05, HU06, HU13, HU14 y HU11.

   Esta decisión se apoya en que las nuevas historias pueden reutilizar la base que construimos en el primer sprint. Aun así, sabemos que es casi el doble de nuestra velocidad inicial y que esta iteración suma trabajo de optimización y perfilamiento. Por eso revisaremos el avance en cada reunión de seguimiento y, si notamos atrasos, moveremos al Sprint 3 las historias agregadas en este orden: HU11, HU14 y HU13.

2. **Ajustar las estimaciones de interfaz y datos.** Tendremos en cuenta los componentes que ya podemos reutilizar para evitar estimar nuevamente esfuerzos que corresponden a funcionalidades existentes. Para las pruebas mantendremos estimaciones similares, dado que estuvieron cerca de los tiempos registrados.

3. **Incluir las actividades de desempeño en la planeación.** Las micro-optimizaciones, la revisión del consumo de memoria, la prevención de ANRs y el perfilamiento en tres dispositivos físicos se registrarán como tareas independientes, con sus respectivas estimaciones y responsables.

4. **Actualizar oportunamente el tablero.** Cada integrante deberá actualizar el estado de sus issues conforme avance y registrar las horas reales al finalizar cada tarea. De esta manera, el Burn Down Chart podrá reflejar mejor el progreso del equipo.

5. **Revisar el avance durante las reuniones de seguimiento.** Aprovecharemos las reuniones de los lunes, miércoles y viernes para revisar las tareas pendientes, identificar dificultades y realizar ajustes a la planeación cuando sea necesario.

Con estos cambios esperamos aprovechar la experiencia del primer sprint para realizar estimaciones más cercanas a la realidad y tener mayor visibilidad del avance del equipo durante la segunda iteración.