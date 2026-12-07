---
name: web-sensacion-nativa
description: "Hace que una app web se sienta nativa en el celular: hover pegado tras un toque, destello gris al tocar, altura 100vh incorrecta, zoom al enfocar inputs, retraso al tocar, pull-to-refresh que secuestra el scroll, notch y zonas seguras, selección al mantener presionado, carruseles y color de barra de estado. Usar al construir o revisar una web para móvil o una PWA, o cuando algo funciona en Chrome pero se siente mal en el teléfono."
---
# Sensación nativa en el móvil

Basado en el skill `mobile-native` de Emil Kowalski (MIT, https://github.com/emilkowalski/skills). Reescritura y adaptación propias en español.

## Qué hace
Una sola cosa: tomar una aplicación web que se siente como un sitio en un teléfono y quitar, una por una, las señales que la delatan. Las reglas son de la capa de plataforma (viewport, toque, scroll, zonas seguras, barra del navegador), donde unas pocas líneas deciden si la app parece instalada o incrustada. No diseña ni revisa movimiento ni cubre React Native.

## Postura
La mayoría de los reportes de "se siente trabada en el móvil" no son problemas de animación: son un retraso al tocar, un destello gris o un hover que no se suelta. El modo responsive del navegador de escritorio no es un teléfono. La fuente de verdad es el teléfono del usuario. Si no se puede probar en hardware, decir qué arreglos se verifican desde el código y cuáles necesitan un dispositivo.

Dos modos de fallar, el primero es peor:
1. **Arreglar lo que muestra el escritorio.** Los errores de este skill no se reproducen en la emulación de Chrome.
2. **Recurrir a JavaScript cuando lo resuelve CSS o una etiqueta meta.** Casi todo aquí es una declaración. Un hook `useIsTouchDevice()` para esconder el hover es la herramienta equivocada; la media query es la correcta.

## Reglas duras
1. **Cada arreglo va con su razón.** Aplicarlo donde la razón aplica, no por costumbre: `user-select: none` en un texto de cuerpo es un defecto, en un botón es correcto.
2. **Media queries en vez de detectar el dispositivo.** `(hover: hover)`, `(pointer: fine)`, `env()`, `dvh`: la plataforma dice qué puede hacer. Nunca ramificar por user agent ni por ancho de pantalla para adivinar el toque.
3. **Toque y mouse no son excluyentes.** iPad con trackpad, laptops táctiles, teléfonos con mouse. Gatear por capacidad, no por dispositivo.
4. **Nunca deshabilitar el zoom.** `user-scalable=no` y `maximum-scale=1` son fallas de accesibilidad. Corregir el tamaño de fuente del input, que es lo que causaba el zoom.
5. **Probar en hardware antes de dar por terminado.** Conectar el teléfono, abrir el servidor de desarrollo por IP y usar el inspector web de Safari o la depuración remota de Chrome. La emulación no reproduce hover pegado, retraso al tocar, rebote del scroll, zonas seguras ni teclado.

## Tabla de síntomas
| Problema | Solución |
| --- | --- |
| Hover pegado tras un toque | Envolver en `@media (hover: hover) and (pointer: fine)` |
| Destello gris o azul al tocar | `-webkit-tap-highlight-color: transparent` |
| Altura del layout incorrecta | `100dvh` (app) o `100svh` (hero) |
| La página hace zoom al enfocar un input | Tamaño de fuente del input de 16 px como mínimo |
| El toque se siente lento | Retroalimentación al presionar y `touch-action: manipulation` |
| El pull-to-refresh secuestra el scroll | `overscroll-behavior: none` en `html, body` |
| El contenido queda bajo el notch | `viewport-fit=cover` y `env(safe-area-inset-*)` |
| Mantener presionado selecciona el texto del botón | `user-select: none` |
| El carrusel desplaza la página en vertical | `touch-action: pan-y` en la superficie del gesto |
| El color de la barra de estado no calza | `theme-color` por esquema de color |
| Bien en Chrome, mal en el teléfono | Probar en hardware real |

## Los arreglos
1. **Hover pegado.** El toque no tiene hover, así que el navegador lo simula: el primer toque aplica `:hover` y lo deja hasta que se toca otra cosa. Un botón que crece al hover queda crecido. Gatear todo estilo hover con `(hover: hover) and (pointer: fine)`; ambas condiciones importan, porque algunos Android táctiles declaran hover con puntero grueso. En Tailwind v4 el variante `hover:` ya compila a `@media (hover: hover)`. Los usuarios táctiles reciben su retroalimentación por `:active`.
2. **Destello al tocar.** iOS Safari y Chrome en Android pintan un resalte translúcido sobre cualquier elemento con manejador de clic. Es la señal más fuerte de "esto es un sitio web". Ponerlo transparente una vez, globalmente, y asegurar que todo elemento tocable tenga su propio estado `:active`, porque se quitó la única retroalimentación que daba el navegador.
3. **Altura incorrecta.** `100vh` en móvil es el viewport más grande, con la barra del navegador contraída. Al cargar, la barra está visible y un elemento de `100vh` se desborda por su altura. Usar `100dvh` para el armazón de la app, cajones y lo que deba seguir el área visible; `100svh` (mínimo estable) para héroes y primeras pantallas, que nunca se cortan. `dvh` cambia durante el scroll y puede causar saltos en contenido de marketing. `lvh` es el viejo `vh` y casi nunca se quiere.
4. **Zoom al enfocar un input.** iOS Safari hace zoom cuando el input enfocado tiene una fuente menor de 16 px, y no vuelve a alejar al salir. Fijar 16 px como mínimo en vez de desactivar el zoom.
5. **Toque lento.** Dar retroalimentación al presionar (en `pointerdown` o `:active`) y `touch-action: manipulation` para evitar esperas de doble toque.
6. **Pull-to-refresh y rebote.** `overscroll-behavior: none` en `html, body` cuando la app maneja su propio scroll.
7. **Notch y zonas seguras.** `viewport-fit=cover` en la etiqueta meta del viewport y relleno con `env(safe-area-inset-top|right|bottom|left)` en barras fijas.
8. **Selección al mantener presionado.** `user-select: none` en botones y controles, no en texto de lectura.
9. **Carruseles.** `touch-action: pan-y` (o `pan-x` según el eje) en la superficie del gesto para no pelear con el scroll de la página.
10. **Barra de estado.** `theme-color` con variantes por `prefers-color-scheme` para que calce con la interfaz.

## Procedimiento
1. Identificar los síntomas con la tabla.
2. Aplicar cada arreglo donde corresponda, con su razón.
3. Marcar qué se verificó desde el código y qué necesita un teléfono.
4. Probar en hardware, con el servidor por IP y el inspector remoto.

## Formato de entrega
Tabla con síntoma, causa, arreglo (`archivo:línea`) y verificación (código o dispositivo).

## Relacionados
Corregir layout shift, rendimiento de animaciones, ingeniería de diseño de interfaces.
