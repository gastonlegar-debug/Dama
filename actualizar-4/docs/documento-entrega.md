# Dama Hearthone

*Documento de entrega para desarrollo: recursos, medidas, colores, animaciones y efecto de cada acción*

**Versión 11 · 16/12/2026.** Ver el registro de cambios en la sección 27.

## 1. Cómo usar este documento

El paquete `dama-hearthone-assets.zip` contiene todos los recursos gráficos ya recortados (PNG con transparencia y JPG para fondos). Este documento explica **qué hace cada archivo, a qué tamaño usarlo, qué colores aplicar, cuánto dura cada animación y qué debe pasar en pantalla con cada acción**. Los valores marcados como *valor de partida* están pensados para ajustarse al probar el juego.

**Motor recomendado:** cualquiera. Los tiempos y porcentajes son independientes del motor. Gratuitos y adecuados: Godot, Phaser (web) o Unity. Los efectos de luz funcionan con mezcla aditiva en los tres.

**Resumen del juego en una línea:** damas clásicas 8×8 con captura obligatoria, más un sistema de habilidades que aparecen por movimientos, fichas perdidas y logros, en dos mundos: el **Reino de los Cuentos** y el **Inframundo**.

## 2. Convenciones del paquete

- **Vista cenital:** tablero, fichas, casillas y rocas se dibujaron vistos desde arriba, sin perspectiva. No inclinar ni rotar en 3D.
- **Nombres:** `mundo_elemento_variante`. Los iconos de habilidades llevan el prefijo `icono_`, los efectos `efecto_`.
- **Luz y Sombra:** son los dos jugadores. Luz = sol, ámbar; Sombra = luna, zafiro (violeta en el Inframundo).
- **Resolución:** los recursos son grandes (casi todos entre 290 y 500 px). Reducirlos a su tamaño de pantalla con mipmaps o exportando versiones reducidas (sección 13).
- **Orientación vertical:** los fondos y pantallas son 756×1344 (9:16). Hay fondos horizontales de 1344×756 para los dos mundos.
- **Simetría:** ambos lados del tablero y de la interfaz son idénticos. Ninguna imagen debe espejarse ni modificarse para un solo jugador.

## 3. Inventario de archivos

Las medidas son en píxeles. Todas las rutas parten de `dama-hearthone-assets/`.

### 3.1 Tablero

| Archivo | Medida | Uso |
| --- | --- | --- |
| `reino/tablero/reino_marco.png` | 1024×1024 | Marco con el centro transparente. Hueco: x 138–884, y 139–884 |
| `inframundo/tablero/inframundo_marco.png` | 1024×1024 | Igual. Hueco: x 135–888, y 135–888 |
| `reino/tablero/reino_casilla_clara.jpg` | 1024×1024 | Textura de pergamino para casillas claras |
| `reino/tablero/reino_casilla_oscura.jpg` | 1024×1024 | Textura de musgo sobre piedra para casillas oscuras (jugables) |
| `reino/tablero/reino_tablero_referencia.jpg` | 1024×1024 | Solo referencia visual. No usar en el juego |
| `inframundo/tablero/inframundo_casilla_clara.jpg` | 1024×1024 | Ceniza pálida |
| `inframundo/tablero/inframundo_casilla_oscura.jpg` | 1024×1024 | Roca marrón rojiza de tono medio (jugable) |
| `inframundo/tablero/inframundo_casilla_grieta.jpg` | 1024×1024 | Casilla decorativa con grieta de lava (ver 4.4) |

### 3.2 Fichas, reyes y piezas especiales

| Archivo | Medida | Uso |
| --- | --- | --- |
| `reino/fichas/reino_ficha_luz.png` / `_sombra.png` | 435×435 | Ficha normal |
| `reino/fichas/reino_rey_luz.png` / `_sombra.png` | 436×436 | Rey (medallón con estrella dorada) |
| `inframundo/fichas/inframundo_ficha_luz.png` / `_sombra.png` | 434×434 | Ficha normal del Inframundo |
| `inframundo/fichas/inframundo_rey_luz.png` / `_sombra.png` | 437×437 | Rey del Inframundo |
| `inframundo/fichas/inframundo_ficha_esqueleto.png` | 772×772 | Ficha invocada. **Reducir a 435 px** para igualar al resto |
| `inframundo/fichas/inframundo_ficha_petrificada.png` | 435×435 | Ficha bajo Petrificación (reemplaza al sprite normal mientras dure) |
| `inframundo/fichas/inframundo_casilla_llamas.png` | 436×436 | Casilla en llamas (Belcebú), se dibuja sobre la casilla |
| `inframundo/fichas/inframundo_casilla_crater.png` | 436×436 | Casilla en cráter (Sacrificio) |

### 3.3 Iconos de habilidades (todos 435×435, redondos)

| Archivo | Habilidad |
| --- | --- |
| `reino/iconos/icono_paralisis.png`, `icono_ilusion.png`, `icono_resurreccion.png`, `icono_regresion.png` | Habilidades normales |
| `reino/iconos/icono_rey.png`, `icono_guardian.png`, `icono_cazador.png`, `icono_espiritu.png` | Última fila / poderes delegables |
| `inframundo/iconos/icono_belcebu.png`, `icono_invocacion.png`, `icono_petrificacion.png`, `icono_sacrificio.png` | Habilidades del Inframundo |

### 3.4 Efectos mágicos (luz sobre transparencia, **mezcla aditiva**)

| Archivo | Medida | Efecto |
| --- | --- | --- |
| `comun/efectos/efecto_guardian_circulo.png` | 501×501 | Círculo rúnico azul bajo la ficha con Guardián |
| `comun/efectos/efecto_guardian_escudo.png` | 994×994 | Cúpula de cristal con runas (versión alternativa del escudo; reducir a \~500) |
| `comun/efectos/efecto_espiritu.png` | 488×488 | Fantasma verde agua que acompaña a la ficha con Espíritu |
| `comun/efectos/efecto_paralisis.png` | 487×487 | Anillo de cristal amarillo con rayos |
| `comun/efectos/efecto_ilusion.png` | 498×498 | Remolino violeta (reflejo) |

### 3.5 Fondos y pantallas completas

| Archivo | Medida | Uso |
| --- | --- | --- |
| `reino/fondos/reino_fondo_vertical.jpg` / `_horizontal.jpg` | 756×1344 / 1344×756 | Mesa de roble con musgo y velas |
| `inframundo/fondos/inframundo_fondo_vertical.jpg` / `_horizontal.jpg` | 756×1344 / 1344×756 | Roca negra con lava y braseros |
| `reino/pantallas/reino_menu_principal.jpg` | 756×1344 | Menú: libro cerrado; el tercio superior queda libre para el título |
| `reino/pantallas/reino_victoria.jpg` | 756×1344 | Corona de laurel; centro libre para el emblema del ganador |
| `inframundo/pantallas/inframundo_victoria.jpg` | 756×1344 | Anillo de roca con lava; centro libre |
| `comun/pantallas/derrota_tablas.jpg` | 756×1344 | Círculo de runas tenue; centro libre |
| `comun/pantallas/transicion_al_inframundo.jpg` | 756×1344 | Libro con una página que se quema (ver 9.4) |

### 3.6 Interfaz

| Archivo (prefijo `reino_` o `inframundo_`) | Reino | Inframundo |
| --- | --- | --- |
| `panel_jugador.png` | 1473×604 | 1494×625 |
| `barra_habilidades` | 1070×172 | 1284×249 |
| `cinta_aviso.png` | 480×116 | 466×156 |
| `boton_ancho_normal` / `_pulsado` / `_deshabilitado` | 426×309 | 434×319 |
| `boton_pausa`, `_cancelar`, `_reiniciar`, `_sonido` | ≈290×290 | ≈291×291 |
| `contador_vacio` / `_lleno` | 205×205 | 205×205 |
| `contador_hito_vacio` / `_lleno` | 290×290 | 308–311 |
| `retrato_luz` / `_sombra` | 463 / 451 (centro transparente) | 476 / 470 (centro transparente) |
| `emblema.png` | 751×751 | 952×952 |

### 3.7 Decoración del Inframundo (`inframundo/decoracion/`, 329–368 px)

