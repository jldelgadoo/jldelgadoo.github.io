---
name: aprender-criterio-diseno
description: "Convierte las correcciones de diseño de una sesión en reglas con su razón, escritas en DESIGN.md, en un skill del proyecto o como chequeo de lint o prueba. Usar cuando el usuario haya corregido varias veces el diseño del agente y quiera que no se repita, o al terminar una sesión de pulido visual."
---
# Aprender el criterio de diseño

Basado en el skill `learn-taste` de Emil Kowalski (MIT, https://github.com/emilkowalski/skills). Reescritura y adaptación propias en español.

## Qué hace
Cada corrección del usuario es criterio que el agente no tenía. Si no se escribe, la próxima sesión repite el error y hay que corregirlo otra vez. Este skill encuentra esas correcciones, convierte cada una en una regla con su razón y la escribe donde el próximo agente la lea. Hace una sola cosa: escribir reglas. Nunca cambia el código de los componentes y nunca agrega una regla que el usuario no expresó.

## Reglas duras
1. **Solo el criterio del usuario.** Cada regla se rastrea hasta algo que el usuario dijo, editó o confirmó. Nunca agregar una regla porque parezca buena práctica: ese es el criterio del agente, justo lo que el usuario corregía.
2. **Nunca inventar el porqué.** Si el usuario no dio razón, proponer una marcada como *inferida* y pedir confirmación antes de escribir. Un porqué equivocado es peor que ninguno, porque el próximo agente lo extiende a casos que no corresponden.
3. **Proponer y detenerse.** Presentar todos los candidatos y escribir solo lo aprobado. Una regla equivocada se repite en cada sesión futura, igual que el error.
4. **Un chequeo vale más que una frase.** Si una violación se puede encontrar buscando patrones en el código (un valor prohibido, un hex en bruto en vez de un token, una propiedad vedada), proponer una regla de lint, una restricción de tokens o una prueba. Un chequeo corre siempre; una frase en un archivo largo se salta cuando el contexto se llena.
5. **Escribir para un agente que no estuvo ahí.** Sin "como hablamos" ni "la tarjeta de antes". Nombrar la clase de componente, el valor, el token y el archivo.

## Flujo
### Fase 1. Reunir las correcciones
Leer la conversación desde el primer turno (y las sesiones anteriores que el usuario nombre, si hay transcripciones legibles). Las correcciones explícitas son la minoría. Buscar cinco señales:

| Señal | Ejemplo | Qué indica |
| --- | --- | --- |
| Corrección explícita | "No, sombra semitransparente, no borde" | La regla, a menudo con su razón |
| Edición silenciosa | El usuario cambió `duration: 400` a `200` en un archivo | Tu valor por defecto estaba mal y el suyo es la regla |
| Empujón repetido | "Más chico." → "Todavía muy grande." → "Ok" | El valor por defecto estaba desviado. Registrar dónde terminó, no los pasos |
| Reversión o rechazo | "Deshaz eso", elegir la variante B sobre la A | Qué no hacer. La razón suele faltar |
| Decisión no obvia confirmada | "Sí, deja el ícono fuera del botón" | Algo que un agente nuevo podría no repetir. Registrarla solo si lo haría distinto |

De cada una guardar las palabras exactas del usuario (o el diff), qué se había hecho, qué quería y la razón si la dio. Omitir lo que no es criterio: errores funcionales, contenido propio de una pantalla ("el titular debe decir Precios") y correcciones sobre cómo se entendió la tarea.

### Fase 2. Filtrar
Para cada corrección: ¿un agente nuevo que construya otro componente en este repo cometería el mismo error?
- No (caso único: el color de esta campaña): omitir.
- Sí, y ya hay una regla (revisar DESIGN.md, CLAUDE.md o AGENTS.md, skills del proyecto):
  - dice lo mismo: la regla falló, reescribirla más estricta (con un número, un token o "nunca") en vez de duplicarla;
  - se contradice: conflicto, mostrar ambas y que el usuario elija.
- Sí, y no hay regla: ¿se puede detectar con una búsqueda en el código? Candidato a chequeo, y dejar igual una regla de una línea para guardar el porqué. ¿El usuario dijo que aplica a todo, no solo aquí? Preguntar dónde viven sus reglas globales; si no, es de proyecto.

### Fase 3. Generalizar y encontrar el porqué
Elegir el nivel más estrecho que habría evitado el error en el próximo componente distinto:

| Nivel | Ejemplo | Veredicto |
| --- | --- | --- |
| Instancia | "La tarjeta de precios lleva sombra, no borde" | Muy estrecho: solo protege esa tarjeta |
| Clase | "Las superficies elevadas (tarjetas, popovers, menús) se separan del fondo con `shadow-raised`, nunca con borde sólido" | Escribir esta |
| Universal | "Nunca usar bordes" | Muy amplio: rompe inputs, divisores y tablas |

Si la misma corrección apareció en dos o más componentes distintos, es evidencia del nivel de clase. Escribir la regla estricta, con valores y nombres de tokens del código, "siempre" o "nunca", sin "preferir" ni "intentar" (salvo que el usuario lo planteara como preferencia).

Después el porqué: con las palabras del usuario si lo dio; si no, un candidato marcado *inferido* que va a las preguntas.

**Autoprueba antes de proponer:** leer solo la regla y su porqué y pensar en la tarea original. ¿Un agente que no sabe nada más produciría lo que el usuario quería? Si aún podría producir lo equivocado, la regla es vaga: agregar el valor, el token o la excepción.

### Fase 4. Decidir dónde va
- ¿Es candidato a chequeo? Regla de lint, restricción de tokens o prueba, más una regla de una línea en DESIGN.md.
- Si no: si la sección de DESIGN.md para ese aspecto supera unas 40 líneas y solo aplica a algunas tareas (las reglas de movimiento no importan al construir un formulario de ajustes), mover la sección a un skill del proyecto y dejar un puntero de una línea.
- Por defecto: DESIGN.md en la raíz, bajo la sección que corresponda: Superficies, Color, Tipografía, Espaciado y layout, Movimiento, Interacción, Textos. Crear el archivo o la sección si faltan.

Asegurar que se lea: si CLAUDE.md o AGENTS.md no apuntan a DESIGN.md, proponer agregar la línea "Antes de construir o cambiar la interfaz, lee DESIGN.md".

Formato de una entrada:
```md
## Superficies
- **Las superficies elevadas (tarjetas, popovers, menús) usan `shadow-raised`, nunca borde sólido.**
  Por qué: un borde sólido hace que la superficie se vea plana y pesada; una sombra semitransparente la separa del fondo y se adapta a ambos temas.
  <!-- 2026-11-12: "no, sombra semitransparente, no borde" -->
```
El comentario guarda la fecha y las palabras del usuario, para que ante un conflicto se vea cuál regla es más nueva.

### Fase 5. Informar y detenerse
Presentar el informe y parar.

### Fase 6. Escribir con aprobación
Escribir solo lo aprobado y mostrar el diff de DESIGN.md (y de cualquier skill o configuración). Para un chequeo, implementarlo y correrlo sobre el código: si marca código existente, informar la cantidad y preguntar si se deja como advertencia o se corrigen las violaciones. Nunca corregirlas sin preguntar, porque eso cambia código de componentes.

## Formato del informe
- **Reglas a agregar:** tabla con #, "Dijiste", regla, porqué y dónde.
- **Necesito tu respuesta:** cada porqué inferido, cada nivel de generalización ambiguo y cada duda entre global o de proyecto, una línea con tu recomendación.
- **Conflictos:** la regla existente, la nueva corrección y cuál conservarías.
- **Conviértelo en chequeo:** cada candidato con su implementación exacta y lo que marcaría hoy.
- **Omitidas:** una línea por corrección omitida y por qué, para que el usuario pueda revertirlo.

Cerrar con: "Di `escribir todo` o `escribir 1, 3`, y responde las preguntas". Si la sesión no tuvo correcciones de criterio, decirlo en una línea: es un buen resultado.

## Variantes
`/aprender-criterio` (sesión actual, se detiene en el informe); con sesiones nombradas (lee también esas transcripciones); `escribir todo` o `escribir 1, 3` (escribe lo aprobado); `podar` (propone fusionar duplicados, corregir contradicciones y endurecer reglas vagas, también con propuesta y detención).

## Relacionados
Ingeniería de diseño de interfaces, revisar animaciones.
