# Informe de pruebas Monkey — Vinilos

Exploración aleatoria de Vinilos en un teléfono físico. El informe fija las condiciones y las semillas, documenta la primera sesión, el defecto que esa sesión dejó en el registro, la corrección aplicada, la segunda sesión sobre la build corregida y, al cierre, la comparación de las dos sesiones.

Fecha de las dos sesiones: 22 de noviembre de 2026 (UTC−5).

## 1. Condiciones

| Dato | Valor |
|---|---|
| Dispositivo | Samsung SM-S928B, serie `R5CX912A20B` |
| Sistema | Android 17, API 37 |
| Build del sistema | `samsung/e3qxxx/e3q:17/CP2A.260605.016/S928BXXS6EZJ1:user/release-keys` |
| Paquete | `co.edu.uniandes.vinilos` |
| Versión | `3.0.0b`, versionCode 3, minSdk 21, targetSdk 36 |
| Actividad de lanzamiento | `co.edu.uniandes.vinilos.MainActivity` |
| Repositorio | rama `develop`, commit `1641c87` |
| Pantalla | encendida al empezar cada sesión |

Vinilos tiene una sola actividad. El catálogo, el detalle de un álbum, artistas, coleccionistas y el resto de pantallas son fragmentos. Monkey solo escribe `MainActivity` cuando vuelve a abrir la aplicación. El paso de un fragmento a otro no aparece como un cambio de actividad.

El criterio de la prueba es el de la estrategia del proyecto: un crash o un ANR de `co.edu.uniandes.vinilos` es un defecto. Una semilla es válida cuando Monkey inyecta los 2000 eventos y el proceso sigue vivo.

Cada semilla se preparó igual:

1. Se vació el buffer de logcat.
2. Se detuvo el proceso con `am force-stop co.edu.uniandes.vinilos`.
3. Se despertó la pantalla.
4. Se abrió `MainActivity` y se esperaron 3 segundos.
5. Se ejecutó Monkey y se guardó toda su salida.
6. Se copió el buffer de fallos del sistema.

El comando, igual en las seis corridas salvo la semilla, fue:

```text
adb -s R5CX912A20B shell monkey -p co.edu.uniandes.vinilos --pct-syskeys 0 --pct-anyevent 0 --throttle 200 -s SEMILLA -v 2000
```

| Parámetro | Efecto |
|---|---|
| `-p co.edu.uniandes.vinilos` | Solo deja arrancar actividades de Vinilos. Otro paquete queda en el registro como `Rejecting start`. La excepción es el launcher de Inicio, categoría `HOME`, que Monkey permite para que el sistema no entre en ANR. Después vuelve a Vinilos con un `:Switch:` hacia `MainActivity`. |
| `--pct-syskeys 0` | No envía teclas de sistema: Inicio, Atrás, volumen ni llamada. |
| `--pct-anyevent 0` | No envía una tecla al azar. Esa categoría también puede producir Inicio, Atrás o Recientes. |
| `--throttle 200` | Espera 200 ms entre eventos. |
| `-s` | Semilla del generador. La misma semilla repite la misma secuencia de eventos. |
| `-v` | Un nivel de detalle. Escribe la configuración, una marca cada 100 eventos, los cambios de actividad y el cierre. No imprime cada toque. |
| `2000` | Cantidad de eventos. Va al final y no es un argumento de `-v`. |

Al dejar en cero las teclas de sistema y la tecla cualquiera, Monkey reparte el 100 % entre las categorías restantes. El registro anotó el mismo peso en todas las corridas:

| Categoría | Peso | Eventos sobre 2000 |
|---|---:|---:|
| Toque | 17.6 % | 353 |
| Arrastre | 11.8 % | 235 |
| Pellizco | 2.4 % | 47 |
| Trackball | 17.6 % | 353 |
| Navegación direccional | 29.4 % | 588 |
| Navegación mayor (menú y centro) | 17.6 % | 353 |
| Cambio de actividad dentro del paquete | 2.4 % | 47 |
| Giro de teclado | 1.2 % | 24 |
| Rotación, permisos, teclas de sistema y tecla cualquiera | 0 % | 0 |

Esos números son el reparto configurado, no un conteo línea por línea. Con un solo `-v`, el archivo muestra una muestra de trackball, los reinicios de `MainActivity` y la marca `// Sending event #N` cada 100 eventos.

Esta prueba se hizo en el teléfono con API 37. No incluye el emulador de API 21.