Seguras para colocar en los bordes y sobre el fondo, fuera de las casillas: `roca_pinchos_a`, `roca_pinchos_b`, `roca_vetas_lava`. **No usar sobre el tablero:** `roca_columna_disco` (parece una ficha) y `roca_crater_lava` (se confunde con el cráter de Sacrificio). `roca_calavera` solo como decoración de fondo.

## 4. El tablero

### 4.1 Geometría

1. Dibuja el fondo del mundo a pantalla completa.
2. Coloca el marco cuadrado centrado. Su ancho en pantalla es `W` (≥ 90 % del lado corto de la pantalla).
3. El hueco jugable es: **Reino** 746×746 px del marco de 1024 → ocupa el 72,9 % de `W`, con inicio en el 13,5 % izquierdo y el 13,6 % superior. **Inframundo:** 754 px → 73,6 % de `W`, inicio en el 13,2 %.
4. Lado de casilla `c = hueco / 8`. Con un marco de 1024 px: 93,3 px (Reino) y 94,2 px (Inframundo).
5. Las casillas van **detrás** del marco y se extienden 1 % bajo el borde para evitar rendijas.

### 4.2 Coordenadas y colores de casilla

Columnas A–H de izquierda a derecha y filas 1–8 de abajo hacia arriba (desde la perspectiva del jugador de abajo). La casilla A1 (inferior izquierda) es oscura. **Solo se juega en las casillas oscuras.**

### 4.3 Texturas

Las texturas son grandes y no están hechas para repetirse sin juntas. Para que las casillas no se vean iguales, se asigna a cada casilla un recorte aleatorio de la textura (por ejemplo, 25 % del tamaño original) y se **guarda en la partida** para que no cambie de un fotograma al siguiente. En el Inframundo las casillas oscuras llevan además un velo oscuro del 10 % para que contrasten con las fichas.

### 4.4 Casillas decorativas y rocas (Inframundo)

Elige 4 a 6 casillas oscuras al azar al comenzar la partida y dibuja encima `inframundo_casilla_grieta.jpg`. Son **solo decorativas**: no cambian ninguna regla. Las rocas decorativas se colocan fuera del tablero, **de forma simétrica**, y nunca interceptan toques.

### 4.5 Marcas sobre las casillas

| Marca | Reino | Inframundo | Duración / ritmo |
| --- | --- | --- | --- |
| Ficha seleccionada | Halo dorado `#E8B84A` | Halo naranja `#FF7A1A` | Respira 1,2 s |
| Destino libre | Punto de luz marfil | Brasa pequeña | Parpadeo 1,4 s |
| Destino de captura | Anillo rojo `#E0453A` | Anillo rojo con grieta | Parpadeo 1 s |
| Captura obligatoria | Borde rojo en la ficha | Borde rojo y vapor | Pulso 1 s |
| Última jugada | Tinte dorado, 22 % | Tinte rojo ceniza `#B5452E`, 30 % | Fijo |
| Objetivo de habilidad | Resplandor del color del poder | Igual, más brillo | Parpadeo 1 s |

## 5. Las fichas en pantalla

- **Tamaño:** el sprite mide el **92 % de la casilla** (el disco ocupa ≈ 85 %). Se centra en la casilla.
- **Orden de dibujo:** las fichas de filas inferiores van por encima de las superiores, así el efecto de las coronas o los resplandores no queda tapado.
- **Capa de estado:** los estados se dibujan sobre el sprite, nunca lo sustituyen (excepto Petrificación y esqueleto, que usan su propio sprite).

| Estado | Cómo se muestra |
| --- | --- |
| Normal | Sprite + sombra corta (desplazada 3 px) |
| Seleccionada | Sube 8 % de la casilla, sombra más larga, halo según 4.5 |
| Obligada a capturar | Pulso rojo en el contorno, 1 s |
| Rey | Sprite `rey_*` |
| Guardián | `efecto_guardian_circulo.png` bajo la ficha, giro lento (20 s por vuelta), 70 % de opacidad |
| Espíritu | `efecto_espiritu.png` a un lado, flotando ±3 px en 2 s |
| Cazador | Estela roja hacia atrás y símbolo de daga sobre la ficha |
| Paralizada | `efecto_paralisis.png` encima, 80 % de opacidad; sprite al 70 % de saturación |
| Ilusión (solo la ve quien la activó) | `efecto_ilusion.png` sobre la ficha señuelo; para el rival el señuelo parece una ficha normal |
| Petrificada | Sprite `inframundo_ficha_petrificada.png` en lugar del normal |
| Esqueleto | Sprite `inframundo_ficha_esqueleto.png` + aro de color del dueño (naranja Luz, violeta Sombra) |
| Con Belcebú | Aura naranja y cuernos de fuego pequeños (partículas) |

## 6. Paleta de colores

Los valores salen de las imágenes y del prototipo; ajusta si al probar el contraste no es bueno.

### 6.1 Jugadores y mundos

| Elemento | Reino | Inframundo |
| --- | --- | --- |
| Luz | Ámbar `#F2A93B` | Naranja incandescente `#FF7A1A` |
| Sombra | Zafiro `#2F5BD0` | Violeta `#8B4FD6` |
| Texto sobre panel | Oscuro `#2A1D10` | Claro `#F3E6C4` |
| Marco / detalles | Oro `#E8B84A` | Hierro `#4A4A52` con lava `#FF7A1A` |
| Alerta | Rojo `#E0453A` | Rojo `#E0453A` |

### 6.2 Habilidades (color único, usado en icono, resplandor y efecto)

| Habilidad | Color |
| --- | --- |
| Parálisis | Amarillo `#F4D21F` |
| Ilusión | Violeta `#C04FE0` |
| Resurrección | Dorado blanquecino `#FFE9A8` |
| Regresión | Cian `#3CC9E8` |
| Rey | Oro `#E8B84A` |
| Guardián | Azul acero `#4F7FB5` |
| Cazador | Carmesí `#C8283C` |
| Espíritu | Verde agua `#5FD8C0` |
| Belcebú | Naranja `#FF7A1A` |
| Invocación | Verde espectral `#7CE08A` |
| Petrificación | Gris piedra `#9A9A9A` |
| Sacrificio | Carmesí oscuro `#B01030` |

## 7. Reglas que hay que implementar

### 7.1 Base

- Tablero 8×8; 12 fichas por jugador en las tres primeras filas, casillas oscuras. Mueve primero Luz.
- Ficha normal: una casilla en diagonal hacia adelante. Captura saltando una ficha enemiga adyacente hacia una casilla libre.
- **La captura es obligatoria**; si hay varias, se puede elegir cualquiera. Tras capturar, si la misma ficha puede capturar de nuevo, **debe continuar** (cadena).
- Una ficha **coronada en medio de una captura termina su turno**.
- Al llegar a la última fila: elegir entre **Rey** (mueve y captura en las cuatro diagonales) o **delegar** un poder desbloqueado a otra ficha propia (la ficha que llegó vuelve a una casilla libre de sus tres primeras filas).
- Gana quien deja al rival sin fichas o sin movimientos legales.

### 7.2 Contadores y habilidades por movimientos

Hay **un solo contador de movimientos por jugador**, que cuenta turnos completados.

| Hito | Reino | Inframundo |
| --- | --- | --- |
| 2 movimientos | Parálisis e Ilusión disponibles | Petrificación e Ilusión disponibles |
| 6 movimientos | Resurrección disponible (se suma) | Igual |
| 7 movimientos | — | Invocación disponible |

- **No se acumulan.** Si no se usan, siguen disponibles hasta usar una.
- **Usar cualquiera reinicia el contador a 0** y todas desaparecen hasta volver a llegar a su hito.
- Solo se activa **una habilidad por turno**.
- La Resurrección por movimientos usa estas reglas; la de fichas perdidas se acumula aparte.

### 7.3 Habilidades por fichas perdidas y por logros

| Habilidad | Condición | Se acumula |
| --- | --- | --- |
| Resurrección (token) | Cada 4 fichas perdidas | Sí |
| Regresión | Al perder 10 fichas; uso único; vuelve a los 10 más | No (uso único) |
| Guardián (desbloqueo) | 3 turnos seguidos sin perder fichas | — |
| Cazador (desbloqueo) | 3 capturas totales | — |
| Espíritu (desbloqueo) | Doble salto (2 fichas en un turno) | — |
| Sacrificio (Inframundo) | Cada 3 fichas perdidas, máximo 2 | Sí, hasta 2 |

### 7.4 Efecto exacto de cada habilidad

