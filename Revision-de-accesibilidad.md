# Reporte de análisis de accesibilidad (Sprint 3)

## Contenido

- [1. Resumen](#1-resumen)
- [2. Alcance](#2-alcance)
- [3. Herramientas y método](#3-herramientas-y-método)
  - [3.1 Valores mínimos de referencia](#31-valores-mínimos-de-referencia)
- [4. Resultados del Accessibility Scanner](#4-resultados-del-accessibility-scanner)
  - [4.1 Marcas por tipo](#41-marcas-por-tipo)
  - [4.2 Marcas descartadas](#42-marcas-descartadas)
- [5. Hallazgos](#5-hallazgos)
- [6. Correcciones aplicadas](#6-correcciones-aplicadas)
  - [6.1 Baja visión: contraste y tamaño de toque](#61-baja-visión-contraste-y-tamaño-de-toque)
  - [6.2 Texto que crece con la fuente del sistema](#62-texto-que-crece-con-la-fuente-del-sistema)
  - [6.3 Lector de pantalla: el estado elegido](#63-lector-de-pantalla-el-estado-elegido)
  - [6.4 Lector de pantalla: lo que cambia se anuncia](#64-lector-de-pantalla-lo-que-cambia-se-anuncia)
  - [6.5 Lector de pantalla: estructura y agrupación](#65-lector-de-pantalla-estructura-y-agrupación)
  - [6.6 Operación sin gestos](#66-operación-sin-gestos)
- [7. Buenas prácticas que la app ya cumplía](#7-buenas-prácticas-que-la-app-ya-cumplía)
- [8. Pruebas de regresión](#8-pruebas-de-regresión)
- [9. Conclusiones](#9-conclusiones)

## 1. Resumen

El objetivo de este reporte es documentar la revisión de accesibilidad de Vinilos en el Sprint 3: qué herramientas usamos, qué problemas encontramos, cómo los corregimos y cómo comprobamos que la app sigue funcionando igual.

Hicimos esta revisión porque una aplicación Android debe poder usarla cualquier persona, incluidas las que tienen alguna discapacidad visual, auditiva o motriz. Para eso, Android define pautas de accesibilidad, como un tamaño mínimo de 48 dp para lo que se toca y una descripción para cada elemento que lee TalkBack. Además, la referencia más usada para medir la accesibilidad es WCAG 2.2, que fija, entre otras cosas, el contraste mínimo entre el texto y su fondo. Revisamos la app contra estas dos referencias.

En Vinilos, eso significa pensar, por ejemplo, en alguien con baja visión que agranda la fuente del teléfono, alguien que navega con TalkBack o alguien a quien se le dificulta hacer gestos precisos sobre la pantalla.

Para la revisión usamos Accessibility Scanner, recorriendo la app pantalla por pantalla, y la complementamos con un análisis del código en el que calculamos los contrastes con la fórmula de WCAG. Encontramos 19 hallazgos: textos con poco contraste, botones y teclas más pequeños de lo recomendado, filas que cortaban el texto cuando la fuente era grande y elementos que TalkBack no anunciaba bien, como la opción elegida en un selector o el valor que cambia al pulsar una tecla.

A partir de esos hallazgos ajustamos colores, tamaños, alturas y la forma en que la app se comunica con el lector de pantalla. Ninguno de los cambios modifica lo que hace la app: la lógica, la navegación y los datos siguen igual.

## 2. Alcance

En la siguiente tabla se resumen las condiciones en las que se hizo la revisión: la versión del código, el backend, el rol con el que se recorrió la app, las pantallas incluidas y la evidencia que se obtuvo.

| Dato | Valor |
|---|---|
| Fecha del análisis | 20/11/2026 |
| Código analizado | Rama `develop`, commit `226df87` |
| Código corregido | PR #178, integrado en `develop` el 22/11/2026 |
| Backend | BackVynils local (`docker compose`) con la semilla inicial |
| Rol usado | Coleccionista |
| Pantallas | Las de HU01 a HU15. Las correcciones tocan HU01, HU02, HU05 a HU11, HU13, HU14 y HU15 |
| Evidencia | 30 capturas del Scanner, cada una con su reporte (`screenN.png` y `reportN.txt`) |

## 3. Herramientas y método

Para revisar la app usamos Accessibility Scanner, la herramienta de Google para evaluar la accesibilidad de aplicaciones Android. El Scanner mide lo que se ve en la pantalla, pero no sabe cómo suena la app con un lector de pantalla, así que también lo combinamos con un análisis estático del código, con TalkBack y con Espresso. En la siguiente tabla se resume para qué sirvió cada una:

| Herramienta | Qué nos permitió encontrar | Dónde se queda corta |
|---|---|---|
| **Accessibility Scanner** (modo instantánea) | Lo que se ve: contraste, tamaño de los objetivos táctiles, texto que no crece con la fuente y texto visible que TalkBack no recibe | No sabe qué opción está elegida, si un mensaje se anuncia ni cómo se agrupan los elementos |
| **Análisis estático del código** | Lo que se oye: opciones sin estado, mensajes sin región en vivo, filas que se leen por partes y títulos sin rol de encabezado. También nos dio el contraste de las pantallas que el Scanner no recorrió | Sus conclusiones hay que confirmarlas en el dispositivo |
| **TalkBack** | La confirmación, en el dispositivo, de lo que el análisis predice | Es una revisión manual |
| **Espresso** | La verificación automática, dentro de las E2E, de los atributos de accesibilidad nuevos (`isSelected`, `isActivated`, descripciones, pista y foco) | Solo verifica lo que se programa explícitamente |

Los hallazgos de los formularios de HU07 (crear álbum) y HU13 (crear premio) provienen del análisis del código.

No usamos `AccessibilityChecks`, el Accessibility Test Framework que se integra con Espresso. La revisión se hizo con Scanner y TalkBack, como pide el curso, y activarlo exigía agregar la dependencia `espresso-accessibility`. La decisión quedó registrada en `docs/05` y `docs/06`.

### 3.1 Valores mínimos de referencia

Para decidir si un elemento cumplía o no, lo comparamos con los valores mínimos que exige el nivel AA de WCAG 2.2. Por ejemplo, un texto normal necesita un contraste de al menos 4.5:1 con su fondo; si queda por debajo, se cuenta como hallazgo. En el tamaño de toque fuimos un poco más exigentes: WCAG 2.5.8 pide 24 × 24 px, pero adoptamos los 48 × 48 dp que recomienda Android.

| Qué | Mínimo | Criterio WCAG 2.2 |
|---|---|---|
| Texto normal | 4.5:1 | 1.4.3 (AA) |
| Texto grande (18 sp, o 14 sp en negrita) | 3:1 | 1.4.3 (AA) |
| Íconos y bordes de componentes | 3:1 | 1.4.11 (AA) |
| Objetivo táctil | 48 × 48 dp | 2.5.8 (AA) pide 24 × 24 px; el equipo adopta el criterio de Android |

Sobre el fondo crema de la app (`#F2EFE7`), los tres grises de la paleta tienen contrastes muy diferentes: el carbón llega a 13.68:1, el grafito a 5.15:1 y la ceniza (`#8A8780`) apenas a 3.12:1. Este último dato explica buena parte de los hallazgos, porque la ceniza no alcanza el mínimo que se exige para texto.

---

## 4. Resultados del Accessibility Scanner

A continuación se presentan los resultados del Accessibility Scanner. Con el Scanner recorrimos el catálogo de álbumes, los listados que muestran la barra inferior, el detalle de álbum, el detalle de banda, la hoja «Agregar canción», la hoja de precio y el selector «Elegir álbum» del coleccionista. En total tomamos 30 capturas, y en ellas el Scanner marcó 254 elementos. Seis de las capturas no tuvieron ninguna sugerencia.

Las siguientes capturas muestran los problemas que más se repitieron. Los recuadros naranjas son los elementos que marcó el Scanner.

<table>
  <tr>
    <td align="center" width="25%"><img width="100%" alt="Catálogo de álbumes con marcas en la fila, el número de posición y las pestañas inactivas" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen2.png" /><br/><sub><b>Captura 2.</b> Catálogo: fila de alto fijo, número no anunciado y pestañas inactivas a 3.12:1</sub></td>
    <td align="center" width="25%"><img width="100%" alt="Selector Elegir álbum con el texto de las filas bloqueadas marcado por bajo contraste" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen17.png" /><br/><sub><b>Captura 17.</b> «Elegir álbum»: texto de las filas bloqueadas a 3.05:1 y 2.02:1</sub></td>
    <td align="center" width="25%"><img width="100%" alt="Hoja Nueva canción con las teclas del teclado numérico marcadas por tamaño" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen6.png" /><br/><sub><b>Captura 6.</b> «Nueva canción»: teclas de 44 dp y campo de alto fijo</sub></td>
    <td align="center" width="25%"><img width="100%" alt="Hoja Precio y estado con las teclas y el visor del precio marcados" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen23.png" /><br/><sub><b>Captura 23.</b> «Precio y estado»: teclas de 44 dp y visor de alto fijo</sub></td>
  </tr>
</table>

<details>
<summary><b>Ver las 30 capturas del Scanner</b></summary>
<br/>
<table>
  <tr>
    <td align="center" width="16%"><img width="100%" alt="Captura 1 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen1.png" /><br/><sub>Captura 1</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 2 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen2.png" /><br/><sub>Captura 2</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 3 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen3.png" /><br/><sub>Captura 3</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 4 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen4.png" /><br/><sub>Captura 4</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 5 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen5.png" /><br/><sub>Captura 5</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 6 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen6.png" /><br/><sub>Captura 6</sub></td>
  </tr>
  <tr>
    <td align="center" width="16%"><img width="100%" alt="Captura 7 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen7.png" /><br/><sub>Captura 7</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 8 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen8.png" /><br/><sub>Captura 8</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 9 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen9.png" /><br/><sub>Captura 9</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 10 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen10.png" /><br/><sub>Captura 10</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 11 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen11.png" /><br/><sub>Captura 11</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 12 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen12.png" /><br/><sub>Captura 12</sub></td>
  </tr>
  <tr>
    <td align="center" width="16%"><img width="100%" alt="Captura 13 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen13.png" /><br/><sub>Captura 13</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 14 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen14.png" /><br/><sub>Captura 14</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 15 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen15.png" /><br/><sub>Captura 15</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 16 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen16.png" /><br/><sub>Captura 16</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 17 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen17.png" /><br/><sub>Captura 17</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 18 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen18.png" /><br/><sub>Captura 18</sub></td>
  </tr>
  <tr>
    <td align="center" width="16%"><img width="100%" alt="Captura 19 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen19.png" /><br/><sub>Captura 19</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 20 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen20.png" /><br/><sub>Captura 20</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 21 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen21.png" /><br/><sub>Captura 21</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 22 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen22.png" /><br/><sub>Captura 22</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 23 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen23.png" /><br/><sub>Captura 23</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 24 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen24.png" /><br/><sub>Captura 24</sub></td>
  </tr>
  <tr>
    <td align="center" width="16%"><img width="100%" alt="Captura 25 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen25.png" /><br/><sub>Captura 25</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 26 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen26.png" /><br/><sub>Captura 26</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 27 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen27.png" /><br/><sub>Captura 27</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 28 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen28.png" /><br/><sub>Captura 28</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 29 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen29.png" /><br/><sub>Captura 29</sub></td>
    <td align="center" width="16%"><img width="100%" alt="Captura 30 del Accessibility Scanner" src="https://raw.githubusercontent.com/wiki/misw-is-aplicaciones-moviles/MobileVynils/images/accesibilidad-sprint-3/screen30.png" /><br/><sub>Captura 30</sub></td>
  </tr>
</table>
</details>

### 4.1 Marcas por tipo

Aunque 254 marcas parecen muchas, casi todas se repiten en los mismos componentes. Las doce teclas del teclado numérico, por ejemplo, aparecen en cada captura de las hojas de canción y de precio. Agrupadas por tipo, las marcas se reducen a unos pocos problemas concretos:

| Tipo de marca | Cantidad | Dónde aparece | Hallazgo |
|---|---|---|---|
| Text Scaling | 102 | En la fila y el número del catálogo, en las teclas de las hojas de canción y de precio, en el campo del nombre de la canción y en el visor del precio | [#167](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/167) |
| Touch target | 91 | 90 en las teclas de las hojas de canción y de precio, que medían 44 dp («Limpiar», 42 dp). La restante, en el enlace al artista del detalle de álbum | [#158](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/158). La del enlace es un falso positivo |
| Text contrast | 45 | 16 en las pestañas inactivas de la barra inferior (3.12:1), 28 en las filas bloqueadas de «Elegir álbum» (3.05:1 y 2.02:1) y 1 en el mensaje de carga del detalle de banda | [#159](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/159) y [#174](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/174). La del mensaje de carga es un falso positivo |
| Unexposed Text | 14 | 2 en el número de posición del catálogo («02» y «03»). Las otras 12, en el contenido que queda detrás de las hojas y en la barra inferior | [#175](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/175). Las otras 12 son falsos positivos |
| Image contrast | 2 | En la portada de un álbum bloqueado en «Elegir álbum» (1.90:1) | La imagen es decorativa y no se cambia |

De las 254 marcas, 238 correspondían a problemas reales. Las 16 restantes las descartamos después de revisarlas, como se explica a continuación.

### 4.2 Marcas descartadas

No todo lo que marca el Scanner es un problema. La herramienta analiza una instantánea de la pantalla, así que a veces confunde lo que hay detrás de una hoja con el contenido de la hoja, o captura una vista justo mientras desaparece. Cada descarte lo justificamos con algo verificable en el código o en la captura:

| Marca | Captura | Por qué se descartó |
|---|---|---|
| `artistLink` a 14 dp en el detalle de álbum | 28 | El layout ya pide 48 dp. En la captura el enlace aparece recortado por el borde de la hoja, y por eso el Scanner lo mide más pequeño |
| `loadingMessage` a 1.12:1 en el detalle de banda | 16 | La captura se tomó durante la transición de carga. El mensaje usa grafito y el detalle lo oculta cuando termina de cargar |
| «ÁLBUMES» atribuido a `confirmButton` | 16 y 21 | El recuadro corresponde a la barra inferior y no al botón. Las pestañas exponen su etiqueta correctamente |
| Texto de canciones dentro de `sheetBody` («04 The Millionaire», «4:54») | 5 a 8, 10 y 12 a 14 | Es la lista que queda detrás de la hoja. La hoja no tiene por qué repetir ese texto |
| Portada de un álbum bloqueado a 1.90:1 | 17 y 22 | Es una imagen decorativa y el nombre del álbum se lee en la fila. Después de corregir [#174](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/174), la imagen es lo único que se atenúa, y lo hace a propósito |

---

## 5. Hallazgos

Entre el Scanner y el análisis del código encontramos 19 hallazgos. Cada uno se registró como un issue `[Accesibilidad]` en el repositorio, del [#158](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/158) al [#176](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/176), con la captura, el criterio de WCAG que incumple y los pasos para reproducirlo. En el resto del reporte nos referimos a cada hallazgo por el número de su issue, y en la sección 6 se muestra cómo se corrigió cada uno.

Sobre [#161](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/161): los siete `EditText` simples ya usaban grafito, con un contraste cercano a 5.4:1 sobre el relleno del campo, y cumplían el mínimo. Para que los campos nuevos también lo cumplan, el grafito quedó como pista por defecto del tema.

Sobre [#170](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/170): revisamos los textos de menos de 12 sp, que son los de la barra (10 sp), el chip de rol (9.5 sp) y las etiquetas *Overline* (10.5 sp). Están en `sp`, así que crecen con la fuente del sistema, y WCAG no fija un tamaño mínimo de texto, por lo que se mantienen como están en el diseño de la app.

Si miramos los hallazgos por principio de WCAG, ocho afectan a Perceptible, tres a Operable, cinco a Robusto ([#163](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/163) también afecta a Perceptible) y uno a Comprensible. [#176](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/176) reúne varios hallazgos menores con criterios distintos, y [#170](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/170) corresponde a una buena práctica de Android que no tiene un criterio de WCAG asociado.

---

## 6. Correcciones aplicadas

Todas las correcciones se integraron en el [PR #178](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/pull/178). En lugar de presentarlas por número de hallazgo, las agrupamos según el tipo de usuario al que más benefician, porque así se entiende mejor el efecto que tienen sobre la experiencia.

### 6.1 Baja visión: contraste y tamaño de toque

El problema más visible era el uso de la ceniza en texto. Bastó con cambiarla por grafito en la barra inferior y en las pistas de los campos para que todos esos textos superaran el 4.5:1. Al mismo tiempo, llevamos a 48 dp los controles que estaban por debajo de ese tamaño.

| Hallazgo | Componentes | Antes | Después |
|---|---|---|---|
| [#159](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/159) | `res/color/bottom_nav_item.xml` | Las pestañas inactivas de la barra inferior usaban ceniza, con 3.12:1 sobre crema | Ahora usan grafito, con 5.15:1. Como el ícono y el texto comparten el selector, el ícono también supera el 3:1 que se pide a los componentes |
| [#160](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/160), [#161](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/161) | `themes.xml` (`Base.Theme.Vinilos`, `Widget.Vinilos.TextInputEditText`) | La pista de los campos de HU07 y HU13 usaba ceniza, con 3.12:1 | La pista por defecto del tema y la de los campos con etiqueta pasan a grafito |
| [#158](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/158) | `dimens.xml` (`track_key_height`), `fragment_track_create_sheet.xml`, `fragment_collector_album_add_sheet.xml` | Las teclas de las hojas de canción y de precio medían 44 dp, y «Limpiar», 42 dp | Las doce teclas miden ahora 48 dp |
| [#162](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/162) | `dimens.xml` (`button_compact_height`) | «Agregar álbum» y «Agregar favorito» del coleccionista medían 44 dp, aunque los botones equivalentes del artista ya medían 48 | Ambos miden 48 dp, y el radio pasa a 24 dp para que el botón conserve su forma de píldora |
| [#174](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/174) | `CollectorAlbumPickerFragment`, `CollectorFavoritePickerFragment`, `PerformerAlbumPickerFragment` | Las filas bloqueadas o ya agregadas se atenuaban completas al 50 %. El título quedaba en 3.05:1 y el subtítulo en 2.02:1, a pesar de que una etiqueta como «Ya agregado» tiene que poder leerse | Ahora solo se atenúa la imagen de la fila. El título, el subtítulo, los metadatos y el chip se mantienen al 100 % |

### 6.2 Texto que crece con la fuente del sistema

Muchas personas aumentan el tamaño de la fuente del teléfono para leer con comodidad. Con alturas fijas, ese texto más grande simplemente se cortaba. La solución fue reemplazar las medidas fijas por medidas mínimas, de modo que con la fuente normal todo se ve igual que antes, pero los elementos pueden crecer cuando hace falta.

| Hallazgo | Componentes | Antes | Después |
|---|---|---|---|
| [#167](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/167) | `item_album_catalog.xml`, `item_collector_album_option.xml` | Las filas del catálogo y de HU11 tenían un alto fijo de 136 dp, y el número de posición, un ancho fijo de 24 dp. Con la fuente al máximo, el texto se cortaba | La fila usa `wrap_content` con `minHeight`, y el número, `wrap_content` con un `minWidth` de 24 dp |
| [#167](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/167) | `fragment_track_create_sheet.xml`, `fragment_collector_album_add_sheet.xml` | El nombre de la canción, el visor del precio y las teclas tenían un alto fijo | Usan `wrap_content` con un alto mínimo y crecen si la fuente lo necesita |

### 6.3 Lector de pantalla: el estado elegido

Este grupo incluye el hallazgo más grave de la revisión. Al agregar un álbum a su colección, una persona con TalkBack escuchaba «botón» tanto en Disponible como en No disponible, y no tenía forma de saber cuál había quedado marcado. Algo parecido ocurría en los selectores de HU10 y HU11. En todos los casos la solución fue que cada opción exponga su estado, siguiendo el patrón que HU15 ya usaba.

| Hallazgo | Componentes | Antes | Después |
|---|---|---|---|
| [#163](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/163) | `CollectorAlbumAddSheet` | Disponible y No disponible solo cambiaban el relleno, así que con TalkBack no se sabía cuál estaba elegido | El botón elegido marca `isSelected` y tiene una descripción de estado, de modo que TalkBack anuncia «Seleccionado» |
| [#164](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/164) | `CollectorFavoritePickerFragment`, `CollectorAlbumPickerFragment`, `PickerStateDescription` (clase nueva) | Los selectores de HU10 y HU11 no exponían la opción elegida | Ambos usan `isSelected` y `ViewCompat.setStateDescription` con «Seleccionado» o «Disponible». La lógica común quedó en `PickerStateDescription` |
| [#169](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/169) | `CollectorAlbumPickerFragment` | La fila de un álbum que ya estaba en la colección seguía diciendo «Elegir álbum» | La fila tiene su propia descripción, «Ya está en la colección», tal como HU10 ya decía «Ya es favorito» |
| [#176](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/176) | `PerformerDetailAdapter`, `bg_performer_prize_row.xml` | El álbum o premio recién agregado a un artista se resaltaba con `isSelected`, y TalkBack decía «seleccionado» en una fila que nadie había elegido | Ahora se resalta con `isActivated`. El fondo dibuja los dos estados, y `isSelected` queda reservado para los selectores |

### 6.4 Lector de pantalla: lo que cambia se anuncia

Cuando algo cambia en la pantalla como respuesta a una acción, quien no puede verlo necesita escucharlo. En las hojas con teclado numérico, cada tecla modificaba la duración o el precio en silencio, y en dos formularios el foco no llevaba al usuario hacia el error que debía corregir.

| Hallazgo | Componentes | Antes | Después |
|---|---|---|---|
| [#166](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/166) | `fragment_track_create_sheet.xml`, `fragment_collector_album_add_sheet.xml` | Al pulsar una tecla cambiaban la duración o el precio, pero TalkBack no lo decía | Los dos visores tienen `accessibilityLiveRegion="polite"`, así que cada tecla anuncia el valor nuevo |
| [#165](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/165) | `fragment_prize_date_sheet.xml` | Los errores de la hoja «Fecha de premiación» no tenían región en vivo, a diferencia de las demás hojas | Los dos errores son ahora regiones en vivo |
| [#173](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/173) | `AlbumCreateFragment`, `PrizeCreateFragment`, `AlbumCreateViewModel`, `PrizeCreateViewModel` | Al enviar un formulario con errores, el foco se quedaba donde estaba, y con TalkBack había que salir a buscar el error | Cada envío inválido emite desde el ViewModel un evento de una sola vez, y la pantalla lleva el foco al primer campo de texto con error. TalkBack lo sigue. Esto funciona también en un segundo envío inválido; escribir no emite el evento, y el evento no se repite si la pantalla se recrea |

### 6.5 Lector de pantalla: estructura y agrupación

Una pantalla puede tener toda la información correcta y aun así ser difícil de recorrer si cada dato se lee por separado o si el lector no sabe dónde empiezan las secciones. Estos ajustes agrupan lo que va junto y le dan a TalkBack la estructura que la pantalla ya mostraba visualmente.

| Hallazgo | Componentes | Antes | Después |
|---|---|---|---|
| [#168](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/168) | `item_album_detail_track.xml`, `AlbumDetailAdapter` | Cada canción del detalle se leía en tres focos: el número, el nombre y la duración | Ahora es un solo foco: «Canción 3, Decisiones, 4:05» |
| [#176](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/176) | `view_album_detail_info.xml`, `item_collector_contact.xml` | El sello, la fecha y las canciones del álbum, y el teléfono y el correo del coleccionista, se leían separados de su etiqueta | Cada ficha es un solo foco que incluye la etiqueta y el valor |
| [#175](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/175) | `AlbumAdapter`, `strings.xml` | El número de posición del catálogo se veía, pero no hacía parte de la descripción de la fila | La descripción de la fila incluye ahora la posición visible |
| [#171](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/171) | `TrackCreateBottomSheet`, `CommentCreateBottomSheet`, `CollectorAlbumAddSheet`, `PrizeDateBottomSheet` | Los títulos de las cuatro hojas no tenían rol de encabezado, aunque los de las pantallas sí | Son encabezados con `ViewCompat.setAccessibilityHeading`, así que se puede llegar a ellos con la navegación por encabezados de TalkBack |
| [#176](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/176) | `AlbumCreateFragment` | La fecha de lanzamiento de HU07 se anunciaba como campo de texto, aunque al tocarla se abre un calendario | Se anuncia como botón, gracias a un `AccessibilityDelegate` como el que ya usaba `PrizePickerFragment` |
| [#176](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/176) | `AlbumCreateFragment`, `CommentCreateBottomSheet` | Los chips de género, sello y «¿Quién comenta?» se leían sin su grupo, porque la etiqueta que está encima no se lee junto con el chip | Cada chip menciona su grupo después del valor, por ejemplo «Rock, Género» o «Ana Lucía Pardo, autor del comentario». La valoración ya decía «Valoración 3 de 5» |
| [#176](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/176) | `SearchFieldAccessibility` (clase nueva) y los cinco selectores | Los buscadores no tienen una etiqueta visible, solo la pista. En API 21 a 25, la pista desaparecía del nodo de accesibilidad apenas se escribía algo, y TalkBack leía únicamente el texto escrito | Un delegado compartido conserva la pista en todas las versiones, de modo que TalkBack lee el texto y también qué busca el campo |

### 6.6 Operación sin gestos

Por último, había una acción que solo se podía hacer con un gesto. Deslizar hacia abajo para recargar es natural para muchas personas, pero resulta difícil con TalkBack, con switch access o con movilidad reducida.

| Hallazgo | Componentes | Antes | Después |
|---|---|---|---|
| [#172](https://github.com/misw-is-aplicaciones-moviles/MobileVynils/issues/172) | `view_state_empty.xml`, `AlbumListFragment`, `PerformerListFragment`, `CollectorListFragment` | Una lista vacía solo se podía recargar deslizando hacia abajo | El estado vacío muestra el botón «Actualizar», que ejecuta la misma recarga que el gesto. Reutiliza el botón secundario de «Reintentar» que ya existía en el estado de error |

---

## 7. Buenas prácticas que la app ya cumplía

La revisión no solo sirvió para encontrar problemas. También confirmó que buena parte de lo que construimos en los sprints anteriores ya seguía buenas prácticas de accesibilidad, y que esas prácticas se conservaron:

- El título de cada pantalla y las secciones de los detalles ya estaban marcados como **encabezados** con `ViewCompat.setAccessibilityHeading`.
- Las filas de álbumes, artistas, coleccionistas, comentarios, premios, integrantes y favoritos se leían como **una sola unidad**: ocultan sus textos internos y leen un `contentDescription` armado en código.
- Las **imágenes decorativas** (el disco, la textura, los chevrones y los íconos de estado) no se anuncian, y la portada solo se anuncia cuando tiene descripción.
- Los **botones de ícono** tienen nombre: Volver, Cerrar, «Borrar último dígito» y el botón flotante, cuya descripción cambia según la pantalla.
- Los **mensajes de estado** se anuncian. La carga, los errores, `NoticeView` y casi todos los errores de formulario usan `accessibilityLiveRegion="polite"`.
- Los **objetivos táctiles** ya respetaban, en su mayoría, el mínimo: `min_touch_target = 48dp`, botones principales de 52 dp, chips con `ensureMinTouchTargetSize` y estrellas de 48 dp.
- Los selectores de HU12, HU14 y HU15 ya exponían su **estado** con `isSelected`, `setStateDescription` o un `AccessibilityDelegate`. De hecho, fue el patrón que copiamos para HU10 y HU11.
- Los **errores no dependen solo del color**: cada uno tiene un texto y, además, el borde del campo se engrosa.
- Todo el texto está en `sp` y la app **no bloquea la orientación** de la pantalla.
- Las descripciones nuevas están en `strings.xml`, sin valores literales en el código, y sus claves quedaron documentadas en `docs/10`.

---

## 8. Pruebas de regresión

Como ninguna corrección debía alterar el comportamiento de la app, cada una se verificó de dos maneras: con las pruebas que ya existían y con pruebas nuevas que comprueban los atributos de accesibilidad. Estas últimas son importantes porque protegen el trabajo hecho; si en un cambio futuro alguien quita un `isSelected` o una descripción, la prueba lo detectará.

Las pruebas nuevas fueron las siguientes:

- En `AlbumCreateViewModelTest` y `PrizeCreateViewModelTest` se verifica que cada envío inválido emite el evento de foco, incluso el segundo, y que escribir no lo emite.
- En las E2E de HU07 y HU13 se comprueba que el foco va al nombre después del primer envío, pasa al campo que se toca y vuelve al nombre en el segundo envío inválido.
- En las E2E de HU10 y HU11 se valida el `isSelected` de la opción elegida y que la pista del buscador se conserve después de escribir.
- En las E2E de HU14 y HU15 se valida el `isActivated` de la fila resaltada en el detalle.
- En las E2E de HU07 y HU09 se valida que los chips mencionen su grupo.
- Se agregó `AccessibilityMatchers`, con matchers de Espresso compartidos para estos atributos.

El botón «Actualizar» usa la misma recarga que ya está cubierta por las pruebas unitarias.

Los resultados fueron estos:

| Ejecución | API 21 | API 37 |
|---|---|---|
| `spotlessCheck detekt lintDebug testDebugUnitTest` | 599 de 599 pruebas unitarias aprobadas. Lint con 0 errores y los mismos 74 avisos que ya tenía `develop` | — |
| E2E completas, con la semilla restaurada en cada lote | 176 de 176 | 176 de 176 |
| E2E de las 12 clases relacionadas con la lista vacía y la lectura de detalles, selectores y formularios | 89 de 89 | 89 de 89 |
| E2E del foco en el primer error de HU07 y HU13 | 13 de 13 | 13 de 13 |

---

## 9. Conclusiones

Esta revisión nos dejó claro que una app puede verse bien y aun así ser difícil de usar para muchas personas. El Scanner nos mostró lo que se ve: una barra inferior con poco contraste, teclas pequeñas y filas que cortaban el texto cuando la fuente era grande. El análisis del código nos mostró lo que solo se oye. El caso más claro fue el del estado del álbum: una persona con TalkBack podía agregar un álbum a su colección sin saber si lo había marcado como disponible o no. Ninguna de las dos herramientas habría bastado por sí sola.

Lo que aprendimos con este ejercicio se resume en cinco ideas, que ahora forman parte de las reglas de diseño de la app en `docs/05`:

- **El contraste se mide, no se supone.** Un gris que parece legible puede quedar por debajo del 4.5:1. El texto va en carbón o en grafito, y la ceniza queda solo para elementos decorativos.
- **Todo lo que se toca mide al menos 48 dp.** Unos pocos dp de diferencia separan un toque cómodo de uno fallido.
- **Los tamaños fijos rompen el texto.** Las filas y los campos deben tener un tamaño mínimo y crecer con la fuente del sistema.
- **Lo que se elige expone su estado, y lo que cambia se anuncia.** Un color o un relleno no le dicen nada a quien usa lector de pantalla.
- **Cada elemento se lee en un solo foco**, junto con su etiqueta o su grupo, para que la pantalla tenga sentido al recorrerla con TalkBack.

También aprendimos que la accesibilidad no es una tarea que se hace una vez. Las nuevas pruebas de Espresso verifican estos atributos en API 21 y API 37, así que si un cambio futuro los rompe, las pruebas lo van a detectar. Con esto, Vinilos queda más cerca de ser una app que cualquier persona puede usar, sin cambiar lo que la app hace.
