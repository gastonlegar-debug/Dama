# TAREAS PARA LA IA — leer primero

Proyecto: **Dama Hearthone**. La especificación completa está en `docs/documento-entrega.md` (versión 6). Los recursos listos para usar están en `assets-optimizados/`. **No cambies reglas, habilidades ni diseño.** Haz las tareas en este orden, y al terminar cada una escribe en `INFORME.md` qué cambiaste y qué mediste.

## Tarea 1. Pantalla de carga y tablero de una sola imagen (urgente)

**Problema:** al abrir el juego, las casillas, fichas y fondo aparecen a trozos, como fotos cargándose una a una.

- Muestra una **pantalla de carga con barra de progreso** y no enseñes el juego hasta que todo esté cargado.
- Precarga y decodifica (`img.decode()`) todos los recursos del mundo actual: tablero, fichas, iconos, fondo y elementos de la interfaz. El Inframundo se precarga solo cuando haga falta.
- Dibuja el tablero con **una sola imagen**: `assets-optimizados/<mundo>/tablero/<mundo>_tablero_completo.webp`, usando las medidas de `assets-optimizados/tablero.json`. Elimina las 64 casillas con textura propia. Encima solo van las marcas (selección, destinos, capturas, última jugada) y las fichas.
- **Criterio:** al abrir, se ve la pantalla de carga y después el tablero entero a la vez, sin piezas sueltas.

## Tarea 2. Usar solo los recursos optimizados

- Sustituye todas las referencias a los PNG y JPG originales por los WebP de `assets-optimizados/` (ver `manifest.json`).
- Usa el tamaño `_192` si `devicePixelRatio` ≥ 1,5 y el `_128` en el resto (fichas, iconos, avatares). No reduzcas imágenes grandes en vivo.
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
