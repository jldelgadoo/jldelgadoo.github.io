---
name: ingenieria-diseno-ui
description: "Criterio de ingeniería de diseño para pulir interfaces: decidir si animar, curvas y duraciones, estados de botones, origen de popovers, tooltips, transiciones frente a keyframes, clip-path, gestos y accesibilidad de movimiento. Usar al construir o revisar las interacciones de un componente cuando no haya un skill más específico."
---
# Ingeniería de diseño de interfaces

Basado en el skill `emil-design-eng` de Emil Kowalski (MIT, https://github.com/emilkowalski/skills). Reescritura y adaptación propias en español.

## Idea central
En un mundo donde casi todo el software es "suficientemente bueno", el criterio es lo que diferencia. Ese criterio se entrena: estudiar por qué las mejores interfaces se sienten bien, inspeccionar sus interacciones y practicar. Los detalles que nadie nota se suman: cuando algo funciona como el usuario supone, sigue adelante sin pensarlo, y ese es el objetivo.

## Formato de revisión (obligatorio)
Al revisar código de interfaz, entregar una sola tabla Markdown con columnas **Antes | Después | Por qué**, una fila por problema. No usar listas "Antes:/Después:".

| Antes | Después | Por qué |
| --- | --- | --- |
| `transition: all 300ms` | `transition: transform 200ms var(--ease-out)` | Indicar propiedades exactas; `all` anima lo que no debe |
| `transform: scale(0)` | `transform: scale(0.95); opacity: 0` | Nada aparece de la nada |
| `ease-in` en un desplegable | `ease-out` con curva propia | `ease-in` arranca lento y se siente pesado |
| Botón sin `:active` | `transform: scale(0.97)` en `:active` | El botón debe sentir que escucha |
| `transform-origin: center` en un popover | `transform-origin` en el disparador | Los popovers crecen desde su origen (los modales siguen centrados) |

## Marco de decisión para animar
1. **¿Debe animarse?** Según frecuencia:
   - 100 o más veces al día (atajos de teclado, paleta de comandos): nunca.
   - Decenas al día (hover, navegar listas): quitar o reducir mucho.
   - Ocasional (modales, cajones, avisos): animación estándar.
   - Rara o primera vez (onboarding, celebraciones): puede tener encanto.
   Nunca animar acciones iniciadas por teclado.
2. **¿Para qué?** Propósitos válidos: consistencia espacial, indicar un cambio de estado, explicar, dar retroalimentación, evitar un cambio brusco. "Se ve bien" en algo que se ve seguido no alcanza.
3. **¿Qué curva?** Entra o sale: `ease-out`. Se mueve en pantalla: `ease-in-out`. Hover o color: `ease`. Movimiento constante (barra de progreso): `linear`. Por defecto: `ease-out`. Usar curvas propias, porque las del navegador son débiles:
   ```css
   --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
   --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
   --ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);
   ```
   Nunca `ease-in` en interfaz.
4. **¿Cuánto dura?** Botón 100-160 ms; tooltips 125-200 ms; desplegables 150-250 ms; modales y cajones 200-500 ms. La interfaz se queda bajo 300 ms (excepto modales, cajones, hojas y avisos). Más rápido se percibe como más veloz, incluso con la misma carga real.

## Resortes (springs)
Se sienten más naturales que las duraciones fijas y conservan la velocidad al interrumpirse (las animaciones CSS reinician desde cero). Úsalos en arrastres con inercia, elementos "vivos" y gestos interrumpibles. Configuración recomendada: `{ type: "spring", duration: 0.5, bounce: 0.2 }`. Rebote sutil, entre 0,1 y 0,3. Vincular un valor decorativo a la posición del mouse con un resorte da inercia; no hacerlo en datos funcionales.

## Principios de componentes
- **Botones receptivos:** `scale(0.97)` en `:active` (entre 0,95 y 0,98), con transición de 160 ms.
- **Nunca desde `scale(0)`:** partir de 0,9 o más con opacidad.
- **Popovers con origen:** crecen desde su disparador. Modales, centrados.
- **Tooltips:** con retraso inicial, pero una vez abierto uno, los vecinos abren al instante y sin animación.
- **Transiciones sobre keyframes** para lo que se dispara rápido (avisos, interruptores): se retargetean en vez de reiniciar.
- **Desenfoque para disimular cruces:** si un cruce de estados se ve como dos objetos superpuestos, agregar `filter: blur(2px)` durante la transición. Menos de 20 px.
- **`@starting-style`** para animar la entrada sin JavaScript, con respaldo `data-mounted` si el navegador no lo soporta.
- **Entradas escalonadas:** 30-80 ms entre elementos, nunca bloquear la interacción mientras ocurren.
- **Tiempos asimétricos:** lento donde el usuario decide (mantener para borrar, 2 s lineal), rápido donde el sistema responde (200 ms al soltar).

## Transformaciones y recortes
- `translateY(100%)` mueve un elemento por su propia altura, sin importar su tamaño real. Preferir porcentajes a píxeles fijos.
- `scale()` escala también a los hijos.
- `clip-path: inset(...)` sirve para revelar contenido, pestañas con transición de color perfecta (duplicar la lista y recortar), comparadores de imágenes y botones de mantener para borrar.

## Gestos
- Descartar por velocidad, no solo por distancia (umbral cercano a 0,11 px/ms).
- Amortiguar en los bordes en vez de un tope duro.
- Capturar el puntero durante el arrastre y ignorar toques adicionales.

## Rendimiento
- Animar solo `transform` y `opacity`.
- Una variable CSS cambiada en el padre recalcula el estilo de todos los hijos: escribir `transform` directo en el elemento.
- Las animaciones CSS de `transform` y `opacity` corren fuera del hilo principal y siguen fluidas mientras la página carga. Las de JavaScript pueden perder cuadros.
- La API de animaciones web (`element.animate`) da control por JavaScript con rendimiento CSS.

## Accesibilidad
- `prefers-reduced-motion`: menos movimiento, no cero. Conservar opacidad y color, quitar desplazamientos.
- Gatear los hover con `@media (hover: hover) and (pointer: fine)`.

## Depuración
Reproducir en cámara lenta (2 a 5 veces), revisar cuadro a cuadro en las herramientas del navegador, probar gestos en dispositivos reales y volver a mirar al día siguiente. Cuando no se sabe si una animación sirve, borrarla suele ser la mejor jugada.

## Lista de revisión
`transition: all`, `scale(0)`, `ease-in`, origen incorrecto, animación en acciones de teclado, duración mayor a 300 ms, hover sin media query, keyframes en elementos de disparo rápido, entrada y salida con la misma velocidad, entradas simultáneas sin escalonar.

## Relacionados
Revisar animaciones, rendimiento de animaciones, quitar animaciones, romper la UI.