| Habilidad | Regla |
| --- | --- |
| Parálisis | Elegir ficha enemiga; no puede moverse ni capturar durante su siguiente turno. No consume turno. |
| Ilusión | Antes de mover: el rival ve un movimiento falso durante su turno. Si intenta capturar el señuelo, se disuelve sin captura y pierde esa jugada. El Rey elige primero el movimiento real y después el falso. |
| Resurrección | Colocar una ficha propia en una casilla libre de las 2 primeras filas; **pierdes el turno**. Si no hay casilla libre, no se puede usar y no se consume. |
| Regresión | Restaura tablero y estados de ficha al de hace una ronda completa (2 medios turnos). No restaura las habilidades ya gastadas. Deshabilitada en el Inframundo. |
| Guardián | La ficha sobrevive a una captura; el escudo se rompe. |
| Cazador | La ficha también captura hacia atrás. |
| Espíritu | Una vez, si la ficha es capturada, vuelve a una casilla libre de la fila inicial. |
| Belcebú (última fila) | La ficha deja en llamas cada casilla que abandona; el rival no puede mover ni aterrizar ahí durante un turno. Los aliados sí. |
| Invocación | Con una ficha seleccionada, invoca un esqueleto en una de sus 4 diagonales libres. No consume turno. El esqueleto hace un solo movimiento o captura y se desintegra. |
| Petrificación | Igual que Parálisis, con otra animación y otro sprite. |
| Sacrificio | Se elimina una ficha propia (no Rey) y se destruye una ficha enemiga adyacente en diagonal, sin saltar. Su casilla queda como cráter un turno. |

### 7.5 Cambio de dimensión

Cuando en el tablero queda **exactamente una ficha por jugador**, se activa la transición (9.4) y comienza **una partida nueva** en el Inframundo (12 fichas por bando, contadores a cero). Ocurre **una sola vez**; si vuelve a quedar una ficha por bando, la partida termina en tablas.

## 8. Interfaz

### 8.1 Distribución

- **Vertical (móvil):** panel del rival arriba (girado 180° en modo local), tablero al centro, panel propio abajo. El tablero cuadrado ocupa el ancho disponible.
- **Horizontal:** tablero al centro y un panel a cada lado.
- Ambos paneles son **idénticos** en tamaño y disposición.
- Zonas de toque de **44 px como mínimo** en cualquier botón, casilla o icono.

### 8.2 Panel del jugador

Usa `panel_jugador.png` como **9-slice** (esquinas sin deformar, bordes y centro estirados). Los valores medidos y verificados están en `slices.json` (21.2). Contenido, de izquierda a derecha:

1. **Retrato:** `retrato_luz` o `retrato_sombra` como marco, con el avatar detrás (el centro del marco es transparente).
2. **Nombre y fichas restantes**, con la tipografía del mundo.
3. **Contador de progreso:** fila de círculos (6 en el Reino, 7 en el Inframundo) con los hitos más grandes.
4. **Barra de habilidades** deslizable.
5. **Tokens acumulados** como número (×2, ×3) sobre el icono de Resurrección o de Sacrificio.

Estados: **turno activo** = brillo dorado respirando (1,2 s) al 100 %; **turno del rival** = panel al 70 % de opacidad; **habilidad seleccionada** = el panel se ilumina con el color de la habilidad (4.5/6.2) y un resplandor alrededor del cuadro. **La línea del tablero no cambia de color.**

### 8.3 Contador de progreso

- Círculo pequeño: `contador_vacio` y `contador_lleno` (≈ 14–16 px de diámetro en pantalla). Círculo de hito: `contador_hito_*` (≈ 24 px), con el icono de la habilidad en miniatura encima (60 % del diámetro).
- Cada movimiento enciende el siguiente círculo: cambio de vacío a lleno en 200 ms con una chispa.
- Al usar una habilidad, los círculos se apagan **en cascada de derecha a izquierda, 50 ms entre cada uno** (300 ms en total).

### 8.4 Barra de habilidades

- Contenedor con la imagen `barra_habilidades`, 9-slice horizontal. Iconos de 40 px con separación de 8 px.
- **Deslizable horizontalmente** (arrastre o rueda). Degradado de 24 px en los bordes cuando hay contenido oculto y pequeña flecha indicadora.
- Una habilidad nueva entra **al principio** de la barra con un rebote de 400 ms.
- Bloqueadas: icono gris con la condición en texto pequeño. Deshabilitadas por turno ajeno: opacidad 40 %.

### 8.5 Aviso de habilidad disponible

Cinta (`cinta_aviso`) bajo el panel con el icono: entra con rebote 250 ms, permanece 700 ms y sale en 250 ms (1,2 s en total).

**Regla especial del modo de dos jugadores:** el aviso por movimientos **no muestra el icono de Ilusión** (para no delatar si la tiene). En el resto de las pantallas el icono se muestra normalmente.

### 8.6 Botones

- Botones ancho (`boton_ancho_*`): 9-slice. **Pulsado:** el juego baja el botón 2 px y lo oscurece un 15 %; no depender de que la imagen se vea distinta. **Deshabilitado:** imagen `_deshabilitado` y sin respuesta al toque.
- Botones redondos (pausa, cancelar, reiniciar, sonido): 48 px de diámetro. Al pulsar, escala 0,94 en 80 ms.
- No hay texto dentro de las imágenes: **las etiquetas se escriben con tipografía**.

### 8.7 Tipografías (Google Fonts, licencia abierta)

- **Títulos Reino:** Cinzel Decorative, color marfil `#F3E6C4` o dorado, con sombra suave dorada.
- **Títulos Inframundo:** Metamorphous o Pirata One, naranja `#FF7A1A` con contorno negro y leve resplandor rojo.
- **Textos de interfaz (ambos mundos):** una fuente sencilla y legible, como Nunito Sans.

## 9. Animaciones

### 9.1 Gramática

Toda animación sigue: **anticipación** (60 ms) → **acción** (con aceleración suave al principio y frenado al final) → **reacción** (rebote corto). Una animación nunca se detiene a mitad; si el jugador toca, se acelera hasta su final. Con *reducir movimiento* activado se simplifican los efectos y se acortan al 50 %.

### 9.2 Tiempos de las acciones básicas

| Acción | Duración | Curva |
| --- | --- | --- |
| Seleccionar ficha | 120 ms | Salida suave |
| Movimiento simple | 240 ms | Entrada y salida suaves, arco mínimo |
| Captura simple | 320 ms | Salto en arco; la capturada se rompe a los 160 ms |
| Captura encadenada | 260 ms por salto + 80 ms entre saltos | Continua, nota más aguda en cada salto |
| Aterrizaje | 90 ms | Rebote corto |
| Coronación | 600 ms | Descenso con rebote |
| Cambio de turno | 200 ms | Cambio de brillo entre paneles |

**Objetivo de fluidez:** jugada normal < 0,4 s; captura simple < 0,7 s; habilidad ≤ 1,2 s; todas se pueden saltar con un toque. El siguiente jugador puede empezar a seleccionar mientras acaba la animación anterior.

### 9.3 Animación de cada habilidad

| Habilidad | Secuencia | Duración | Recurso |
| --- | --- | --- | --- |
| Parálisis | Las fichas elegibles pulsan en amarillo; al tocar, cae un rayo (180 ms) y el anillo de cristal envuelve la ficha. Al acabar el turno, se agrieta y se disuelve en chispas. | 800 ms + 300 ms | `efecto_paralisis` |
| Ilusión | Cortina de humo violeta sobre el tablero; la ficha real se mueve y el señuelo aparece temblando. Al capturarlo estalla en humo y pétalos. | 900 ms | `efecto_ilusion` |
| Resurrección | Casillas válidas brillan en dorado; sube un círculo rúnico y baja un pilar de luz (400 ms); la ficha se materializa con destello. | 1000 ms | `icono_resurreccion` + partículas |
| Regresión | Reloj de arena azul gira en el centro; las fichas se deslizan hacia atrás por su ruta; tono azul en pantalla; onda cian final. | 800 ms | `icono_regresion` + filtro |
| Rey | Corona desciende, anillo de luz dorado se expande por el tablero. | 600 ms | `reino_rey_*` |
| Guardián (golpe) | El escudo se resquebraja y explota en fragmentos; la ficha rebota levemente. | 500 ms | `efecto_guardian_circulo` |
| Cazador | La casilla de captura hacia atrás destella en rojo; tajo rápido al capturar. | 320 ms | Partículas |
| Espíritu (retorno) | La ficha capturada se vuelve humo verde y vuela a su fila inicial; el espectro suspira y desaparece. | 800 ms | `efecto_espiritu` |
| Belcebú | Cada casilla que abandona la ficha estalla en llamas (300 ms) y arde un turno; al terminar, brasas y humo. | 300 ms por casilla | `inframundo_casilla_llamas` |
| Invocación | Mano esquelética emerge del suelo con fuego verde (700 ms); el esqueleto actúa y se desmorona en huesos y ceniza. | 700 ms + acción | `inframundo_ficha_esqueleto` |
| Petrificación | Ola gris sube por la ficha; sprite cambia a roca; al acabar, se resquebraja y cae en trozos. | 600 ms + 400 ms | `inframundo_ficha_petrificada` |
| Sacrificio | La ficha se agrieta con luz roja y estalla; un hilo de lava alcanza la ficha enemiga, que se vuelve ceniza; queda un cráter. | 1000 ms | `inframundo_casilla_crater` |