Los giros de teclado no son un fallo de Vinilos. Monkey intenta abrir `/dev/input/event0` y este Samsung responde `FileNotFoundException` con `EACCES`. Esos eventos quedan en `Dropped: flips` y la corrida continúa. El contador `## Network stats` también es de Monkey: en todas las corridas anotó el tiempo como sin wifi y sin datos móviles. No es una comprobación de que el catálogo haya cargado.

## 2. Semillas

Se usaron tres semillas para recorrer tres secuencias distintas con el mismo comando.

| Semilla | Papel |
|---:|---|
| 42 | Primera secuencia. Sirve de referencia reproducible. |
| 43 | Segunda secuencia, independiente de la 42. |
| 44 | Tercera secuencia, independiente de las anteriores. |

Repetir `-s 43` en otra instalación del mismo dispositivo vuelve a emitir los mismos eventos en el mismo orden. Por eso una semilla que aborta se puede volver a correr después de un cambio de código y saber si esa secuencia sigue cerrando la aplicación.

## 3. Primera ejecución

Build instalada a las 13:53:46. Es `3.0.0b` sobre el commit `1641c87`, sin el cambio de navegación que se describe más adelante. La sesión corrió de las 14:17:14 a las 14:18:56.

| Semilla | Inicio | Fin | Duración de Monkey | Eventos | Salida del proceso | Cierre |
|---:|---|---|---:|---:|---:|---|
| 42 | 14:17:14 | 14:18:42 | 83.7 s | 2000 de 2000 | 0 | `// Monkey finished` |
| 43 | 14:18:42 | 14:18:51 | 5.7 s | 153 de 2000 | 153 | `** Monkey aborted due to error.` |
| 44 | 14:18:51 | 14:18:56 | 0.8 s | 15 de 2000 | 15 | `** Monkey aborted due to error.` |

En las corridas que abortaron, el código de salida del proceso coincidió con la cantidad de eventos inyectados. El registro de Monkey es el que declara el aborto.

### Semilla 42

Inyectó los 2000 eventos en 83 659 ms. No hubo crash ni ANR. El buffer de fallos de esta corrida quedó vacío.

Monkey abrió `MainActivity` 11 veces. Permitió una vez el launcher de Inicio y rechazó dos intentos de abrir Recientes (`com.sec.android.app.launcher`). Perdió 5 giros de teclado. El resto del resumen quedó en cero: `keys=0 pointers=0 trackballs=0 rotations=0`.

### Semilla 43

Monkey alcanzó a abrir `MainActivity` una vez, la del arranque de la corrida. A los 5 715 ms, en el evento 153, escribió:

```text
// CRASH: co.edu.uniandes.vinilos (pid 9083)
** Monkey aborted due to error.
Events injected: 153
```

No hubo giros perdidos ni arranques rechazados antes del crash. El resumen fue `keys=0 pointers=0 trackballs=0 flips=0 rotations=0`. El buffer de fallos conservó la excepción de las 14:18:51.428. El detalle está en la sección 4.

### Semilla 44

Monkey abrió `MainActivity` una vez. A los 828 ms, en el evento 15, escribió:

```text
// CRASH: co.edu.uniandes.vinilos (pid 9531)
** Monkey aborted due to error.
Events injected: 15
```

Después del crash, el sistema intentó mostrar el diálogo de error de Samsung (`com.samsung.android.lool`, acción `com.samsung.android.sm.ACTION_START_APP_ERROR_DIALOG`). Monkey lo rechazó porque ese paquete no está en `-p`. No es un segundo fallo de Vinilos: es el filtro actuando sobre el diálogo que el teléfono abre cuando una app se cae.

El buffer de fallos conservó la excepción de las 14:18:55.867.

## 4. Error encontrado

**Historia:** HU01, lista de álbumes.

**Severidad:** alta. La excepción no está capturada y el proceso termina.

**Build:** `3.0.0b` instalada a las 13:53, commit `1641c87`.

La misma excepción, con destino `albumDetailFragment`, ya estaba en el buffer de fallos del teléfono a las 13:57, antes de las tres semillas de esta sesión.

### 4.1 Síntoma

```text
java.lang.IllegalArgumentException: Navigation action/destination
co.edu.uniandes.vinilos:id/action_albumList_to_albumDetail
cannot be found from the current destination
```

