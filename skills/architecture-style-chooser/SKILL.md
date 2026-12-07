---
name: architecture-style-chooser
description: "Guía la elección de estilo arquitectónico (capas, monolito modular, microservicios, orientada a eventos, SOA) y planifica la migración incremental. Usar al diseñar un sistema nuevo, al evaluar dividir un monolito en servicios, al revisar si hay demasiados servicios, o al justificar una arquitectura ante un comité."
---
# Elegir el estilo de arquitectura

Fuentes: wiki de Software Architecture Design (comparación de estilos, Modular Monolith, Microservices, Layered). Resumen y reescritura propia.

## Eje fundamental
Monolito (todo se despliega como una unidad) frente a distribuido (componentes desplegados por separado que se hablan por red). El monolito modular es el punto intermedio: código organizado por dominio, desplegado como uno solo.

## Perfiles
| Estilo | Divide por | Despliegue | Complejidad operativa | Conviene cuando | Evitar cuando |
| --- | --- | --- | --- | --- | --- |
| Capas (N-tier) | Preocupación técnica | Una unidad o por niveles | Baja | CRUD empresarial, equipos que parten, claridad de responsabilidades | Dominios complejos que necesitan autonomía de equipos o escalas muy distintas |
| Monolito modular | Dominio, con límites forzados | Una unidad | Baja | Producto nuevo, dominios aún inciertos, equipo sin madurez distribuida | Escalado o despliegue independiente como requisito duro |
| Microservicios | Dominio de negocio | Independiente por servicio | Alta | Muchos equipos, dominios claros, escalas distintas | Equipo pequeño, poca madurez DevOps, límites poco claros |
| Orientada a eventos | Tipo de evento | Componentes más broker | Media a alta | Notificaciones, flujos IoT, desacoplar productores y consumidores | Petición/respuesta simple donde lo asíncrono solo añade complejidad |
| SOA | Capacidad de negocio | Infraestructura compartida con bus | Alta (gobierno) | Integrar sistemas heredados en grandes empresas | Proyectos nuevos y organizaciones pequeñas |

## Preguntas de decisión (en este orden)
1. ¿Qué atributos de calidad mandan (disponibilidad, escalado, tiempo de cambio, costo, seguridad)? Medirlos, no suponerlos.
2. ¿Los límites de dominio son claros y estables? Si no, no distribuir todavía.
3. ¿Cuántos equipos hay y necesitan desplegar de forma independiente?
4. ¿Las cargas de cada dominio escalan de forma muy distinta?
5. ¿El equipo tiene madurez para operar un sistema distribuido (CI/CD, observabilidad, trazas, orquestación)?
6. ¿Qué pasa con la consistencia? Distribuido implica consistencia eventual y compensaciones, no transacciones simples.
7. ¿Cuál es el estilo más simple que cumple los requisitos de hoy? (KISS)

## Monolito modular: reglas
- Cada módulo posee su dominio y sus tablas, y expone una interfaz explícita.
- Los internos son privados; nadie lee tablas de otro módulo.
- Preferir comunicación entre módulos mediante interfaces o eventos.
- Forzar los límites con herramientas (modificadores de acceso, ArchUnit o NetArchTest en CI). Sin eso, se erosionan.

## Microservicios: condiciones mínimas
Servicios por dominio con su propia base de datos, despliegue independiente, equipo dueño ("lo construyes, lo operas"), automatización de infraestructura, diseño para el fallo (ver patrones de resiliencia), observabilidad y puerta de enlace. Sin esto el resultado es un monolito distribuido, peor que ambos.

## Estrategia recomendada por defecto
"Monolito primero": empezar con un monolito modular, aprender los límites reales del dominio y extraer un servicio solo con una necesidad operativa demostrada (escala independiente, autonomía de equipo, tecnología distinta). Extraer de forma incremental con el patrón del higo estrangulador: una fachada que enruta cada capacidad al módulo viejo o al nuevo, y se mueve de a una.

## Verificar antes de extraer un servicio
- Métrica que justifica el aislamiento (carga, tasa de cambio, requisito de aislamiento).
- Qué pasa con el sistema si el servicio nuevo falla (tiempos de espera, degradación).
- Quién lo opera y cómo se despliega y observa.
- Cómo se migran los datos y se mantiene la consistencia.

## Salida esperada
Recomendación con: contexto y supuestos, opciones comparadas contra los atributos de calidad, decisión, riesgos aceptados, señales que obligarían a revisar y plan de evolución. Registrar la decisión como ADR.

## Límites
La comparación es una guía, no una regla. El umbral de "suficientemente complejo" depende del equipo y del dominio. Las arquitecturas también se erosionan con el tiempo: revisar los límites periódicamente.

## Relacionados
KISS, YAGNI, acoplamiento y cohesión, ADR, patrones de resiliencia.