### 9.4 Transición al Inframundo (≈ 6 s, no se puede saltar la primera vez)

1. **0–1 s. Silencio.** Se corta la música; primer plano de las dos últimas fichas.
2. **1–2,5 s. Grieta.** Línea de luz roja parte el tablero; la cámara vibra.
3. **2,5–4 s. Caída.** Se muestra `transicion_al_inframundo.jpg`; el bosque se fragmenta, las fichas caen hacia luz naranja.
4. **4–5 s. Impacto.** Golpe de bajo; título «INFRAMUNDO» en letras de roca ardiendo.
5. **5–6 s. Preparación.** El tablero emerge de la lava y las 24 fichas se colocan una a una (sonido de piedra).

### 9.5 Pantallas finales

- **Victoria:** fondo de victoria del mundo actual con el emblema del ganador (sol o luna) en el centro; lluvia de luz (dorada en el Reino, rojiza en el Inframundo). Fanfarria.
- **Derrota o tablas:** `derrota_tablas.jpg`, nota grave y bruma que cae.
- **Menú principal:** `reino_menu_principal.jpg` con el emblema y el título en el tercio superior; las opciones aparecen como páginas.

## 10. Efecto de cada acción (visual, sonido y vibración)

| Acción | Imagen | Sonido | Vibración |
| --- | --- | --- | --- |
| Seleccionar ficha | Se eleva, halo y destinos | Tintineo corto | Leve |
| Mover | Deslizamiento con rebote | «Toc» de madera (Reino) o piedra (Inframundo) | Ninguna |
| Captura | Salto y rotura en fragmentos | Cristal que se rompe | Media |
| Captura múltiple | Cadena con rastro de luz | Notas cada vez más agudas | Media por salto |
| Llegar a la última fila | Pausa, oscurecer y ventana de elección | Acorde sostenido | Media |
| Coronar Rey | Corona y anillo dorado | Fanfarria corta | Fuerte |
| Delegar poder | Hilo de luz hasta la ficha elegida | Campanilla y susurro | Media |
| Aparece habilidad | Icono con rebote y hito encendido | Campanilla suave | Leve |
| Seleccionar habilidad | Panel iluminado con color del poder | Tono propio | Leve |
| Usar habilidad | Animación del poder (9.3) | Sonido del poder | Fuerte |
| Token por fichas perdidas | Token vuela a la barra | Chime dorado | Leve |
| Perder una ficha | Cristal roto y polvo al panel | Cristal apagado | Media |
| Movimiento ilegal | Rebote y mensaje corto | Golpe seco | Doble leve |
| Fin de turno | Cambio de brillo entre paneles | Tono suave | Ninguna |
| Victoria | Lluvia de luz | Fanfarria | Fuerte |
| Derrota | Tablero que se apaga | Nota grave | Leve |

Mensajes de error cortos: «Debes capturar», «Ficha paralizada», «Sin movimientos».

## 11. Partículas ambientales

| Mundo | Partículas | Movimiento |
| --- | --- | --- |
| Reino | Luciérnagas (amarillo cálido), pétalos, motas doradas | Flotan lento y se apartan de la ficha que se mueve; la bruma se agita tras una captura |
| Inframundo | Brasas (naranja) que suben; ceniza (gris) que cae; chispas en las grietas | La lava de los bordes se enciende con capturas importantes |

Límite de 60 partículas simultáneas en móvil.

## 12. Audio

El paquete `dama-hearthone-audio.zip` incluye la **primera versión** del audio, generada por síntesis para este proyecto (sin muestras de terceros, por lo que no hay licencias externas). Cada sonido viene en `.mp3` (carpeta `audio/` del repositorio). Son sonidos funcionales: conviene escucharlos y sustituir los que no convenzan, **manteniendo el mismo nombre de archivo**. Fuentes gratuitas para reemplazos: Freesound (filtrar por CC0), Kenney.nl y OpenGameArt, revisando la licencia de cada archivo.

### 12.1 Música (bucles continuos que repiten sin corte)

| Archivo | Duración | Uso |
|---|---|---|
| `musica/musica_menu` | 29 s | Menú principal |
| `musica/musica_reino` | 24 s | Partida en el Reino de los Cuentos |
| `musica/musica_inframundo` | 32 s | Partida en el Inframundo |

Reproducir en bucle con volumen de partida del 40 al 50 %. Al entrar al Inframundo, la música del Reino se corta en el segundo 1 de la transición (9.4).

### 12.2 Efectos (`sfx/`)

| Evento | Archivo |
|---|---|
| Seleccionar ficha o habilidad | `ui_seleccion` |
| Cancelar / pulsar botón / abrir pausa o menú / movimiento ilegal | `ui_cancelar` / `ui_boton` / `ui_pagina` / `ui_error` |
| Mover (Reino / Inframundo) | `mover_madera` / `mover_piedra` |
| Captura | `captura_cristal` |
| Captura encadenada (salto 1 a 5, cada uno más agudo) | `captura_cadena_1` … `captura_cadena_5` |
| Perder una ficha | `ficha_perdida` |
| Llegar a la última fila | `ultima_fila` |
| Coronar Rey | `coronacion` (versión corta: `rey`) |
| Delegar poder | `delegar` |
| Aparece una habilidad / token de Resurrección / fin de turno | `habilidad_disponible` / `token_resurreccion` / `fin_turno` |
| Parálisis, Ilusión, Resurrección, Regresión | `paralisis`, `ilusion`, `resurreccion`, `regresion` |
| Guardián (golpe), Cazador, Espíritu (retorno) | `guardian_romper`, `cazador`, `espiritu` |
| Belcebú, casilla en llamas | `belcebu`, `fuego_casilla` (una vez por casilla) |
| Invocación, Petrificación, Sacrificio | `invocacion`, `petrificacion`, `sacrificio` |
| Transición al Inframundo (7,6 s) | `transicion_inframundo` |
| Victoria / derrota / tablas | `victoria` / `derrota` / `tablas` |

**Reglas de uso:** reproducir como mucho un efecto de habilidad a la vez; precargar los efectos antes de empezar la partida; el sonido de la transición debe iniciarse a la vez que su secuencia visual.

## 13. Rendimiento y exportación

- El paquete pesa 34 MB. Para móvil, convertir PNG a **WebP** o a texturas comprimidas del motor y agrupar fichas, iconos y UI en un **atlas** por mundo.
- Tamaños de exportación sugeridos: fichas e iconos a 128 px (para pantallas de alta densidad, 192 px); efectos a 256 px; botones a 96 px; fondos a 1080 px de lado largo.
- Cargar el Inframundo **bajo demanda** (solo si se llega a la transición).
- Efectos de luz: **mezcla aditiva**. Los iconos, fichas y UI usan mezcla normal.

## 14. Accesibilidad

- No depender solo del color: cada habilidad tiene icono, forma y color propios.
- Modo daltónico: añadir patrón a los resplandores (rayas, puntos).
- Opciones: reducir movimiento, desactivar vibración, volumen de música y efectos independientes.
- Textos con contraste suficiente: oscuro sobre pergamino, claro sobre piedra.

## 15. Pendientes y decisiones por confirmar