| Semilla | Hora | PID | Evento | Destino en el momento del crash |
|---:|---|---:|---:|---|
| 43 | 14:18:51.428 | 9083 | 153 | `albumDetailFragment`, etiqueta Álbum, clase `AlbumDetailFragment` |
| 44 | 14:18:55.867 | 9531 | 15 | `performerListFragment`, etiqueta Artistas, clase `PerformerListFragment` |

El mensaje es el mismo. Cambia el destino desde el cual se intentó usar la acción del catálogo.

### 4.2 Traza

La pila de las dos semillas coincide. Esta es la de la semilla 43, recortada al clic y a los marcos de la app:

```text
at androidx.navigation.NavController.navigate(NavController.android.kt:904)
at androidx.navigation.NavController.navigate(NavController.android.kt:816)
at androidx.navigation.NavController.navigate(NavController.android.kt:797)
at co.edu.uniandes.vinilos.ui.albums.AlbumListFragment.handle(AlbumListFragment.kt:154)
at AlbumListFragment.onViewCreated$lambda$2(AlbumListFragment.kt:52)
at androidx.lifecycle.LiveData.setValue(LiveData.java:310)
at co.edu.uniandes.vinilos.viewmodels.AlbumListViewModel.onAlbumClicked(AlbumListViewModel.kt:64)
at AlbumListFragment.adapter$lambda$1(AlbumListFragment.kt:33)
at co.edu.uniandes.vinilos.ui.albums.AlbumViewHolder._init_$lambda$1(AlbumAdapter.kt:40)
at android.view.View.performClick(View.java:8863)
at android.view.View$PerformClick.run(View.java:34138)
at android.os.Handler.handleCallback(Handler.java:1095)
```

Los números de línea son los de la build que falló. En esa build, la línea 154 de `handle` era una llamada directa:

```kotlin
findNavController().navigate(
    R.id.action_albumList_to_albumDetail,
    bundleOf(AlbumDetailViewModel.ARG_ALBUM_ID to event.albumId),
)
```

`AlbumListViewModel.onAlbumClicked` solo publica el evento. No comprueba el destino:

```kotlin
fun onAlbumClicked(albumId: Int) {
    _events.value = Event(AlbumListEvent.OpenDetail(albumId))
}
```

El observador registrado en `onViewCreated` recibe ese valor y llama a `handle` en el mismo turno del hilo principal.

### 4.3 Causa

En `nav_graph.xml` la acción pertenece únicamente al catálogo:

```xml
<fragment
    android:id="@+id/albumListFragment"
    android:name="co.edu.uniandes.vinilos.ui.albums.AlbumListFragment">
    <action
        android:id="@+id/action_albumList_to_albumDetail"
        app:destination="@id/albumDetailFragment" />
</fragment>
```

`NavController.navigate(actionId)` busca la acción en el destino actual. Si ese destino ya es el detalle del álbum o la lista de artistas, la acción no existe. Navigation lanza `IllegalArgumentException`. Como nadie la captura, Android cierra el proceso y Monkey aborta la semilla.

El clic llega tarde. `View.performClick` no corre dentro del evento táctil: queda publicado en el `Handler` del hilo principal, y `View$PerformClick.run` está en la traza. Mientras ese mensaje espera, el destino puede cambiar de dos maneras que la app ya hace:

1. Otro toque en una fila ya abrió el detalle. El destino pasa a `albumDetailFragment` de inmediato. La vista del catálogo sigue adjunta durante la animación de salida. Es el caso de la semilla 43.
2. Un toque en la barra inferior ejecuta `MainActivity.openTab`. Esa función hace `popUpTo(albumListFragment)` con `saveState` y navega a la otra pestaña. El destino pasa a `performerListFragment`. El catálogo sale con `MaterialFadeThrough` de 300 ms (`AlbumListFragment.TRANSITION_MILLIS`). Es el caso de la semilla 44, a los 15 eventos: con el rol ya guardado, la app abre en el catálogo y Monkey alcanza a cambiar de pestaña enseguida.

Durante esos 300 ms la vista del catálogo sigue adjunta y su `viewLifecycleOwner` sigue activo. El clic encolado ejecuta `AlbumViewHolder`, el `ViewModel` publica `OpenDetail` y `handle` navega con una acción que ya no corresponde al destino.

La semilla 42 recorre 2000 eventos sin entrar en esa ventana. El fallo depende de la secuencia. No deja el catálogo en un estado roto permanente.

### 4.4 Resultado esperado

