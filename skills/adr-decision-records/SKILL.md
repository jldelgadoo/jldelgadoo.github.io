---
name: adr-decision-records
description: "Redacta y revisa registros de decisiones de arquitectura (ADR) con plantillas Nygard, Y-statement, MADR o RFC. Usar cuando se tome una decisión de arquitectura significativa, se elija entre alternativas técnicas, se reemplace una decisión previa o se quiera dejar trazabilidad del porqué."
---
# ADR: registrar decisiones de arquitectura

Fuente: wiki de Software Architecture Design (Architectural Decision Records, Technical Debt). Resumen y reescritura propia.

## Qué es
Un documento corto que captura una decisión arquitectónicamente significativa: el contexto, las opciones consideradas, la elección y su razón. Evita que el porqué se evapore cuando cambia el equipo y que se reabran discusiones ya resueltas. El correo es mal medio: no se busca, no llega a todos y no dura.

## Cuándo escribir uno
Escribir un ADR cuando la decisión:
- cuesta mucho revertirse (base de datos, estilo de integración, proveedor, contrato público);
- afecta atributos de calidad (seguridad, disponibilidad, costo, rendimiento);
- tiene alternativas razonables que alguien preguntará después;
- acepta deuda técnica a propósito (registrarla la hace visible y con plazo).

No escribir uno para decisiones locales, reversibles y baratas.

## Plantillas
| Formato | Estructura | Úsalo cuando |
| --- | --- | --- |
| Nygard | Título, Estado, Contexto, Decisión, Consecuencias | Quieres lo mínimo y claro (valor por defecto). |
| Y-statement | "En el contexto de X, ante Y, decidimos Z, para lograr Q, aceptando R" | Necesitas captura rápida o un comentario de PR. |
| MADR | Título, Estado, Contexto, Opciones, Resultado, pros y contras por opción | Hay que comparar opciones de forma sistemática. |
| RFC | Motivación, Diseño detallado, Desventajas, Alternativas, Preguntas abiertas | Propuesta grande entre equipos. |

Los formatos empresariales añaden opciones disponibles, atributos de calidad atendidos y justificación de diseño.

## Plantilla por defecto (Nygard, en español)
```markdown
# ADR-NNN: <frase nominal corta>

- Estado: Propuesto | Aceptado | Obsoleto | Reemplazado por ADR-MMM
- Fecha: AAAA-MM-DD
- Decisores: <nombres o roles>

## Contexto
Fuerzas en juego, problema y restricciones. Hechos, no opiniones.

## Alternativas consideradas
1. <opción A>: ventajas, desventajas
2. <opción B>: ventajas, desventajas

## Decisión
Qué se elige y por qué, en voz activa ("Usaremos...").

## Consecuencias
Qué se vuelve más fácil, qué más difícil, qué riesgos y deuda se aceptan, y qué señal obligaría a revisar esta decisión.
```

## Ciclo de vida
Propuesto, Aceptado, Obsoleto, Reemplazado. Un ADR nuevo reemplaza al anterior y lo enlaza; no se sobrescribe, para conservar la historia del razonamiento.

## Dónde guardarlos
En el repositorio junto al código (`docs/decisions/` o `doc/adr/`), numerados y en Markdown, o en un wiki del equipo. Herramientas útiles: adr-tools (CLI) y Log4brains (sitio navegable).

## Al redactar o revisar, comprobar
1. El contexto describe el problema, no la solución.
2. Hay al menos dos alternativas reales, con razón de descarte.
3. La decisión es una frase afirmativa y sin ambigüedad.
4. Las consecuencias incluyen lo negativo y lo que se acepta.
5. Aparecen la justificación técnica y la de negocio.
6. Tiene estado, fecha, dueño y enlace a ADR relacionados.
7. Se comunicó a los interesados con un enlace al registro central.

## Límites
Un ADR no sustituye a la documentación de diseño ni al código. Mantenerlo breve (una página). Si el contexto aún es incierto, registrar la decisión como Propuesta en lugar de forzar un Aceptado.

## Relacionados
Deuda técnica, atributos de calidad, KISS y YAGNI (para justificar la opción más simple).
