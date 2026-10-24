# Estrategia de ramas - GitFlow

El proyecto utilizará **GitFlow** como estrategia de control de versiones para organizar el desarrollo, integrar nuevas funcionalidades y gestionar las entregas.

Esta estrategia se aplicará tanto al repositorio de **Backend** como al de **Frontend**.

## 1. Tipos de ramas

| Rama | Propósito |
| --- | --- |
| `main` | Contiene las versiones estables del proyecto. |
| `develop` | Rama donde se integran las funcionalidades desarrolladas. |
| `feature/*` | Se utiliza para desarrollar nuevas funcionalidades. Se crea desde `develop`. |
| `release/*` | Se utiliza para preparar y probar una nueva versión antes de publicarla. |
| `hotfix/*` | Se utiliza para corregir errores críticos. Se crea desde `main`. |

## 2. Convención de nombres

Para mantener los repositorios organizados, las ramas seguirán los siguientes formatos:

| Tipo | Formato | Ejemplo |
| --- | --- | --- |
| Feature | `feature/descripcion` | `feature/realizar-apuesta` |
| Release | `release/version` | `release/1.0.0` |
| Hotfix | `hotfix/descripcion` | `hotfix/corregir-ganancias` |

**Reglas para los nombres:**

- Utilizar letras minúsculas.
- No utilizar espacios, tildes ni caracteres especiales.
- Separar las palabras con guiones (`-`).
- Utilizar nombres cortos y descriptivos.

## 3. Flujo de trabajo

### Desarrollo de funcionalidades

1. Actualizar la rama `develop`.
2. Crear una rama `feature/*` desde `develop`.
3. Desarrollar la funcionalidad y realizar los commits necesarios.
4. Subir la rama a GitHub y crear un Pull Request hacia `develop`.
5. Revisar y aprobar los cambios antes de integrarlos.

### Preparación de versiones

1. Crear una rama `release/*` desde `develop`.
2. Realizar las pruebas y correcciones necesarias.
3. Integrar la versión en `main` y crear su tag correspondiente.
4. Integrar también los cambios de la versión en `develop`.

### Corrección de errores críticos

1. Crear una rama `hotfix/*` desde `main`.
2. Corregir el error y validar la solución.
3. Integrar los cambios en `main` y `develop`.

## 4. Acuerdos del equipo

- No se realizarán cambios directamente en `main` ni en `develop`.
- Cada funcionalidad se desarrollará en su propia rama `feature/*`.
- Todos los cambios se integrarán mediante Pull Request.
- Cada Pull Request deberá contar con al menos una aprobación de otro integrante.
- Los conflictos y observaciones deberán resolverse antes de integrar los cambios.
- Las pruebas automatizadas configuradas deberán pasar correctamente antes del merge.
- Las ramas `feature/*` se eliminarán después de integrarse.
- Las versiones publicadas se identificarán mediante tags.
- Si una funcionalidad afecta Backend y Frontend, se crearán ramas en ambos repositorios y se coordinará su integración.

## 5. Flujo resumido
 
<img width="900" height="450" alt="gitflow" src="https://github.com/user-attachments/assets/d37bf38c-404c-4fed-a2c9-4a7f8176a1ce" />

---