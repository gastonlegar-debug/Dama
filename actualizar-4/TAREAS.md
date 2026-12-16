# TAREAS PARA LA IA — leer primero

Proyecto: **Dama Hearthone**. La especificación completa está en `docs/documento-entrega.md` (versión 6). Los recursos listos para usar están en `assets-optimizados/`, el audio en `audio/` y el icono y la pantalla de inicio de Android en `android-recursos/`. **No cambies reglas, habilidades ni diseño.** Haz las tareas en este orden, y al terminar cada una escribe en `INFORME.md` qué cambiaste y qué mediste.

## Tarea 1. Pantalla de carga y tablero de una sola imagen (urgente)

**Problema:** al abrir el juego, las casillas, fichas y fondo aparecen a trozos, como fotos cargándose una a una.

- Muestra una **pantalla de carga con barra de progreso** y no enseñes el juego hasta que todo esté cargado.
- Precarga y decodifica (`img.decode()`) todos los recursos del mundo actual: tablero, fichas, iconos, fondo y elementos de la interfaz. El Inframundo se precarga solo cuando haga falta.
- Dibuja el tablero con **una sola imagen**: `assets-optimizados/<mundo>/tablero/<mundo>_tablero_completo.webp`, usando las medidas de `assets-optimizados/tablero.json`. Elimina las 64 casillas con textura propia. Encima solo van las marcas (selección, destinos, capturas, última jugada) y las fichas.
- **Criterio:** al abrir, se ve la pantalla de carga y después el tablero entero a la vez, sin piezas sueltas.

## Tarea 2. Usar solo los recursos optimizados

- Sustituye todas las referencias a los PNG y JPG originales por los WebP de `assets-optimizados/` (ver `manifest.json`).
- De cada sprite se entrega **un solo tamaño** (el mayor: `_192` para fichas, iconos y avatares). Reduce al tamaño de pantalla al cargarlo y no lo amplíes nunca.
- El audio está en `audio/` (`.mp3`, carpetas `sfx/` y `musica/`; ver `audio/LEEME_AUDIO.txt` para saber qué sonido va con cada evento).
- El menú usa `reino_menu_principal_horizontal.webp`. No amplíes ningún fondo por encima de 1,0×.
- Los marcos nuevos no tienen la línea verde en el borde interior: elimina cualquier recorte o parche que la ocultara.

## Tarea 3. Panel del jugador legible

**Problema:** el nombre «Luz (Tú)» y «12 fichas» se ven grises sobre el pergamino y encima del borde; las etiquetas de las habilidades («2 movs.», «6 movs. / 4 perd.», «10 perdidas») son diminutas y se solapan con el borde de la barra; el panel del rival deja ver las velas del fondo.

- Usa el panel y la barra como **9-slice** con `assets-optimizados/slices.json`. El contenido va dentro del área interior (margen ≥ grosor del borde en pantalla).
- Color de texto: **oscuro `#2A1D10`** sobre el pergamino del Reino y **claro `#F3E6C4`** sobre la piedra del Inframundo. Nada de texto sobre el borde.
- Etiquetas de habilidades de **11 px como mínimo**, legibles, sin tocar el borde de la barra.
- El panel del turno ajeno **no usa opacidad** (deja ver el fondo): atenúalo con `filter: brightness(0.85)`.

## Tarea 4. Fluidez

Aplica la sección 17.4 del documento (solo `transform` y `opacity`, un elemento por ficha, IA en Web Worker, `devicePixelRatio`, partículas en un solo canvas). Añade `?debug=1` con contador de FPS. **Informa de los FPS** en jugada normal, captura múltiple y turno de la IA.

## Tarea 5. Detalles

- Quita `maximum-scale=1` y `user-scalable=no` del `viewport`.
- Ningún botón queda fuera de la ventana (los de arriba a la derecha).
- Selector de dificultad según la sección 19.8.

## Tarea 6. Resto del documento

Recorre la lista de verificación de la sección 20 y marca cada punto como *cumple*, *parcial* o *falta*. Después implementa lo que falte, empezando por la fase 4 (sección 19).

## Tarea 7. Hacer el juego verificable por otra IA

Otra IA (Claude) debe poder construir y probar el juego sin jugarlo a mano.

- Sube el **código completo** (sin `node_modules` ni `dist`) a la rama `juego` de este repositorio, con `package.json`. `npm install` y `npm run build` deben funcionar **sin claves ni servicios externos**.
- En modo prueba (`?test=1`) expón un objeto `window.__dama` con:
  - `listo`: verdadero cuando la carga terminó.
  - `estado()`: JSON con tablero, turno, contadores de movimientos, habilidades disponibles, fichas perdidas y mundo.
  - `mover(filaOrigen, colOrigen, filaDestino, colDestino)` y `usarHabilidad(nombre, objetivo)`.
  - `cargarEscenario(nombre)`, con los escenarios: `inicial`, `captura_multiple`, `coronacion`, `ultima_fila`, `habilidades_disponibles` (contador en 2 y en 6), `inframundo`, `victoria`, `derrota`, `tablas`.
  - `terminarAnimaciones()` y `metricas()` (FPS medio, fotograma máximo y tareas largas).
- Usa una **semilla fija** para todo lo aleatorio (casillas con grieta, jugadas de la IA).
- Añade **pruebas automáticas** de las reglas de las secciones 7.1 a 7.5 del documento, que se ejecuten con `npm test` y muestren el resultado.
- **Criterio:** se puede clonar el repositorio, construirlo, abrirlo en un navegador sin interfaz, cargar cada escenario, capturar la pantalla y medir.

