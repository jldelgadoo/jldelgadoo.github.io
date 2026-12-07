---
name: resilience-patterns
description: "Diseña y revisa resiliencia en sistemas distribuidos con timeout, reintentos, fallback, circuit breaker, bulkhead, idempotencia, outbox y saga. Usar al integrar con servicios externos o internos, al diseñar flujos que cruzan servicios, al investigar caídas en cascada, o al preparar pruebas de fallo."
---
# Patrones de resiliencia

Fuentes: wiki de Software Architecture Design (Circuit Breaker, Bulkhead, Resiliency Patterns, Idempotency, Outbox, Saga). Resumen y reescritura propia.

## Principio
En un sistema distribuido todo lo que puede fallar fallará: la red se corta, las respuestas se demoran, los servicios caen. Diseñar para el fallo significa decidir de antemano qué hace el sistema cuando una dependencia falla, y probarlo. Una llamada que se cuelga es peor que una que falla rápido, porque agota hilos y arrastra a quien la llama.

## De qué modo falla, qué patrón
| Modo de fallo | Patrón | Idea |
| --- | --- | --- |
| Llamada que se cuelga | Timeout | Tope de espera por llamada, medido con la latencia real (por ejemplo, p99 más margen). |
| Fallo transitorio | Retry | Reintentar pocas veces con retroceso exponencial y jitter, solo si la operación es segura de repetir. |
| Dependencia caída o degradada | Circuit breaker | Tras un umbral de fallos pasa a Abierto y falla de inmediato, luego prueba en Semiabierto y vuelve a Cerrado. |
| Una dependencia consume todos los recursos | Bulkhead | Pools aislados por dependencia o cliente, para que la falla se quede en su compartimento. |
| No hay respuesta útil | Fallback | Valor por defecto, caché o función reducida en lugar de error total. |
| Cola de espera lenta | Hedging | Lanzar una segunda petición si la primera tarda demasiado (solo para lecturas idempotentes). |
| Reintentos duplican efectos | Idempotencia | La misma petición repetida produce el mismo resultado. |
| Evento y dato deben salir juntos | Outbox | Guardar el evento en la misma transacción que el dato y publicarlo después. |
| Flujo de varios servicios | Saga | Secuencia de transacciones locales con compensación si un paso falla. |

## Circuit breaker
Estados: Cerrado (las llamadas pasan y se cuentan los fallos), Abierto (se rechaza de inmediato durante un periodo), Semiabierto (se dejan pasar pocas llamadas de prueba). Definir el umbral, la ventana de medición, el tiempo en Abierto y qué devuelve mientras tanto (error claro o fallback). Registrar y alertar los cambios de estado. Bibliotecas habituales: Resilience4j (Java) y Polly (.NET).

## Bulkhead
Como los compartimentos de un barco: limitar las llamadas concurrentes por dependencia (pool de hilos o semáforo), de modo que una dependencia lenta no consuma todos los hilos del servicio. Se combina con el circuit breaker.

## Reintentos
Solo ante errores transitorios y en operaciones idempotentes. Tope de intentos, retroceso exponencial con jitter y presupuesto total de tiempo. Cuidar la tormenta de reintentos: si cada capa reintenta, la carga se multiplica.

## Idempotencia
Una operación idempotente puede repetirse sin cambiar el resultado más allá de la primera vez. Para escrituras, usar una clave de idempotencia enviada por el cliente y guardada por el servidor con el resultado. Los consumidores de mensajes deben tolerar duplicados (entrega al menos una vez), por ejemplo deduplicando por id de mensaje (patrón Inbox).

## Outbox
Problema: guardar en la base de datos y publicar el evento son dos operaciones, y una puede fallar. Solución: escribir el dato y el evento en una tabla outbox dentro de la misma transacción, y que un proceso aparte publique los eventos pendientes. Entrega al menos una vez, así que el consumidor debe ser idempotente.

## Saga
Reemplaza a las transacciones distribuidas (2PC), que bloquean y escalan mal. Cada paso es una transacción local y cada uno tiene una acción compensatoria que lo deshace. Dos formas: coreografía (los servicios reaccionan a eventos) y orquestación (un coordinador dirige los pasos). Las compensaciones son semánticas, no un rollback técnico, y deben ser idempotentes.

## Procedimiento de diseño
1. Listar cada llamada que cruza un límite (red, proceso, equipo).
2. Para cada una, escribir qué ocurre si falla, se demora o responde mal, y qué ve el usuario.
3. Fijar timeout, política de reintento y, si aplica, breaker, bulkhead y fallback, con valores sustentados en mediciones.
4. Marcar las operaciones que deben ser idempotentes y definir la clave.
5. Para flujos entre servicios, elegir outbox o saga y definir compensaciones.
6. Definir qué se mide y se alerta: tasa de error, latencia, estado del breaker, saturación del pool, reintentos.
7. Probar el fallo: inyectar fallas (corte, lentitud, errores 5xx) y comprobar que el sistema degrada como se diseñó.

## Verificación mínima
- Con la dependencia caída, el servicio responde dentro del tiempo acordado.
- Con la dependencia lenta, no se agotan hilos ni conexiones.
- Un reintento no duplica cobros, correos ni registros.
- Tras recuperarse la dependencia, el breaker vuelve a Cerrado.
- Los eventos pendientes se publican tras una caída del proceso.

## Límites
Cada patrón añade complejidad y estados que hay que operar. Aplicar solo donde exista un modo de fallo real (KISS). Un fallback silencioso puede ocultar errores: mostrarlo en métricas. Nada de esto reemplaza un plan de continuidad ni la recuperación ante desastres.

## Relacionados
Elección de estilo de arquitectura, estrategia de pruebas, ADR.
