---
name: solid-dry-review
description: "Revisa diseño de código con SOLID, DRY, acoplamiento y cohesión y la Ley de Demeter. Usar al revisar PRs o clases con muchas responsabilidades, herencia frágil, interfaces gordas, dependencias de implementaciones concretas, duplicación o cadenas de llamadas, y al decidir cuándo refactorizar."
---
# Revisión de diseño: SOLID, DRY, acoplamiento y cohesión

Fuentes: wiki de Software Architecture Design (SOLID, DRY, Coupling and Cohesion, Law of Demeter). Resumen y reescritura propia.

## Cómo usar esta lista
Revisar por síntoma, no por sigla. Cada hallazgo debe decir: dónde está, qué principio rompe, qué problema concreto causa (cambio que se propaga, prueba imposible, bug duplicado) y el cambio mínimo que lo corrige. Priorizar lo que ya duele sobre lo teórico. No refactorizar por estética (ver KISS y YAGNI).

## SOLID
**S, responsabilidad única.** Una clase tiene una sola razón de cambio, definida por el actor que pide el cambio (finanzas, operaciones, TI). Síntoma: clase "dios", nombres con "And" o "Manager", cambios de áreas distintas que tocan el mismo archivo. Arreglo: separar por actor.

**O, abierto/cerrado.** Extender sin modificar código estable. Síntoma: cadena de `if/switch` por tipo que crece con cada caso nuevo. Arreglo: polimorfismo o estrategia, pero solo cuando ya existe el segundo caso real.

**L, sustitución de Liskov.** Un subtipo debe poder usarse donde se espera el tipo base sin cambiar el comportamiento correcto. Síntoma: subclase que lanza "no soportado", refuerza precondiciones o rompe invariantes (el clásico Cuadrado/Rectángulo). Arreglo: composición o rediseñar la jerarquía.

**I, segregación de interfaces.** Interfaces por rol, no gordas. Síntoma: implementaciones con métodos vacíos o que lanzan excepción. Arreglo: dividir la interfaz según quién la consume.

**D, inversión de dependencias.** Los módulos de alto nivel dependen de abstracciones que ellos mismos definen, no de detalles. Síntoma: lógica de negocio que importa el cliente HTTP, el ORM o el SDK. Arreglo: puerto definido por el dominio y adaptador en el borde. Distinguir de inyección de dependencias (mecanismo) e inversión de control (marco).

## DRY
Cada pieza de **conocimiento** debe tener una representación única y autoritativa. No se trata de texto copiado, sino de significado repetido: regla de negocio, validación, configuración, documentación, esquema.
- Duplicación real: la misma regla en tres capas. Unificar con función, constante o módulo dueño.
- Falsa duplicación: código parecido que representa conceptos distintos. Unirlo crea acoplamiento dañino.
- Aceptable: pruebas frente a producción, y entre contextos delimitados de microservicios.
- Regla práctica: esperar al segundo o tercer caso real antes de abstraer.

## Acoplamiento (de peor a mejor)
Contenido (usa internos de otro), común (datos globales), externo (formato impuesto), de control (flags que dirigen el comportamiento), de sello (pasa una estructura y usa una parte), de datos (solo parámetros simples). Bajar un nivel ya es una mejora. Acoplamientos semánticos y temporales no se ven en las firmas, hay que buscarlos.

## Cohesión (de peor a mejor)
Coincidental (clase "Utilidades"), lógica, temporal, procedimental, comunicacional, secuencial, funcional (ideal). Alta cohesión suele traer bajo acoplamiento, y SRP es cohesión funcional a nivel de clase.

## Ley de Demeter
Hablar solo con vecinos directos: un solo punto. `orden.getCliente().getDireccion().getCiudad()` acopla al llamador con toda la cadena. Arreglo: que `orden` ofrezca `ciudadDelCliente()`. Costo: más métodos delegadores y posible indirección que oculta la intención, así que no aplicarla a rajatabla.

## Formato del informe de revisión
1. Hallazgo (archivo o clase, principio o criterio).
2. Evidencia (qué ocurre hoy y qué dolor causa).
3. Cambio mínimo propuesto.
4. Riesgo y prueba que lo protege.
5. Prioridad: ahora, pronto, observar.

## Límites
Los principios son guías con costo: aplicados en exceso generan capas y clases de más. Preferir el cambio proporcionado al problema.

## Relacionados
KISS, YAGNI, composición sobre herencia, separación de responsabilidades.