Un toque en una fila abre el detalle solo si la pantalla actual sigue siendo el catálogo. Si el destino ya es el detalle, Artistas u otra pestaña, ese toque se ignora y el proceso sigue vivo.

Evidencia de esta sección: `reports/monkey-2026-11-22/monkey-s43.txt`, `crash-s43.txt`, `monkey-s44.txt` y `crash-s44.txt`.

## 5. Solución

No se envolvió `navigate` en un `try/catch`. Eso ocultaría una acción mal escrita. La corrección pregunta el destino y solo entonces navega.

En `RoleNavigation.kt` se agregó `navigateIfOn`:

```kotlin
internal fun NavController.navigateIfOn(
    originId: Int,
    actionId: Int,
    args: Bundle? = null,
) {
    if (currentDestination?.id != originId) return
    navigate(actionId, args)
}
```

`AlbumListFragment.handle` la usa en las dos acciones que solo existen en el catálogo:

- `OpenDetail` exige `R.id.albumListFragment` y usa `action_albumList_to_albumDetail`.
- `OpenCreateAlbum` exige el mismo origen y usa `action_albumList_to_albumCreate`. El botón de crear álbum tiene la misma ventana de 300 ms. Estas semillas no lo hicieron fallar, y queda cubierto por la misma guarda.

`OpenRoleSelector` no cambió. Sigue en `navigateToRoleSelector`, que abre `roleSelectFragment` por id de destino, con `popUpTo` de todo el grafo. Esa ruta es válida desde cualquier pantalla.

La misma guarda se aplicó en las otras listas, porque `openTab` las saca de la misma forma:

- `PerformerListFragment` exige `performerListFragment` antes de `action_performerList_to_performerDetail`.
- `CollectorListFragment` exige `collectorListFragment` antes de `action_collectorList_to_collectorDetail`.

Esas dos listas no aparecen en las trazas de las 14:17. El cambio cubre el mismo hueco. No responde a un segundo crash observado en esta prueba.

`:app:compileDebugKotlin` compiló con este código. La build se instaló con `:app:installDebug` en el SM-S928B a las 16:33:13. Los archivos distintos respecto de `1641c87` son `RoleNavigation.kt`, `AlbumListFragment.kt`, `PerformerListFragment.kt` y `CollectorListFragment.kt`.

## 6. Segunda ejecución

Misma preparación, mismo comando y las mismas semillas 42, 43 y 44, sobre la instalación de las 16:33. La sesión corrió de las 16:33:25 a las 16:37:50.

| Semilla | Inicio | Fin | Duración de Monkey | Eventos | Salida del proceso | Cierre | Crash | ANR |
|---:|---|---|---:|---:|---:|---|---|---|
| 42 | 16:33:25 | 16:34:53 | 83.6 s | 2000 | 0 | `// Monkey finished` | No | No |
| 43 | 16:34:53 | 16:36:19 | 82.4 s | 2000 | 0 | `// Monkey finished` | No | No |
| 44 | 16:36:19 | 16:37:50 | 87.3 s | 2000 | 0 | `// Monkey finished` | No | No |

El buffer de fallos de las tres corridas quedó vacío. No hay `FATAL EXCEPTION` ni ANR de Vinilos. La última marca `// Sending event #N` de cada archivo es la 1900, y el cierre confirma los 2000 eventos.

En las tres corridas el resumen de eventos perdidos fue `keys=0`, `pointers=0`, `trackballs=0` y `rotations=0`. Solo se perdieron giros de teclado.

### Semilla 42

83 639 ms. Monkey abrió `MainActivity` 11 veces, permitió una vez el launcher de Inicio y rechazó dos intentos de Recientes. Perdió 5 giros de teclado. El contador de red anotó los 83 639 ms como sin conexión.

### Semilla 43

82 403 ms. Monkey abrió `MainActivity` 11 veces y permitió cuatro veces el launcher de Inicio. Rechazó 12 arranques fuera del paquete:

| Paquete rechazado | Veces | Qué intentaba abrir |
|---|---:|---|
| `com.sec.android.app.launcher` | 4 | Recientes |
| `com.samsung.android.app.spage` | 2 | Panel del launcher de Samsung |
| `com.reddit.frontpage` | 1 | Actividad de una notificación |
| `com.huawei.health` | 1 | Acción de enlace de salud |
| `com.twitter.android` | 1 | X |
| `ch.protonvpn.android` | 1 | Proton VPN |
| `com.whatsapp` | 1 | WhatsApp |
| `com.android.settings` | 1 | Ajustes de USB |

