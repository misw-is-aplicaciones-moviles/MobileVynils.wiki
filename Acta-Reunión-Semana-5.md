# Acta de reunión: Planeación semanal

**Proyecto:** App Vinilos  
**Curso:** Ingeniería de Software para Aplicaciones Móviles  
**Fecha:** Martes, 3 de noviembre de 2026  
**Horario:** No registrado  
**Modalidad:** Virtual  
**Iteración:** Sprint 2 - Semana 1  
**Periodo:** 2 al 8 de noviembre de 2026

## 1. Participantes (Equipo 3)

- Yoimar Moreno Bertel
- Manfred Ariel Martínez Bastos
- Jhon Jairo Rincón Castro
- Daniela Mesa Muñoz

## 2. Objetivo de la semana

Definir las historias de usuario del Sprint 2 con sus dependencias, responsables y orden de ejecución, avanzar en su desarrollo y preparar el avance de la iteración 2, junto con la retrospectiva de la iteración 1, las evaluaciones y la documentación pendientes.

## 3. Actividades de la semana

### Desarrollo de historias de usuario

Se identificaron dos cadenas de dependencias: HU03 (consultar artistas) → HU04 (detalle de artista) → HU14 (asignar premio), y HU05 (listado de coleccionistas) → HU06 (detalle de coleccionista) → HU11 (agregar álbum). Se propuso que quien implemente HU06 también haga HU11, para evitar retrasos, como funcionó con las canciones en los álbumes.

- [ ] **HU03:** Consultar el listado de artistas (Yoimar Moreno).
- [ ] **HU04:** Consultar el detalle de un artista (Manfred Martínez).
- [ ] **HU13:** Crear premios (Manfred Martínez).
- [ ] **HU14:** Agregar un premio a un artista (Manfred Martínez).
- [ ] **HU05:** Consultar el listado de coleccionistas (Daniela Mesa).
- [ ] **HU06:** Consultar el detalle de un coleccionista (Jhon Rincón).
- [ ] **HU11:** Agregar un álbum a un coleccionista (Jhon Rincón).
- [ ] Crear las tareas de las nuevas historias en el tablero (Jhon Rincón).

**Orden acordado:** Yoimar entrega HU03 de inmediato; Manfred implementa HU04, luego HU13 y finalmente HU14.

**Ajuste posterior a la reunión:** HU13 pasó a Yoimar Moreno y HU14 quedó a cargo de Manfred Martínez. El orden es HU03 → HU04 → HU13 → HU14 y HU05 → HU06 → HU11. La distribución vigente está en [Sprint 2](Sprint-2).

### Desempeño

- [ ] Revisar el contenido obligatorio: el libro del repositorio y el video sobre desempeño.
- [ ] Evitar el bloqueo del hilo principal con workers y corrutinas de Kotlin, para prevenir errores "Application not responding".
- [ ] Aplicar caché en este orden: caché, base de datos local y servicio remoto.
- [ ] Aplicar microoptimizaciones de Android y reducir el consumo de memoria.
- [ ] Perfilar las historias en al menos 3 dispositivos físicos Android distintos.

### Estrategia de pruebas y calidad

Se revisó el antipatrón del "cono de helado". Las pruebas deben seguir la pirámide: concentrarse en las unitarias, seguir con las de integración y minimizar las de sistema (UI).

- [ ] Actualizar la estrategia de pruebas según las historias implementadas.
- [ ] Incluir en la documentación de pruebas la estrategia para las nuevas funcionalidades, la regresión y el perfilamiento de desempeño.

### Documentación y evaluación

- [ ] Completar la autoevaluación y la coevaluación.
- [ ] Realizar la retrospectiva de la iteración 1 con la plantilla anterior, en un máximo de 20 minutos.
- [ ] Completar los detalles de las historias que estaban fuera del backlog.
- [ ] Actualizar la Wiki antes del domingo.
- [ ] Actualizar los diagramas al final del desarrollo.
- [ ] Crear una tabla de Excel para registrar el tiempo real de las actividades, necesaria para el burn-down chart, que compara tiempo estimado y tiempo real (no puntos de historia).
- [ ] Trabajar con Git e Issues.

## 4. Temas por revisar durante la semana

- Cumplimiento de los criterios de la rúbrica del avance, disponible en el repositorio.
- Disponibilidad de 3 dispositivos físicos Android para el perfilamiento; se mencionó que solo un integrante tiene iPhone.
- Participación de todos los integrantes en ambos sprints.
- Con los dos primeros sprints se completa el MVP (8 historias); quedan 4 historias adicionales para después.

## 5. Seguimiento

- **Miércoles, 4 de noviembre:** Retrospectiva de la iteración 1 y detalles de las historias fuera del backlog. Manfred estimó que HU03, HU04, HU13 y HU14 podrían completarse este día, dada su complejidad moderada.
- **Jueves, 5 de noviembre:** Día de desarrollo intenso. Jhon puede adelantar el diseño mientras espera la conexión de las vistas.
- **Viernes, 6 de noviembre:** Completar el desarrollo y dedicar el día a la documentación.
- **Domingo, 8 de noviembre, medianoche:** Entrega del avance de la iteración 2. Autoevaluación, coevaluación, retrospectiva y Wiki completas.

## 6. Resultado esperado

Al finalizar la semana, se espera contar con las historias del Sprint 2 desarrolladas según sus dependencias, la estrategia de pruebas actualizada, la retrospectiva y las evaluaciones de la iteración 1 completas, la Wiki al día y el **avance de la iteración 2 entregado el 8 de noviembre**.
