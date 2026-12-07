---
name: yagni-principle
description: "Aplica el principio YAGNI (no lo vas a necesitar) al planificar, diseñar o revisar. Usar cuando se proponga una función, abstracción, punto de extensión u opción de configuración para un uso futuro hipotético, al revisar specs o PRs con generalidad especulativa, o al decidir qué postergar."
---
# YAGNI: no lo vas a necesitar

Fuentes: wiki de Software Architecture Design (YAGNI, DRY, Open-Closed). Resumen y reescritura propia.

## Idea central
Implementa algo cuando lo necesites de verdad, no cuando prevés que quizá lo necesites. El origen está en Extreme Programming (Ron Jeffries) y Martin Fowler lo difundió. YAGNI es el corolario de alcance de KISS.

YAGNI difiere la implementación. No pide descuidar el diseño: pensar en límites e interfaces es distinto de construir funciones especulativas. Tampoco manda quitar abstracciones que sirven a requisitos actuales, solo las que sirven a hipotéticos.

## Los cuatro costos de adelantarse
1. Construir: tiempo y esfuerzo en algo que nadie pidió, con su planificación, código y pruebas.
2. Demora: lo que sí se necesitaba llega más tarde porque la capacidad se gastó en lo especulativo.
3. Mantener: cada abstracción o parámetro sin uso encarece el trabajo de todos los que tocan el código.
4. Reparar: si la predicción falló, se paga dos veces, al construir y al reescribir o borrar.

La generalidad especulativa es un code smell que Fowler describe, y es común justamente porque parece prudente.

## Pregunta clave
"¿Un requisito real y actual necesita esto ahora?" Si no, se pospone.

## Cómo decidir
1. Listar lo que pide el requisito vigente, con evidencia (usuario, ticket, métrica).
2. Marcar cada elemento del diseño como: necesario hoy, hipotético o preparación barata.
3. Postergar lo hipotético. Dejar anotada la señal que lo activaría (por ejemplo, "cuando haya un segundo formato de exportación").
4. Generalizar al ver el segundo o tercer caso concreto, no antes del primero.
5. Verificar que lo postergado sea barato de agregar después: buena cobertura de pruebas y refactorización continua. Sin ellas, diferir acumula deuda técnica.

## Tensión con DRY y OCP
- DRY: no dupliques conocimiento existente. YAGNI: no abstraigas conocimiento futuro hipotético.
- OCP: diseña para extender sin modificar. YAGNI: no crees puntos de extensión hasta que exista la segunda extensión.
- Regla práctica: abstraer cuando hay dos o más usos reales, no por un uso anticipado.

## Señales de violación
- Parámetros de configuración que nadie cambia.
- Interfaces o fábricas con una sola implementación.
- Campos, tablas o endpoints "por si acaso".
- Soporte multi-idioma, multi-tenant o multi-formato sin un solo requisito que lo pida.
- Frases como "más adelante lo vamos a necesitar" sin fecha ni dueño.

## Al revisar
Para cada hallazgo, indicar: qué se construye, qué requisito real lo respalda (o que no hay), costo estimado y qué señal justificaría añadirlo. Proponer la versión mínima.

## Límites
- No aplicar YAGNI a la seguridad, el cumplimiento normativo ni la integridad de datos que ya son requisito.
- Un cambio difícil de revertir después (por ejemplo un contrato público de API o un esquema de datos ya publicado) merece más previsión que uno barato.
- Sin pruebas ni refactorización, diferir no es seguro.

## Relacionados
KISS, DRY, Open-Closed, deuda técnica.