Perdió 6 giros de teclado. El contador de red anotó 82 403 ms como sin conexión. El archivo no contiene `IllegalArgumentException` ni `action_albumList_to_albumDetail`.

### Semilla 44

87 328 ms. Monkey abrió `MainActivity` 12 veces y permitió tres veces el launcher de Inicio. Rechazó 22 arranques fuera del paquete:

| Paquete rechazado | Veces | Qué intentaba abrir |
|---|---:|---|
| `com.sec.android.daemonapp` | 6 | Detalle del clima de Samsung |
| `com.sec.android.app.samsungapps` | 2 | Galaxy Store |
| `com.google.android.apps.messaging` | 2 | Mensajes |
| `com.facebook.katana` | 2 | Facebook |
| `com.sec.android.app.launcher` | 2 | Recientes |
| `com.android.settings` | 1 | Ajustes de USB |
| `tv.twitch.android.app` | 1 | Twitch |
| `com.google.android.googlequicksearchbox` | 1 | Aplicación de Google |
| `com.google.android.youtube` | 1 | YouTube |
| `com.samsung.android.voc` | 1 | Samsung Members |
| `com.sec.android.gallery3d` | 1 | Galería |
| `ch.protonvpn.android` | 1 | Proton VPN |
| `com.samsung.android.game.gamehome` | 1 | Game Launcher |

Perdió 11 giros de teclado. El contador de red anotó 87 328 ms como sin conexión. El archivo no contiene la excepción del catálogo ni el diálogo de error de aplicación que apareció cuando el proceso se cerró en la primera sesión.

Los `Rejecting start` de esta sesión son el filtro `-p`. Vinilos no figura como paquete rechazado. El launcher de Inicio se permite con categoría `HOME` y Monkey regresa a `MainActivity`.

Evidencia: `reports/monkey-2026-11-22-fix/`.

## 7. Comparación

Las dos sesiones comparten dispositivo, paquete, versión declarada, comando, semillas y preparación. Cambia la build instalada: a las 13:53 el catálogo navegaba con `navigate` directo; a las 16:33 usa `navigateIfOn`.

| Semilla | Primera sesión, 14:17 | Segunda sesión, 16:33 |
|---:|---|---|
| 42 | 2000 eventos, 83.7 s, `Monkey finished`, 5 giros perdidos, 2 rechazos de Recientes | 2000 eventos, 83.6 s, `Monkey finished`, 5 giros perdidos, 2 rechazos de Recientes |
| 43 | 153 eventos, 5.7 s, abortó por `IllegalArgumentException` con destino Álbum | 2000 eventos, 82.4 s, `Monkey finished`, buffer de fallos vacío |
| 44 | 15 eventos, 0.8 s, abortó por `IllegalArgumentException` con destino Artistas | 2000 eventos, 87.3 s, `Monkey finished`, buffer de fallos vacío |

La semilla 42 termina en las dos builds con la misma forma: 11 reaperturas de `MainActivity`, un permiso de Inicio, dos rechazos de Recientes y 5 giros perdidos. La duración difiere en 20 ms (83 659 ms y 83 639 ms).

Las semillas 43 y 44 son las que cambian de resultado. En la primera sesión el proceso muere al usar `action_albumList_to_albumDetail` fuera del catálogo, a los 153 y a los 15 eventos. En la segunda, esas mismas semillas recorren los 2000 eventos. La excepción no está en sus registros ni en sus buffers de fallos. Al durar la corrida completa aparecen rechazos de otras apps y giros de teclado perdidos, que en la primera sesión no alcanzaron a ocurrir porque el proceso ya había muerto.

Con el criterio de la prueba, la primera sesión produjo un defecto, repetido en dos semillas. La segunda sesión no produjo crash ni ANR.

## 8. Evidencia

| Carpeta | Contenido |
|---|---|
| `reports/monkey-2026-11-22/` | Primera sesión: `monkey-s42.txt`, `monkey-s43.txt`, `monkey-s44.txt`, `crash-s43.txt`, `crash-s44.txt`, `status.txt` |
| `reports/monkey-2026-11-22-fix/` | Segunda sesión: los tres registros, los tres buffers de fallos vacíos, `status.txt`, `environment.txt` |
| `reports/monkey-2026-11-22-comparacion/informe.md` | Este informe |

Las tres carpetas están bajo `reports/`, ignorada por Git.