- **Título del juego:** «Hearthone» se parece a una marca registrada de otra compañía; elegir un nombre propio antes de publicar. El título se compone con tipografía sobre el emblema.
- **Sacrificio** y **Invocación** quedan confirmados por el autor (7.3 y 7.4).
- **Barra de habilidades del Reino:** resuelto; barra y cinta están separadas (21.1).
- **Licencias:** validadas por el autor (términos de uso comercial de la herramienta de IA revisados).
- **Niveles de dificultad de la IA:** propuesta en 19.8, por confirmar.
- **Audio:** primera versión sintetizada incluida (sección 12); revisar a oído y reemplazar los que no convenzan.
- **Animaciones de partículas** por producir.

## 16. Plan sugerido de implementación

1. **Base:** tablero, fichas, movimiento, captura obligatoria, cadenas, coronación y victoria.
2. **Interfaz:** paneles, contador, barra deslizable, selección con resplandor.
3. **Habilidades del Reino:** Parálisis, Resurrección, Ilusión, Regresión; después Rey, Guardián, Cazador y Espíritu.
4. **Pulido del Reino:** animaciones, partículas, audio.
5. **Inframundo:** transición, tablero, Belcebú, Invocación, Petrificación y Sacrificio.
6. **Pantallas:** menú, pausa, victoria, derrota y tablas.
7. **Rendimiento y accesibilidad.**

## 17. Actualización tras las primeras pruebas

La primera versión jugable muestra buen resultado visual, con problemas de nitidez y fluidez. Esta sección fija qué se confirmó, qué recurso se añadió y qué requisitos de calidad son obligatorios.

### 17.1 Decisiones confirmadas

- **Sacrificio** (Pacto de sangre) e **Invocación**: las reglas de 7.3 y 7.4 son definitivas.
- **Licencias** de las imágenes: validadas por el autor.

### 17.2 Recurso nuevo

| Archivo | Medida | Uso |
|---|---|---|
| `reino/pantallas/reino_menu_principal_horizontal.jpg` | 1344×756 | Menú en horizontal. El libro cerrado con la gema ámbar queda a la izquierda del centro (≈ 38 % del ancho), con velas y musgo simétricos a los lados. Colocar el título y los botones en la mitad derecha, o centrarlos sobre un velo oscuro. |

La imagen vertical del menú (756×1344) solo se usa en pantallas verticales. El Inframundo no tiene menú propio.

### 17.3 Hallazgos de las pruebas

| Problema observado | Causa probable | Requisito |
|---|---|---|
| Botones del menú con adornos aplastados | La imagen se estira entera | 9-slice real en botones, paneles y barras |
| Fondos borrosos | Fondo de 1344 px (o 960 px en el ZIP ligero) ampliado hasta 1920 px | Usar el ZIP completo; escalar los fondos 2× con un escalador de IA; no ampliar por encima de 1,0× |
| Menú recortado | Fondo vertical usado en pantalla horizontal | Elegir fondo según la orientación |
| Botones superiores cortados | El diseño se sale de la ventana | Revisar el diseño; ningún botón fuera de pantalla |
| Línea verde fina en el borde del tablero | Posible resto del hueco del marco | Ajustar el recorte del hueco |
| Movimientos poco fluidos | Animación de `left`/`top`, sombras y filtros; redibujado de todo el tablero; IA calculando en el hilo principal; imágenes grandes reducidas en vivo | Requisitos de 17.4 |

### 17.4 Requisitos de rendimiento (obligatorios)

- Animar fichas solo con `transform` y `opacity`. Prohibido animar `left`, `top`, `box-shadow`, `filter` y `backdrop-filter`.
- Cada ficha es un elemento con clave estable y solo se actualiza la que cambia. Las casillas son estáticas.
- `will-change: transform` solo mientras la ficha se anima. Usar Web Animations API o `requestAnimationFrame`, nunca `setTimeout`.
- Un toque acelera o salta la animación en curso. El siguiente jugador puede seleccionar mientras termina.
- La IA rival calcula en un Web Worker. No empieza hasta que termina la animación del jugador y muestra su jugada tras un mínimo de 350 ms. Tiempo de cálculo limitado a 150–300 ms.
- Escena con `devicePixelRatio` (tamaño interno = tamaño CSS × DPR, máximo 2).
- Precargar y decodificar todas las imágenes con `img.decode()` antes de empezar.
- Sprites en WebP del tamaño entregado (21.1), reducidos al tamaño de pantalla. Atlas por mundo; el Inframundo se carga bajo demanda.
- Partículas en un solo canvas: máximo 40 en escritorio y 25 en móvil; pausa con la pestaña oculta; respetar `prefers-reduced-motion`.
- Modo de depuración con `?debug=1`: contador de FPS y tareas largas.

**Criterios de aceptación:** 60 FPS estables en un portátil medio; ningún fotograma por encima de 32 ms; ninguna tarea larga de más de 50 ms durante las animaciones; textos y bordes nítidos con zoom del 125 al 150 %.

### 17.5 Escalado de imágenes

Pasar los fondos y las pantallas por un escalador de IA gratuito (por ejemplo Upscayl) a 2×, y revisar el resultado a simple vista por si aparecen texturas inventadas. Conservar los originales. Fichas, iconos e interfaz no necesitan escalado: se exportan en los tamaños de 17.4.

## 18. Recursos añadidos para la fase 4

| Archivo | Medida | Uso |
|---|---|---|
| `reino/ui/reino_avatar_luz.png` | 433×433 | Avatar de Luz (sol dorado). Va detrás de `reino_retrato_luz` |
| `reino/ui/reino_avatar_sombra.png` | 432×432 | Avatar de Sombra (luna plateada). Va detrás de `reino_retrato_sombra` |
| `inframundo/ui/inframundo_avatar_luz.png` | 433×433 | Sol de lava. Va detrás de `inframundo_retrato_luz` |
| `inframundo/ui/inframundo_avatar_sombra.png` | 432×432 | Luna violeta sobre obsidiana. Va detrás de `inframundo_retrato_sombra` |
| `reino/ui/reino_emblema_ganador_luz.png` | 601×601 | Emblema con corona para la pantalla de victoria de Luz |
| `reino/ui/reino_emblema_ganador_sombra.png` | 602×602 | Emblema con corona para la pantalla de victoria de Sombra |
| `inframundo/iconos/icono_rey.png`, `icono_guardian.png`, `icono_cazador.png`, `icono_espiritu.png`, `icono_ilusion.png`, `icono_resurreccion.png` | ≈ 290×290 | Versión con anillo de hierro de los seis iconos que faltaban en el Inframundo |
| `reino/pantallas/reino_menu_principal_horizontal.jpg` | 1344×756 | Menú horizontal (ver 17.2) |

**Regla de uso:** en el Inframundo se usan siempre los iconos de `inframundo/iconos/`. Los iconos del Reino no se muestran en ese mundo. Los emblemas del ganador son del estilo del Reino; en la victoria del Inframundo se usa el avatar del ganador de ese mundo, a gran tamaño, en su lugar.

### 18.1 Cómo integrar recursos nuevos sin pisar los existentes

Los recursos nuevos se entregan en un ZIP aparte (`dama-hearthone-assets-NUEVOS.zip`) con las mismas rutas del paquete completo. Procedimiento:

1. Hacer una copia de seguridad o un commit antes de empezar.
2. Descomprimir en una carpeta temporal, nunca encima de la carpeta de recursos en uso.
3. Copiar solo esos archivos al proyecto, respetando las rutas.
4. Convertirlos al mismo formato y tamaños que el resto (WebP 1× y 2×).
5. No sobrescribir ninguna versión optimizada existente. Si algo ya existe con el mismo nombre, avisar antes de reemplazarlo.

## 19. Fase 4: pantallas

### 19.1 Flujo

Menú principal → Jugar contra la IA, 2 jugadores (local), Guía de habilidades u Opciones → Partida → Pausa → vuelta a la partida, reinicio, opciones o salida. Al terminar la partida: Victoria, Derrota o Tablas → Revancha o Menú.

### 19.2 Pausa

- Se abre con `boton_pausa` o con la tecla Esc.
- Velo oscuro del 60 % sobre la partida (200 ms). La ventana es `panel_jugador` en 9-slice, centrada, de 70 % del ancho con un máximo de 420 px, y entra subiendo 12 px con aparición gradual (250 ms).
- Botones anchos: Continuar, Reiniciar, Opciones, Salir al menú.
- Durante la pausa se detienen animaciones, partículas, temporizadores y la IA. Tocar fuera de la ventana no la cierra.

