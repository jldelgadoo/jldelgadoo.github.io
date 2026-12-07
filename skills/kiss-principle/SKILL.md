---
name: kiss-principle
description: Aplica el principio KISS (Keep It Simple) al diseñar, escribir o revisar código y arquitectura. Usar cuando se vaya a añadir una abstracción, patrón de diseño, framework, capa, microservicio o parámetro de configuración, cuando una solución parezca más compleja que el problema, o al revisar código en busca de sobreingeniería.
---
# KISS: mantenerlo simple

Fuente: https://aleburrascano.github.io/software-architecture-design/wiki/concepts/KISS-Principle (resumen y reescritura propia, no copia).

## Idea central
Resolver el problema real con la solución más simple que funcione. La simplicidad es una meta de diseño, y la complejidad innecesaria (accidental) se evita. KISS no pide menos caracteres ni menos diseño. Tampoco elimina la complejidad esencial, la que viene del dominio (Brooks).

"Simple" significa no entrelazado, con bajo acoplamiento y un solo propósito (Hickey). No es lo mismo que "fácil" o familiar.

## Antes de añadir algo, preguntar
1. ¿Qué problema concreto resuelve, hoy y con un requisito real?
2. ¿Existe una versión más simple que lo resuelva? Orden de preferencia: función simple, clase, módulo, framework. Archivo de configuración antes que sistema de plugins.
3. ¿Hay al menos dos implementaciones reales que justifiquen la abstracción?
4. ¿Alguien entiende esto en 30 segundos?
5. ¿Qué se rompe si no lo agrego?

Si no hay respuesta concreta a 1 y 5, no se agrega.

## Violaciones frecuentes
- Abstracción prematura: interfaz, fábrica o clase base con una sola implementación.
- Gold-plating: opciones y funciones que nadie pidió.
- Jerarquías de herencia profundas donde bastaría composición o una función.
- Framework para algo que la biblioteca estándar resuelve en pocas líneas.
- Patrones de diseño (Observer, Decorator, Chain of Responsibility) sin las fuerzas que los justifican.
- Microservicios o capas de más; un monolito modular suele bastar.
- Exceso de parámetros configurables que nadie cambiará.
- Código "ingenioso" ilegible en lugar de código claro.

## Ejemplos
Sobreingeniería:
```python
class EmailValidatorFactory:
    @staticmethod
    def create(strategy="default"):
        if strategy == "default":
            return DefaultEmailValidator()
        if strategy == "strict":
            return StrictEmailValidator()
        raise ValueError(strategy)
```
KISS:
```python
def is_valid_email(email: str) -> bool:
    return "@" in email and "." in email.split("@")[-1]
```
Si las reglas se vuelven complejas o intercambiables, se introduce la abstracción entonces, no antes.

Ingenioso y opaco frente a claro:
```python
result = (lambda f: f(f))(lambda f: lambda n: 1 if n <= 1 else n * f(f)(n - 1))(10)
```
```python
def factorial(n: int) -> int:
    return 1 if n <= 1 else n * factorial(n - 1)
```

Cinco niveles de handlers para una operación frente a:
```python
def handle_request(request):
    validate(request)
    process(request)
```

## Cómo aplicarlo
1. Definir con precisión el objetivo y lo imprescindible.
2. Elegir la herramienta más simple y subir de nivel solo con justificación.
3. Probar la necesidad de cada componente.
4. Iterar y simplificar; resistir la tentación de agregar.

## Al revisar código
Marcar cada abstracción, capa o parámetro sin uso real y proponer la alternativa plana. Decir qué se ganaría. No simplificar hasta quitar estructura necesaria.

## Tensiones y límites
- Simple hoy, invasivo mañana: un diseño mínimo puede carecer de puntos de extensión. Hay tensión con Open-Closed: OCP favorece extensiones, KISS advierte contra las prematuras. Crear la extensión cuando aparezca la segunda necesidad.
- Simplicidad exige conocimiento: reconocer la solución simple requiere conocer los modismos del lenguaje.
- El umbral es subjetivo y depende del equipo, el lenguaje y el dominio.
- Sobresimplificar es otro error: quitar abstracciones útiles solo para reducir líneas deja el código rígido.

## Relacionados
YAGNI (no construir lo que no se necesita ahora), DRY (la duplicación suele sumar complejidad accidental, pero no abstraer por reflejo), Open-Closed.
