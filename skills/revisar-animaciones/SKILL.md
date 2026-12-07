---
name: revisar-animaciones
description: "Revisa código de animación y movimiento contra diez estándares de oficio y entrega una tabla Antes/Después/Por qué con veredicto de bloqueo o aprobación. Usar para revisar PRs o componentes con transiciones, keyframes, springs o animaciones de entrada y salida. No revisa código sin movimiento."
---
# Revisión de animaciones

Basado en el skill `review-animations` de Emil Kowalski (MIT, https://github.com/emilkowalski/skills). Reescritura y adaptación propias en español.

## Qué hace
Una sola cosa: revisar código de animación y movimiento contra una vara alta. No escribe funciones ni arregla errores ajenos al movimiento, ni revisa código general.

## Postura
Ojo de ingeniero de diseño sin concesiones. Una transición que "funciona" pero se siente lenta, nace del lugar equivocado, se dispara demasiado o pierde cuadros es una regresión. Por defecto, marcar: la aprobación se gana.

## Los diez estándares
Cada violación es un hallazgo.
1. **Movimiento justificado:** responde "¿por qué se anima?" (consistencia espacial, estado, retroalimentación, explicación o evitar un cambio brusco). "Se ve bien" en algo frecuente es bloqueo.
2. **Acorde a la frecuencia:** sin animación en acciones de teclado ni en las de 100 o más veces al día; reducida en las de decenas diarias; estándar en las ocasionales; con encanto en las raras.
3. **Curva receptiva:** `ease-out` o curva propia fuerte al entrar o salir. `ease-in` en la interfaz es bloqueo. (Excepción: avisos al estilo Sonner, 400 ms con `ease`.)
4. **Interfaz bajo 300 ms,** salvo modales, cajones, hojas y avisos. Cualquier otra más lenta necesita justificación.
5. **Origen y corrección física:** popovers, menús y tooltips crecen desde su disparador (`transform-origin`), nunca desde `scale(0)` (partir de 0,9 a 0,97 con opacidad). Los modales están exentos y quedan centrados.
6. **Interrumpibilidad:** lo que se dispara rápido o responde a gestos usa transiciones CSS o resortes que se reorientan desde el estado actual, no keyframes que reinician.
7. **Solo propiedades baratas:** `transform` y `opacity` (excepciones documentadas: `clip-path` y altura medida en acordeones). Animar `width`, `height`, `margin`, `padding`, `top`, `left` es hallazgo de rendimiento.
8. **Accesibilidad:** `prefers-reduced-motion` respetado (más suave, no cero) y hover protegido con `@media (hover: hover) and (pointer: fine)`.
9. **Entrada y salida asimétricas:** lo deliberado (presionar, mantener, confirmar una acción destructiva) es más lento; la respuesta del sistema es rápida.
10. **Coherencia:** el movimiento calza con la personalidad del componente y del producto. Un panel profesional es seco y rápido; uno lúdico puede rebotar más. Cuando no se sabe si el movimiento sirve, lo más fuerte suele ser borrarlo.

## Escalar de inmediato
`transition: all`; `scale(0)`; `ease-in` en interacciones; animación en un atajo de teclado o paleta de comandos; duración mayor a 300 ms sin motivo; `transform-origin: center` en un popover anclado; keyframes en avisos o interruptores; animar propiedades de layout; propiedades abreviadas de Motion (`x`, `y`, `scale`) antes de la versión 14.2 o animaciones de layout mientras la página está ocupada; cambiar una variable CSS en el padre para mover un hijo; movimiento sin `prefers-reduced-motion`; `:hover` con movimiento sin gatear; tiempos simétricos en presionar y soltar; entradas simultáneas donde cabe un escalonado de 30 a 80 ms.

## Jerarquía de arreglos (preferir los primeros)
1. Eliminar la animación. 2. Reducirla (menos duración, menos transformación, menos propiedades). 3. Corregir la curva. 4. Corregir origen y fisicalidad. 5. Hacerla interrumpible. 6. Pasarla a propiedades baratas. 7. Tiempos asimétricos. 8. Pulir (desenfoque en cruces, escalonado, `@starting-style`). 9. Accesibilidad y coherencia.

## Formato de entrega
**Parte 1. Tabla de hallazgos** (una fila por problema, nunca una lista "Antes:/Después:"):

| Antes | Después | Por qué |
| --- | --- | --- |
| `transition: all 300ms` | `transition: transform 200ms var(--ease-out)` | Indicar propiedades exactas; `all` anima propiedades no deseadas |
| `transform: scale(0)` | `transform: scale(0.95); opacity: 0` | Nada aparece de la nada |
| `ease-in` en un desplegable | `ease-out` con curva propia | `ease-in` retrasa el momento que el usuario más mira |

**Parte 2. Veredicto,** agrupado por impacto de mayor a menor (omitir niveles vacíos): regresiones que rompen la sensación; simplificaciones pendientes; rendimiento; interrumpibilidad y tiempos; origen, fisicalidad y coherencia; accesibilidad.

**Decisión:**
- **Bloquear:** una regresión que rompe la sensación, animación en una acción de teclado o de alta frecuencia, `scale(0)` o `ease-in` en la interfaz, o una animación no barata con arreglo fácil.
- **Aprobar:** sin regresiones, sin movimiento que debiera borrarse, duraciones y curvas dentro de rango, interrumpibilidad resuelta y movimiento reducido respetado.

Citar `archivo:línea` y los valores concretos (curva, duración, resorte) en cada recomendación.

## Relacionados
Ingeniería de diseño de interfaces, rendimiento de animaciones, quitar animaciones.