### 19.3 Elección en la última fila

- Aparece cuando una ficha llega a la última fila. El tablero se oscurece al 50 % y se muestra una ventana con `panel_jugador`.
- **Reino:** dos opciones, **Rey** (`icono_rey`) o **Delegar** (`icono_guardian`, `icono_cazador`, `icono_espiritu`). Los poderes sin desbloquear salen en gris con su condición escrita debajo.
- **Inframundo:** tres opciones: **Rey**, **Belcebú** o **Delegar**. Se usan los iconos de `inframundo/iconos/`.
- Si elige Delegar: se resaltan las fichas propias válidas, se toca una, un hilo de luz del color del poder viaja hasta ella (500 ms) y la ficha que llegó vuelve a una casilla libre de sus tres primeras filas.
- No se puede cancelar: hay que elegir una opción.
- Iconos de 64 px; zonas de toque de 72 px como mínimo.

### 19.4 Victoria

- Fondo: `reino_victoria.jpg` o `inframundo_victoria.jpg`, según el mundo donde acabó la partida.
- Centro del anillo: emblema del ganador (Reino) o avatar del ganador (Inframundo), con un tamaño del 55 % del diámetro interior del anillo.
- Animación: fundido de 400 ms; el emblema pasa de escala 0,6 a 1 con rebote en 500 ms; los rayos giran una vuelta cada 30 s; lluvia de partículas (doradas en el Reino, brasas en el Inframundo).
- Texto con tipografía del mundo: «Luz gana» o «Sombra gana».
- Estadísticas: capturas, habilidades usadas, cadena de capturas más larga y número de turnos.
- Botones: Revancha y Menú. Fanfarria.

### 19.5 Derrota y tablas

- Fondo `derrota_tablas.jpg` para los dos mundos.
- **Derrota contra la IA:** avatar del jugador atenuado al 60 % en el centro, bruma que cae y nota grave.
- **Tablas** (por ejemplo, quedan una ficha por bando en el Inframundo): los dos avatares fundidos en el centro y acorde neutro.
- Mismo texto de estadísticas y botones que la victoria.

### 19.6 Criterios de aceptación de la fase 4

- Cada pantalla se abre y se cierra con una animación de 200 a 500 ms, sin tirones.
- Ningún botón queda fuera de la ventana ni se deforma; los paneles y botones usan 9-slice.
- Las estadísticas reflejan la partida real y se reinician con la revancha.
- La pausa detiene por completo la IA y las animaciones.
- Se cumplen los requisitos de rendimiento de 17.4 en estas pantallas.

### 19.7 Menú principal (estado observado en la versión publicada)

El menú publicado muestra el fondo `reino_menu_principal_horizontal`, el emblema, el título «DAMA HEARTHONE», el subtítulo «Reino de los Cuentos & Inframundo», un selector de **Dificultad de la IA** (Fácil, Normal, Difícil) y los botones Jugar contra la IA, 2 jugadores (local), Habilidades y Opciones.

Requisitos:

- No bloquear el zoom: quitar `maximum-scale=1` y `user-scalable=no` de la etiqueta `viewport` (accesibilidad).
- Cargar el fondo y el emblema desde el paquete optimizado (21.1), no desde los originales.
- El selector de dificultad usa los niveles de 19.8.

### 19.8 Niveles de dificultad de la IA (propuesta, por confirmar)

| Nivel | Profundidad | Tiempo máximo | Comportamiento |
|---|---|---|---|
| Fácil | 2 jugadas | 150 ms | Elige la mejor jugada el 70 % de las veces y una jugada legal al azar el 30 %. Usa habilidades solo en casos obvios (Resurrección al perder fichas). |
| Normal | 4 jugadas | 250 ms | Elige la mejor jugada. Usa habilidades con reglas simples (Parálisis sobre la ficha más peligrosa, Resurrección al perder fichas). |
| Difícil | 6 jugadas, limitada por tiempo | 300 ms | Evalúa avance, centro y reyes. Usa todas las habilidades planificando una jugada por delante. |

En los tres niveles la IA calcula en un Web Worker (17.4), espera al menos 350 ms antes de mostrar su jugada y **respeta los contadores y condiciones de las habilidades**: no hace trampas.

## 20. Lista de verificación para revisar el proyecto

**Instrucción para la IA de desarrollo:** compara el proyecto actual con este documento, marca cada punto como *cumple*, *parcial* o *falta*, corrige lo que falte sin cambiar reglas ni diseño, y entrega al final un informe breve con lo que cambió y los resultados de FPS medidos.

### 20.1 Base y tablero

- [ ] Tablero 8×8 con marco, casillas con recorte aleatorio fijo y coordenadas correctas (4).
- [ ] Captura obligatoria, cadenas, coronación al terminar la cadena y victoria por bloqueo (7.1).
- [ ] Fichas al 92 % de la casilla, con los estados de la sección 5.
- [ ] Marcas de casilla: selección, destinos, capturas, última jugada (4.5).

### 20.2 Interfaz

- [ ] Paneles idénticos para ambos jugadores, con 9-slice (8.2).
- [ ] Contador de 6 círculos (7 en el Inframundo) con hitos y cascada al reiniciarse (8.3).
- [ ] Barra de habilidades deslizable con degradados y flechas (8.4).
- [ ] Resplandor del panel con el color de la habilidad al seleccionarla; la línea del tablero no cambia de color.
- [ ] Aviso de habilidad disponible sin el icono de Ilusión en el modo de dos jugadores (8.5).
- [ ] Botones anchos y redondos con los estados de 8.6.

### 20.3 Habilidades del Reino

- [ ] Parálisis, Ilusión, Resurrección (por movimientos y por fichas perdidas), Regresión (7.2 a 7.4).
- [ ] Rey, Guardián, Cazador y Espíritu, con sus desbloqueos.
- [ ] Las habilidades por movimientos no se acumulan y el contador se reinicia al usar una.

### 20.4 Inframundo

- [ ] Transición de 6 s (9.4) y partida nueva con contadores a cero (7.5).
- [ ] Tablero con casillas decorativas y rocas simétricas fuera del tablero (4.4).
- [ ] Belcebú, Invocación, Petrificación y Sacrificio con sus reglas y animaciones.
- [ ] Regresión deshabilitada; iconos de `inframundo/iconos/`.

### 20.5 Pantallas

- [ ] Menú con fondo horizontal o vertical según la orientación (17.2).
- [ ] Selector de dificultad con los tres niveles (19.8) y sin bloquear el zoom (19.7).

### 20.7 Carga y presentación

- [ ] Pantalla de carga con barra de progreso; el juego no se muestra hasta tenerlo todo cargado (23).
- [ ] Tablero dibujado con una sola imagen (`tablero_completo`), sin 64 casillas con textura propia (21.4).
- [ ] Texto del panel legible: oscuro sobre pergamino, claro sobre piedra, nunca sobre el borde (8.2).
- [ ] Panel del turno ajeno sin opacidad (se atenúa con `brightness`).
- [ ] Sin línea verde en el borde interior del tablero.
- [ ] Pausa, elección en la última fila, victoria, derrota y tablas (19).

### 20.6 Rendimiento y calidad

- [ ] Todos los requisitos de 17.4 y los criterios de aceptación (60 FPS, fotogramas ≤ 32 ms).
- [ ] Fondos a resolución suficiente (sin ampliar por encima de 1,0×) y sprites en WebP 1× y 2×.
- [ ] Ningún botón fuera de la ventana; sin línea verde en el borde del tablero.

## 21. Paquete optimizado, 9-slice y partículas

El paquete `dama-hearthone-optimizado.zip` es **la versión que debe usar el juego**. Sustituye a los PNG y JPG originales, que quedan como archivo de origen. Todo viene en WebP (4,8 MB en total frente a 38 MB).

### 21.1 Recursos optimizados

