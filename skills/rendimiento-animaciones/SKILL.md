---
name: rendimiento-animaciones
description: "Diagnostica y corrige animaciones web que se traban o pierden cuadros: propiedades de layout frente a transform y opacity, sombras costosas, hilo principal ocupado, abreviaturas de Motion, variables CSS heredadas, desenfoques y arrastres lentos. Usar cuando una animación se ve entrecortada, tiembla o se traba al cargar la página."
---
# Rendimiento de animaciones

Basado en el skill `animation-performance` de Emil Kowalski (MIT, https://github.com/emilkowalski/skills). Reescritura y adaptación propias en español.

## Qué hace
Una sola cosa: lograr que el movimiento llegue en cada cuadro. No elige curvas ni duraciones, no decide si el movimiento debe existir y no cubre los hilos de React Native. La pregunta nunca es "¿se ve bien?", sino "¿cada cuadro termina a tiempo?".

## Postura
El MacBook del desarrollador es el dispositivo menos representativo. La vara es un teléfono de gama media, y en una pantalla de 120 Hz el presupuesto se reduce a la mitad.

Dos modos de fallar, el primero es peor:
1. **"En mi máquina va fluido."** Un equipo rápido oculta casi todos los problemas.
2. **Rociar `will-change` y dar por arreglado.** Es el último paso, no el primero. La mayoría de las trabas vienen de la propiedad equivocada o de un hilo principal ocupado, y `will-change` no corrige ninguna de las dos.

## Reglas duras
1. **`transform` y `opacity` por defecto.** Cualquier otra propiedad necesita una razón. Si una más barata da el mismo resultado visual, usarla.
2. **Nombrar la causa antes de cambiar código.** "Agregué `will-change` y parece más fluido" no es un diagnóstico.
3. **Nunca concluir "está bien" desde una máquina rápida.** Decir qué se verificó leyendo código y qué requiere una grabación en un dispositivo real.
4. **Nunca `transition: all`.** Listar las propiedades exactas.
5. **No cambiar corrección por una optimización de mejor esfuerzo.** La aceleración por hardware es algo que el navegador puede conceder. Qué propiedades se animan es algo que se controla.

## Tabla de síntomas
| Problema | Solución |
| --- | --- |
| La animación se entrecorta | Animar `transform` u `opacity`, no `width`, `height`, `top` ni `margin` |
| La sombra animada se traba | `filter: drop-shadow()` (se compone en Chrome; medir en otros motores) |
| La traba ocurre solo al navegar o cargar | Pasar la animación a CSS o WAAPI para que corra fuera del hilo principal |
| `x` o `y` de Motion pierden cuadros | Subir a `motion` 14.2 o más, o animar la cadena `transform` completa |
| Animación manual en React que pierde cuadros | Escribir en `ref.current.style`, no en el estado |
| El arrastre se pone lento al crecer la lista | Dejar de animar una variable CSS heredada y escribir `transform` directo |
| Transición con desenfoque lenta (sobre todo en Safari) | Mantener `blur()` bajo 20 px |
| Se animan propiedades inesperadas | Reemplazar `transition: all` por propiedades explícitas |
| El elemento se corre 1 px al empezar o terminar | `will-change: transform`, solo cuando se vea el problema |

## Presupuesto de cuadro
60 fps da 16,7 ms por cuadro; a 120 Hz son 8 ms. Diseñar contra el número menor. Un recálculo de layout en una página compleja puede pasar de 100 ms, y eso no es un cuadro perdido sino una docena.

Dos cosas deciden si se cumple el presupuesto: **qué se anima** (cuánto trabajo cuesta cada cuadro) y **dónde corre** (si algo más puede bloquearlo).

## Qué se anima
El navegador ejecuta hasta tres pasos: layout (tamaño y posición de cada elemento), paint (dibujar capas) y composite (poner las capas en pantalla).

| Nivel | Propiedades | Costo |
| --- | --- | --- |
| Solo composición | `transform`, `opacity` | El más barato; el navegador las promueve a su propia capa |
| Pintado y composición | `box-shadow`, `border-radius`, `color` | Sin remedir, pero con redibujo cada cuadro |
| Layout, pintado y composición | `width`, `height`, `padding`, `margin`, `top`, `left`, `border-width` | El más caro; un elemento que crece mueve a todos sus vecinos |

Cambiar de nivel hacia abajo:
- en vez de `width`, `height` o `padding` para crecer o encoger: `scale()`;
- en vez de `top`, `left` o `margin` para mover: `translate()` (los porcentajes son relativos al propio elemento);
- en vez de alternar `display` o `visibility`: `opacity`, y luego `visibility: hidden` al terminar para que no capture clics;
- en vez de `box-shadow`: `filter: drop-shadow(...)`, que Chrome compone; en otros motores puede repintar, así que medir.

Animar el `margin-left` de una barra lateral empuja el contenido cada cuadro. `translateX` no.

## Dónde corre
JavaScript siempre corre en el hilo principal. Una animación impulsada por `requestAnimationFrame` (incluidas las animaciones de layout de Motion) pierde cuadros cuando el navegador está cargando una página o ejecutando scripts. Las animaciones CSS de `transform` y `opacity` corren en el compositor, fuera del hilo principal, y siguen fluidas.
- Animaciones predeterminadas: CSS o la API de animaciones web (`element.animate`).
- Animaciones dinámicas e interrumpibles: JavaScript.
- Con Motion antes de 14.2, usar la cadena `transform` completa para tener aceleración. Siguen en el hilo principal en toda versión: animaciones de layout (`layout`, `layoutId`), `onUpdate`, `transformTemplate`, inercia y valores impulsados cada cuadro por un valor de movimiento (arrastre, `useTransform`).
- En React, un valor que cambia cada cuadro se escribe en `ref.current.style`, no en el estado.
- Una variable CSS cambiada en el padre recalcula el estilo de todos los hijos.

## Procedimiento
1. Identificar el síntoma en la tabla.
2. Listar las propiedades que se animan y clasificarlas por nivel.
3. Ver si corre en el hilo principal y qué más lo ocupa.
4. Nombrar la causa, aplicar el cambio mínimo y volver a medir en un dispositivo real (grabar con el panel Performance).
5. Dejar `will-change` para el final, solo si se observa el corrimiento de 1 px.

## Formato de entrega
Tabla con problema, causa (del catálogo), arreglo con `archivo:línea` y cómo se verificó (código o dispositivo).

## Relacionados
Revisar animaciones, quitar animaciones, sensación nativa en el móvil.