## Tarea 8. Convertir el juego en una app Android (APK)

**Decisión:** el juego se distribuye como una **APK instalable que funciona 100 % en Android y sin conexión**. La web queda como versión de prueba. Los recursos pueden seguir con el peso actual, pero deben ir **dentro** de la app.

Usa **Capacitor** (versión estable actual) para envolver la web en una app nativa:

- Instala `@capacitor/core`, `@capacitor/cli` y `@capacitor/android`. Configura `appId` (por ejemplo `com.damahearthone.app`, editable), `appName` «Dama Hearthone» y `webDir` con la carpeta de compilación.
- Configura el empaquetado para rutas relativas (en Vite, `base: './'`) y comprueba que **todo** se carga en local: recursos, tipografías (autoalojadas, nada de Google Fonts por red), audio y sonidos. **Sin ninguna llamada de red.** Si algo usa un servicio externo o una clave, elimínalo o déjalo con alternativa local. La app debe funcionar en modo avión.
- Quita cualquier dependencia de `ai.studio` o de Cloud Run.
- Ajustes para móvil: `viewport-fit=cover` y márgenes seguros; pantalla completa inmersiva (`@capacitor/status-bar`); vertical y horizontal; zonas de toque de 44 px como mínimo; sin zoom por doble toque.
- Botón «atrás» de Android (`@capacitor/app`): dentro de una partida abre la pausa; en el menú pide confirmar la salida.
- Audio: Android no reproduce sonido hasta el primer toque del usuario. Inicia la música tras la primera interacción y reanúdala al volver a la app.
- Vibración con `@capacitor/haptics` en los eventos de la tabla de la sección 10 (con la opción de desactivarla).
- Mantener la pantalla encendida durante la partida.
- Pausa automática al pasar la app a segundo plano.
- Icono y pantalla de inicio: copia los cinco archivos de `android-recursos/` a una carpeta `assets/` en la raíz del proyecto y genera los recursos de Android con `@capacitor/assets` (ver `android-recursos/LEEME.txt`).
- En móvil, limita las partículas a 25 y `devicePixelRatio` a 2 (sección 17.4).

**Compilación sin instalar nada en tu ordenador:** crea `.github/workflows/android.yml` que, con cada cambio en la rama principal o al lanzarlo a mano, haga: obtener el código, instalar Node, instalar Java (la versión que exija la versión de Capacitor elegida), `npm ci`, `npm run build`, `npx cap sync android`, `./gradlew assembleDebug` y **subir la APK como artefacto** descargable. Añade un `README_ANDROID.md` con los pasos para descargarla e instalarla.

**Criterios de aceptación:** la APK se instala en un móvil Android real; abre sin conexión (modo avión); el botón atrás se comporta como se indica; la música empieza tras el primer toque; las pantallas no se cortan en móviles con muesca; el juego se mueve sin tirones perceptibles en un móvil de gama media.

## Tarea 9. Correcciones tras revisar las capturas (16/12/2026)

Las tareas 1, 2, 3 y 8 se dieron por hechas; esto es lo que falta pulir. No cambies reglas, habilidades ni diseño.

1. **Fondo negro detrás del tablero.** Se ve un cuadrado negro alrededor del tablero (y detrás de la ventana de pausa). Es un fallo del archivo anterior. Se sustituyen `assets-optimizados/reino/tablero/reino_tablero_completo.webp` e `inframundo_tablero_completo.webp` por versiones **transparentes fuera del marco**. Vuelve a copiarlos al proyecto y elimina cualquier fondo negro que se haya puesto detrás.
2. **Ventana de pausa** (y cualquier ventana con el panel):
   - El título «Juego en Pausa» debe ir **dentro** del área interior del panel, en `#2A1D10`, nunca sobre el borde.
   - Los botones anchos tienen los ornamentos aplastados y se solapan entre sí. Altura mínima de **64 px** y separación de **12 px** como mínimo. Si hace falta menos altura, reduce la escala del borde a 0,25 (ver `slices.json`).
   - Ancho máximo de los botones: 420 px.
3. **Panel del jugador.**
   - «Sombra (IA)» aparece cortado («Sombra (…») y «2/6» se sale del panel. Amplía el panel o reduce la fuente hasta que quepa todo.
   - El nombre del jugador queda pegado al borde superior: bájalo al interior.
   - Las habilidades bloqueadas deben mostrar su condición (por ejemplo «6 movs. / 4 perd.», «10 perdidas») en 11 px o más.
4. **Modo producción.** La «N» negra de la esquina inferior izquierda es el indicador de desarrollo de Next.js. No debe aparecer en la versión final ni en la APK: genera la exportación estática de producción (`output: 'export'`).
5. **Flujo de compilación.** Comprueba que `.github/workflows/android.yml` se ejecuta con cada `push` a la rama `juego` y también manualmente (`workflow_dispatch`).

Al terminar, actualiza `INFORME.md`.

## Tarea 10. Últimos retoques visuales (16/12/2026)

1. **Botones del menú.** «Jugar contra la IA» y «2 jugadores (local)» son más anchos que el selector de dificultad (unos 586 px frente a 480 px). Ponles el **mismo ancho que el selector** y una altura de 72 px como mínimo. «Habilidades» y «Opciones» se mantienen.
2. **Etiquetas de las habilidades bloqueadas** en la barra de habilidades (fondo morado oscuro): texto en **`#F3E6C4`**, de 11 px como mínimo. Con el texto oscuro actual no se leen.
3. **Informe.** Indica en `INFORME.md` el estado de las Tareas 4, 5, 6 y 7.