- **Carpeta `optimizado/`:** mismas rutas que el paquete original. Cada recurso viene ya reducido al tamaño de uso, de modo que nada se reduce en vivo.
- **`manifest.json`:** lista de cada recurso con su tamaño original y los archivos disponibles.
- **Tamaños entregados:** de cada sprite se entrega solo el tamaño mayor, con su sufijo: `_192` (fichas, reyes, iconos, piezas especiales, rocas y avatares), `_64` (contadores), `_96` (hitos), `_144` (botones redondos), `_240` (retratos) y `_384` (emblemas y efectos). Se reducen al tamaño de pantalla al cargarlos y no se amplían nunca.
- **Sin sufijo (tamaño nativo):** paneles, botones anchos, barras, cintas, marcos, fondos, pantallas y texturas.
- **Piezas nuevas:** `reino_barra_habilidades` (barra sola) y `reino_cinta_aviso` (cinta separada). Los archivos originales de barra con cinta ya no se usan.
- **Fondos:** siguen siendo de 1344 px de lado largo. Para pantallas grandes, escalarlos 2× con un escalador de IA (17.5).

### 21.2 Datos de 9-slice (`slices.json`)

Contiene 12 piezas: los dos paneles de jugador, los tres estados de botón ancho de cada mundo, las dos barras de habilidades y las dos cintas. Para cada una:

- `insets`: píxeles de las esquinas que no se deforman, medidos sobre el archivo nativo.
- `escala_recomendada` y `grosor_en_pantalla_px`: el borde dibujado en pantalla es el inset multiplicado por la escala (por ejemplo, 28 px en los paneles).
- Valores listos para pegar: `css` (`border-image`), `godot_NinePatchRect_patch_margin` y `unity_sprite_border_LBRT`.

Se verificaron estirando cada pieza a varios tamaños y proporciones: las esquinas conservan sus ornamentos y los bordes se estiran sin deformarse. **La cinta solo se estira en horizontal** (insets de arriba y abajo en 0). Los tres estados de un botón usan los mismos insets.

### 21.3 Partículas (`particulas/`)

| Archivo | Uso | Mezcla |
|---|---|---|
| `p_luciernaga`, `p_mota_dorada` | Reino: luciérnagas y motas | Aditiva |
| `p_petalo_blanco`, `p_petalo_dorado` | Reino: pétalos que caen | Normal |
| `p_brasa`, `p_ceniza` | Inframundo: brasas que suben y ceniza que cae | Aditiva y normal |
| `p_humo`, `p_humo_violeta` | Ilusión, transición y Petrificación | Normal |
| `p_chispa`, `p_destello` | Contador, coronación y victoria | Aditiva |
| `p_halo_blanco` | Resplandor genérico tintable (selección, avisos) | Aditiva |
| `p_anillo_blanco` | Onda expansiva tintable (Regresión, coronación) | Aditiva |
| `p_pilar_luz` | Pilar de luz de Resurrección | Aditiva |
| `p_rayo` | Rayo de Parálisis | Aditiva |
| `p_espiritu_verde` | Destello del Espíritu | Aditiva |

Los sprites blancos se tiñen con el color de la habilidad (6.2). Respetar los límites de 11: un solo canvas, 40 partículas como máximo en escritorio y 25 en móvil.

### 21.4 Tablero compuesto (`tablero_completo`)

Para cargar el tablero de una sola vez se entrega, por mundo, **una imagen con las 64 casillas y el marco ya compuestos** (`reino_tablero_completo.webp` e `inframundo_tablero_completo.webp`, 1024×1024), más `tablero.json` con las medidas del hueco y de la casilla. El juego dibuja encima solo las marcas y las fichas.

- La casilla de la fila `f` y la columna `c` empieza en `hueco.x + c × casilla`, `hueco.y + f × casilla`, sobre el lienzo de 1024 px (se escala en proporción al tamaño en pantalla).
- La casilla [0,0] (arriba a la izquierda) es clara; las oscuras, que son las jugables, cumplen que fila + columna es impar.
- En el Inframundo, seis casillas oscuras llevan la grieta decorativa, colocadas de forma simétrica (giro de 180°). Son solo decorativas (4.4).
- Los marcos (`reino_marco`, `inframundo_marco`) se corrigieron: el borde interior ya no tiene la línea verde.

## 22. Flujo de trabajo con el repositorio y Google AI Studio

Google AI Studio solo ve lo que hay en el repositorio. Por eso **todo recurso y toda actualización del documento deben subirse al repositorio**, y la IA debe leer allí sus instrucciones.

| Qué | Dónde en el repositorio |
|---|---|
| Instrucciones para la IA | `TAREAS.md` (raíz) |
| Este documento | `docs/documento-entrega.md` |
| Recursos del juego | `assets-optimizados/` |
| Audio | `audio/` (`sfx/` y `musica/`, en `.mp3`) |
| Icono y pantalla de inicio de Android | `android-recursos/` |
| Guía del repositorio | `README.md` (raíz) |
| Informe de la IA | `INFORME.md` (lo escribe la IA) |

Procedimiento:

1. Subir los paquetes `subir-a-github-1-de-3`, `-2-de-3` y `-3-de-3` desde la web de GitHub (**Add file → Upload files**). La web admite unos 100 archivos por subida, por eso el paquete está dividido en tres partes.
2. Pedir a AI Studio: «Lee `TAREAS.md` del repositorio y haz las tareas en orden».
3. Probar el juego y comprobar los criterios de aceptación de cada tarea.
4. Pasar el resultado (capturas, FPS, `INFORME.md`) a quien mantiene este documento.

Cada versión nueva del documento sustituye a la anterior en `docs/`. Los recursos nuevos se suben a `assets-optimizados/` respetando las rutas; si un archivo ya existe, se reemplaza.

## 23. Hallazgos de la versión publicada (14/12/2026)

| Observación | Causa probable | Solución |
|---|---|---|
| Al abrir el juego, casillas y piezas aparecen a trozos | 64 casillas con textura propia (imágenes de 1024 px) y fondo sin precarga | Pantalla de carga, precarga con `decode()` y tablero de una sola imagen (21.4) |
| «Luz (Tú)» y «12 fichas» casi ilegibles | Texto gris sobre el pergamino y sobre el borde del panel | Texto `#2A1D10` dentro del área interior (8.2) |
| Etiquetas de habilidades diminutas y solapadas con el borde de la barra | Tamaño y colocación | 11 px como mínimo y 9-slice con margen interior (21.2) |
| El panel del rival deja ver las velas del fondo | Opacidad del 70 % sobre todo el panel | Quitar la opacidad; atenuar con `brightness(0.85)` |
| Línea verde fina en el borde interior del tablero | Restos de verde en el borde del hueco de los marcos | Marcos corregidos (21.4) |

Lo que ya funciona bien: la selección con el resplandor del panel, el marcador rojo de destino de captura, los iconos y las fichas, y el tablero una vez cargado.

## 24. Verificación del juego

Para comprobar el juego de forma independiente se usa una escalera de pruebas, de más a menos fiable:

| Nivel | Qué se necesita | Qué se comprueba |
|---|---|---|
| 1. Construir y probar en un navegador sin interfaz | Código completo en la rama `juego`, `npm install` y `npm run build` sin claves externas, y `window.__dama` (Tarea 7 de `TAREAS.md`) | Capturas de cada escenario, reglas, habilidades, pantallas, carga y métricas |
| 2. Archivos de medición del navegador | Perfil de rendimiento de Chrome (pestaña *Performance*, guardado como `.json`) y registro de red (*Network*, exportado como `.har`) | Fotogramas lentos, tareas largas, qué imágenes se cargan y cuánto pesan |
| 3. Evidencias a mano | Capturas de pantalla y el informe `INFORME.md` de la IA de desarrollo | Aspecto visual y resultados declarados |

**Escenarios de prueba** (`cargarEscenario`): `inicial`, `captura_multiple`, `coronacion`, `ultima_fila`, `habilidades_disponibles`, `inframundo`, `victoria`, `derrota`, `tablas`. Todos con semilla fija para que el resultado sea repetible.

**Límite de las mediciones:** el navegador sin interfaz dibuja por software, de modo que los FPS absolutos no equivalen a los de un portátil real. Sirven para comparar versiones entre sí y para detectar tareas largas, bloqueos y errores. La cifra de FPS de referencia sigue siendo la medida en el equipo del autor con `?debug=1`.

**Qué debe aportar la IA de desarrollo en cada entrega:** `INFORME.md` con lo que cambió, los FPS medidos en su equipo en tres casos (jugada normal, captura múltiple, turno de la IA) y el resultado de `npm test`.

## 25. Versión Android (APK)

**Decisión:** el juego se distribuye como una **APK instalable que funciona 100 % en Android y sin conexión**. La versión web queda como entorno de pruebas. El peso de los recursos puede mantenerse, pero deben ir empaquetados dentro de la app.

