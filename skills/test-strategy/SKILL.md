---
name: test-strategy
description: "Diseña y revisa estrategias de prueba con pirámide de pruebas, TDD, dobles de prueba (dummy, stub, spy, mock, fake) y pruebas de contrato guiadas por el consumidor. Usar al planificar pruebas de un cambio o sistema, al decidir entre unitarias, de integración y E2E, o al corregir una suite lenta o frágil."
---
# Estrategia de pruebas

Fuentes: wiki de Software Architecture Design (Test Pyramid, TDD, Test Double, Consumer-Driven Contract Testing). Resumen y reescritura propia.

## Pirámide de pruebas
Muchas pruebas unitarias rápidas en la base, menos de integración en el medio y pocas de extremo a extremo (E2E) arriba. Cuanto más arriba, más lentas, más frágiles y más caras de depurar, pero cubren más sistema real.
- Regla: probar cada riesgo en el nivel más bajo que lo detecte.
- Antipatrón del cono de helado: pocas unitarias y muchas pruebas manuales o E2E. Produce suites lentas y poco confiables.
- Pruebas de integración acotadas (una costura a la vez) mejor que amplias. Contenedores de prueba (Testcontainers) para bases de datos y colas reales.

## Qué va en cada nivel
| Nivel | Prueba | Velocidad | Ejemplo |
| --- | --- | --- | --- |
| Unitaria | Lógica de negocio aislada | ms | Cálculo de copago, reglas de validación |
| Integración acotada | Una costura con su dependencia real | segundos | Repositorio contra una base de datos real en contenedor |
| Contrato | Acuerdo entre consumidor y proveedor | segundos | API de la aseguradora, mensajes entre servicios |
| E2E | Flujo crítico completo | minutos | Solicitar, calcular y confirmar un copago |

Reservar E2E para pocos recorridos críticos.

## TDD
Ciclo rojo, verde, refactor (Kent Beck): escribir una prueba que falla, hacer lo mínimo para pasarla, refactorizar con la red de seguridad. Beneficios: diseño guiado por el uso, cobertura natural y cambios con confianza. Hay estilo "sociable" (con colaboradores reales) y "solitario" (con dobles). Preferir sociable cuando el costo sea bajo, porque acopla menos a la implementación.

## Dobles de prueba (taxonomía de Meszaros)
| Doble | Para qué |
| --- | --- |
| Dummy | Rellena un parámetro que no se usa. |
| Stub | Devuelve respuestas fijas para controlar la entrada. |
| Spy | Stub que además registra cómo se lo llamó. |
| Mock | Tiene expectativas programadas y falla si no se cumplen. |
| Fake | Implementación funcional simplificada (base en memoria). |

Verificar estado (resultado) es menos frágil que verificar comportamiento (qué métodos se llamaron). Abusar de los mocks acopla la prueba a la implementación y rompe al refactorizar. No simular lo que no controlas: envolver la dependencia externa y probar el envoltorio contra la real.

## Pruebas de contrato guiadas por el consumidor
En sistemas con varios servicios, las E2E son lentas y frágiles. Alternativa: cada consumidor publica un contrato con lo que espera del proveedor (herramienta habitual: Pact y su broker). El proveedor verifica en su CI que cumple todos los contratos de sus consumidores. Así se detecta un cambio incompatible antes de desplegar, sin ambiente integrado. Útil también para probar contra una API externa sin depender de su disponibilidad.

## Procedimiento
1. Listar los riesgos del cambio (regla de negocio, integración, datos, seguridad, rendimiento).
2. Asignar a cada riesgo el nivel más bajo que lo detecte.
3. Definir los dobles de prueba y qué se verifica (estado o comportamiento).
4. Para integraciones con otros servicios, decidir entre contrato y E2E acotada.
5. Escribir primero la prueba cuando el comportamiento esté claro (TDD).
6. Medir: tiempo de la suite, pruebas inestables, defectos que se escapan, y ajustar la proporción.

## Revisión de una suite
- ¿Hay más pruebas lentas que rápidas?
- ¿Fallan por razones ajenas al código (datos, horarios, ambiente compartido)?
- ¿Se rompen al refactorizar sin cambiar el comportamiento? Señal de exceso de mocks.
- ¿Cada requisito crítico tiene una prueba que fallaría si se rompe?

## Límites
La pirámide es una heurística, no una cuota. Si el riesgo principal está en la integración (por ejemplo un sistema de integración con poca lógica), el peso puede invertirse hacia pruebas de integración y contrato. La cobertura de líneas no mide la calidad de las pruebas.

## Relacionados
Patrones de resiliencia (probar el fallo), diseño de APIs, KISS.
