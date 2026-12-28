# AniHub — Roadmap

## Estado general

La planificación documental fundacional está en curso. No se ha comenzado la implementación de funcionalidades.

## Etapas

| Etapa | Estado | Resultado / condición |
|---|---|---|
| Organización del proyecto | Aprobada | Monorepo con frontend y backend separados; rutas concretas pendientes. |
| Definición del producto | Aprobada | Visión y capacidades declaradas documentadas; alcance del MVP y prioridades de producto pendientes. |
| Arquitectura inicial | Aprobada como base | NestJS modular y PostgreSQL administrado por Supabase; framework frontend, autenticación, ORM y hosting pendientes. |
| Modelo conceptual de datos | Aprobado | Identidad multiusuario, IDs internos, votos vigentes editables y seguimiento agregado; reglas de campos y esquema físico pendientes. |
| Metodología e instrucciones del agente | Aprobadas | Flujo acotado, pruebas, Git y límites de autonomía documentados. |
| Validación de proveedor externo | Pendiente | AniList es la candidata preferida y MAL oficial la alternativa. Faltan validar condiciones de reutilización, cobertura de episodios y política permitida de almacenamiento/actualización. |
| Cierre de documentación fundacional | En curso | Completar y revisar este roadmap y el README; después confirmar consistencia entre los documentos. |
| Implementación | No iniciada | Empezará solo cuando se acuerden alcance inicial y decisiones necesarias para la primera entrega. |

## Próximos acuerdos necesarios

1. Acordar un MVP y priorizar las capacidades descritas en [PRODUCT.md](./PRODUCT.md).
2. Resolver los permisos y la cobertura requeridos para seleccionar la fuente externa, especialmente los datos de episodio.
3. Decidir qué metadatos externos puede conservar o mostrar AniHub y cómo actualizarlos, si las condiciones lo permiten.
4. Completar las decisiones técnicas pendientes en [ARCHITECTURE.md](./ARCHITECTURE.md).
5. Completar las reglas y campos pendientes en [DATABASE.md](./DATABASE.md) para el alcance aprobado.
6. Aprobar la revisión final de documentación antes de planificar la implementación.

El orden refleja dependencias de decisión, no fechas ni estimaciones. Las etapas de producto, arquitectura, datos y desarrollo pueden revisarse si cambian los requisitos; los documentos responsables de cada área contienen el detalle vigente.