### 25.1 Tecnología y compilación

- **Capacitor** envuelve la web en una app nativa de Android. Las alternativas que cargan la web desde internet (por ejemplo una Trusted Web Activity generada con PWABuilder) no cumplen el requisito de funcionar sin conexión.
- **Google AI Studio no compila APK:** solo genera el proyecto. La compilación se hace en **GitHub Actions** (gratuito), que construye la APK y la deja como archivo descargable, sin instalar Android Studio.
- Entregables de AI Studio: configuración de Capacitor, `.github/workflows/android.yml` y `README_ANDROID.md` (Tarea 8 de `TAREAS.md`).

### 25.2 Requisitos del proyecto

- Rutas relativas (`base: './'`), recursos y tipografías locales, **ninguna llamada de red** y ninguna clave externa.
- Sin dependencias de `ai.studio` ni de Cloud Run.
- Tamaño de la APK: se acepta el peso actual de los recursos.

### 25.3 Requisitos propios de Android

| Aspecto | Requisito |
|---|---|
| Pantalla | Pantalla completa inmersiva; márgenes seguros con `viewport-fit=cover`; vertical y horizontal |
| Botón atrás | En partida abre la pausa; en el menú pide confirmar la salida |
| Audio | Se inicia tras el primer toque y se reanuda al volver a la app |
| Segundo plano | Pausa automática de la partida, la IA y la música |
| Vibración | `@capacitor/haptics` en los eventos de la sección 10, con opción para desactivarla |
| Pantalla encendida | Se mantiene encendida durante la partida |
| Rendimiento | 25 partículas como máximo, `devicePixelRatio` máximo 2 (17.4) y sin tirones perceptibles en un móvil de gama media |
| Icono y pantalla de inicio | Archivos de `android-recursos/` aplicados con `@capacitor/assets` |

### 25.4 Instalación en el móvil

1. En GitHub, abrir la pestaña **Actions**, elegir la última ejecución correcta y descargar el artefacto con la APK.
2. Pasar la APK al móvil (cable, correo o nube) y abrirla.
3. Android pedirá permiso para **instalar aplicaciones de orígenes desconocidos** para el navegador o el gestor de archivos que se use. Activarlo solo para ese caso.

La APK de pruebas queda firmada con una clave de depuración: sirve para uso personal y pruebas, no para publicar.

### 25.5 Publicación en Google Play (más adelante)

Requiere un paquete firmado (AAB), una cuenta de desarrollador de Google Play, una política de privacidad, el icono definitivo y las capturas de tienda, y revisar los términos de uso comercial de las imágenes (validados por el autor). Antes hay que decidir el nombre propio del juego (sección 15).

### 25.6 Criterios de aceptación

- La APK se instala en un móvil Android real.
- Abre y funciona en **modo avión**.
- El botón atrás, la música, la pausa en segundo plano y las pantallas con muesca se comportan como en 25.3.
- Pasa la lista de verificación de la sección 20.

## 26. Revisión del 16/12/2026 (Tareas 1, 2, 3 y 8)

La IA de desarrollo informó que completó las Tareas 1, 2, 3 y 8: tablero compuesto, pantalla de carga con recursos locales, paneles en 9-slice y proyecto Android con Capacitor, iconos, flujo de GitHub Actions, `README_ANDROID.md` e `INFORME.md`. No pudo publicar el código ni compilar la APK desde su entorno (sin credenciales de GitHub ni Java/Android SDK). La publicación y la compilación se hacen fuera: ver 26.3.

### 26.1 Resultado visual

| Elemento | Estado |
|---|---|
| Menú principal (libro, título, dificultad, botones) | Correcto. Los botones del menú ya no se deforman. |
| Fichas, tablero y fondo | Correctos. La carga a trozos desapareció. |
| Cuadrado negro alrededor del tablero | **Fallo del archivo entregado** (fondo opaco fuera del marco). Corregido en `tablero_completo` (Tarea 9, punto 1). |
| Ventana de pausa | Título sobre el borde; botones con ornamentos aplastados y solapados (Tarea 9, punto 2). |
| Panel del jugador | Nombre cortado en «Sombra (IA)», contador «2/6» fuera del panel y nombre pegado al borde (Tarea 9, punto 3). |
| Indicador «N» de Next.js | Aparece porque se muestra una versión de desarrollo (Tarea 9, punto 4). |

### 26.2 Tecnología del proyecto

El proyecto usa Next.js con exportación estática. Capacitor empaqueta la carpeta exportada en la app de Android.

### 26.3 Cómo publicar el código y obtener la APK

1. Descargar el proyecto desde la herramienta que lo genera (ZIP o exportación a GitHub, si existe).
2. Instalar GitHub Desktop, clonar el repositorio, crear la rama `juego`, copiar el proyecto (sin `node_modules`, `.next`, `out` ni `dist`), confirmar los cambios y publicar la rama.
3. En GitHub, pestaña **Actions**: el flujo *Build Android APK* debe ejecutarse al subir la rama `juego` (o lanzarse a mano). Descargar el artefacto `dama-hearthone-debug-apk` e instalar `app-debug.apk`, siguiendo `README_ANDROID.md`.
4. Si el flujo falla, copiar el texto del error de la pestaña Actions para su corrección.

### 26.4 Revisión tras la Tarea 9

| Elemento | Estado |
|---|---|
| Tablero sin cuadrado negro | Correcto |
| Panel del jugador (nombre, fichas, contador «0/6», «Sombra (IA)») | Correcto: todo cabe dentro del panel |
| Botones anchos del menú | Más anchos que el selector de dificultad (≈ 586 px frente a 480 px); igualar el ancho (Tarea 10) |
| Etiquetas de habilidades bloqueadas | Texto oscuro sobre la barra morada: ilegible; usar `#F3E6C4` (Tarea 10) |
| Ventana de pausa tras la corrección | Sin comprobar (falta captura) |
| Código en GitHub y APK | Pendientes: publicar la rama `juego` y compilar la APK (26.3) |
| Tareas 4, 5, 6 y 7 | Sin informar todavía |

## 27. Registro de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 1 | 13/12/2026 | Documento inicial (secciones 1 a 16). |
| 2 | 13/12/2026 | Sacrificio e Invocación confirmados y licencias validadas (15). Hallazgos de las pruebas y requisitos de rendimiento (17). Recursos de la fase 4: avatares, emblemas del ganador, iconos del Inframundo y menú horizontal (18). Procedimiento para integrar recursos nuevos (18.1). Pantallas de la fase 4 (19). Lista de verificación (20). |
| 3 | 13/12/2026 | Audio original incluido: 37 efectos y 3 músicas en bucle (sección 12). Pendiente 15 actualizado. |
| 4 | 14/12/2026 | Paquete optimizado en WebP (21.1). Datos de 9-slice medidos y verificados (21.2). 15 sprites de partículas (21.3). Barra y cinta del Reino separadas. Tablas 3.6, 8.2 y 15 actualizadas. |
| 5 | 14/12/2026 | Menú de la versión publicada documentado (19.7). Propuesta de niveles de dificultad de la IA (19.8). Lista de verificación y pendientes actualizados. |
| 6 | 14/12/2026 | Tablero compuesto y marcos sin línea verde (21.4). Flujo de trabajo con el repositorio y AI Studio (22). Hallazgos de la versión publicada (23). Lista de verificación ampliada (20.7). Nuevo `TAREAS.md` para la IA. |
| 7 | 15/12/2026 | Verificación del juego (24). Nueva Tarea 7 en `TAREAS.md`: hacer el juego verificable (`window.__dama`, escenarios, pruebas, rama `juego`). |
| 8 | 15/12/2026 | Decisión de distribuir el juego como APK de Android (25). Nueva Tarea 8 en `TAREAS.md`. |
| 9 | 15/12/2026 | Estructura final del repositorio: `README.md`, `audio/` y `android-recursos/` (icono y pantalla de inicio). De cada sprite se entrega solo el tamaño mayor. |
| 10 | 16/12/2026 | Revisión de las Tareas 1, 2, 3 y 8 (26). Tableros compuestos corregidos: transparentes fuera del marco. Nueva Tarea 9 con correcciones visuales. |
| 11 | 16/12/2026 | Revisión tras la Tarea 9 (26.4). Nueva Tarea 10 con dos retoques visuales. |
