---
name: api-design-review
description: "Diseña y revisa APIs (REST, GraphQL, gRPC): recursos, verbos y códigos HTTP, versionado, compatibilidad hacia atrás, idempotencia, errores y modelo de madurez de Richardson. Usar al crear o cambiar un contrato de API, al elegir entre REST, GraphQL y gRPC, o al evaluar si un cambio rompe a los consumidores."
---
# Revisión de diseño de APIs

Fuentes: wiki de Software Architecture Design (API Design Principles, Richardson Maturity Model, REST, Idempotency, contract testing). Resumen y reescritura propia.

## Elegir el estilo
| Estilo | Fuerte en | Débil en |
| --- | --- | --- |
| REST | Recursos, caché HTTP, simplicidad, amplio soporte | Sobre o sub-obtención de datos, muchos viajes |
| GraphQL | El cliente pide justo lo que necesita, una sola ida | Caché, complejidad del servidor, problema N+1, control de costo de consultas |
| gRPC | Rendimiento, contratos estrictos (Protocol Buffers), streaming | Soporte en navegadores, depuración manual |

Por defecto, REST. Pasar a GraphQL cuando hay muchos clientes con necesidades de datos distintas, y a gRPC para comunicación interna de alto rendimiento y contrato estricto. KISS: no elegir por moda.

## Modelo de madurez de Richardson
- Nivel 0: un solo endpoint y un solo verbo (RPC sobre HTTP).
- Nivel 1: recursos con URI propias (sustantivos, no acciones).
- Nivel 2: verbos HTTP con su semántica y códigos de estado significativos. Es el objetivo práctico de la mayoría.
- Nivel 3: HATEOAS, enlaces que guían al cliente. Útil si el cliente debe descubrir acciones.

## Recursos y verbos
- URI con sustantivos en plural y jerarquía clara: `/solicitudes/123/documentos`.
- GET lee, es seguro e idempotente y permite caché. POST crea o ejecuta una acción. PUT reemplaza. PATCH modifica parcialmente. DELETE elimina. PUT y DELETE son idempotentes.
- Nunca cambiar estado con GET.

## Códigos de estado y errores
- 200 OK, 201 Created (con `Location`), 204 sin contenido, 400 petición inválida, 401 no autenticado, 403 sin permiso, 404 no existe, 409 conflicto, 422 validación semántica, 429 límite de uso, 5xx fallo del servidor.
- Errores por código de estado, no con 200 y un campo "error" en el cuerpo.
- Formato de error único y estable (código, mensaje legible, detalle, id de correlación). No exponer trazas ni datos internos ni sensibles.

## Idempotencia
Para POST que crea o cobra, aceptar una cabecera `Idempotency-Key`, guardar la clave con la respuesta y devolver la misma respuesta ante una repetición. Documentar qué operaciones son seguras de reintentar.

## Versionado y compatibilidad hacia atrás
- Cambios compatibles (aditivos): agregar campos opcionales, endpoints nuevos, valores nuevos en respuestas. Los clientes deben ignorar campos desconocidos.
- Cambios que rompen: quitar o renombrar campos, cambiar tipos o significado, volver obligatorio un campo, cambiar códigos de estado, endurecer validaciones.
- Para un cambio que rompe: nueva versión (en la ruta `/v2/` o por cabecera), periodo de convivencia con fecha de retiro anunciada y migración acompañada.
- Preferir evolucionar de forma aditiva y dejar las versiones mayores como último recurso.

## Contratos y verificación
- Describir la API en una especificación (OpenAPI, esquema GraphQL o .proto) como fuente única.
- Pruebas de contrato guiadas por el consumidor para detectar rupturas antes de publicar.
- Pruebas de compatibilidad: comparar la especificación nueva con la vigente en CI.

## Otros puntos a revisar
- Paginación (cursor mejor que offset en datos que cambian), filtros y orden con nombres consistentes.
- Autenticación y autorización por recurso, mínimo privilegio, límites de uso.
- Nombres coherentes (un solo estilo de mayúsculas, fechas en ISO 8601, unidades explícitas).
- Operaciones largas: devolver 202 con un recurso de estado en vez de bloquear.
- Observabilidad: id de correlación y métricas por endpoint.

## Formato del informe de revisión
1. Hallazgo y endpoint.
2. Impacto en los consumidores (rompe o no rompe).
3. Cambio propuesto y ruta de migración.
4. Verificación (prueba de contrato, compatibilidad).
5. Prioridad.

## Límites
Elegir el nivel de madurez según la necesidad, no por completitud. HATEOAS completo rara vez compensa. Las reglas de versionado dependen de si los consumidores son internos y coordinables o externos.

## Relacionados
Estrategia de pruebas, patrones de resiliencia (idempotencia), ADR para registrar la decisión de estilo.
