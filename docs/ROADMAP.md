# AniHub — Roadmap

## Estado general

La planificación documental fundacional está en curso. No se ha comenzado la implementación de funcionalidades.

## Etapas

| Etapa | Estado | Resultado / condición |
|---|---|---|
| Organización del proyecto | Aprobada | Monorepo con frontend y backend separados. |
| Estructura del monorepo | Aprobada | `apps/web`, `apps/api` y `packages/shared`; pnpm y Turborepo aprobados como workspace. |
| Paquete compartido | Aprobado | Tipos API, enums, validación, utilidades de fecha/formato y constantes agnósticas de framework. |
| Definición del producto | Aprobada | Visión y capacidades declaradas documentadas; las prioridades posteriores al MVP siguen pendientes. |
| MVP inicial | Aprobado | Web responsiva para usuarios interesados en anime: catálogo, fichas de obra, votación de obras de 1 a 10 y seguimiento por obra. |
| Ficha mínima de obra | Aprobada | Títulos, portada, sinopsis, formato, estado, fechas, episodios, géneros, estudios, temporada, origen, clasificación y enlace multimedia opcional. |
| Arquitectura inicial | Aprobada como base | Monorepo, NestJS modular y PostgreSQL administrado por Supabase; quedan pendientes detalles internos y despliegue exacto. |
| Frontend | Aprobado como base | Next.js + React, feature-first, con SSG/SSR público y cliente autenticado para datos privados. |
| Autenticación | Aprobada | Supabase Auth con email/contraseña, Google y GitHub; verificación obligatoria para acciones privadas, recuperación por email y vinculación OAuth confirmada. Perfil público mínimo: usuario y avatar. |
| Acceso a datos | Aprobado como base | Prisma se utilizará con NestJS y PostgreSQL/Supabase; el esquema físico sigue pendiente. |
| API backend | Aprobada como base | NestJS modular con perfiles, catálogo, adaptador externo, votos de obra, seguimiento y soporte; REST + JSON como contrato propio y episodios como dominio futuro. |
| Política de datos externos | Aprobada | No persistir metadatos externos ni imágenes; consultar en tiempo real o usar caché temporal solo si los permisos lo permiten. |
| Hosting | Aprobado | Vercel para Next.js, Render para NestJS y Supabase para Auth/Postgres; entornos local, preview y producción. |
| Modelo conceptual de datos | Aprobado | Identidad multiusuario, IDs internos, votos vigentes editables y seguimiento agregado con progreso adaptativo: manual si el total es desconocido y acotado al confirmarse. |
| Metodología e instrucciones del agente | Aprobadas | Flujo acotado, pruebas, Git y límites de autonomía documentados. |
| Estrategia de pruebas | Aprobada | Vitest/Testing Library y Playwright en frontend; Jest en NestJS; base aislada para datos; Turborepo para ejecución selectiva. E2E críticos: auth, catálogo, voto, seguimiento, perfil y logout. |
| Validación de proveedor externo | Diferida | Se aprobó lectura autorizada sin persistencia. AniList y MAL oficial son finalistas. La integración se inicia solo después de validar términos, atribución, cobertura e identificadores. |
| Cierre de documentación fundacional | En curso | Completar y revisar este roadmap y el README; después confirmar consistencia entre los documentos. |
| Implementación | Iniciada sin funcionalidades | El monorepo base, Next.js, NestJS y packages/shared están creados; catálogo, autenticación, base de datos e integración externa no están implementados. |

## Próximos acuerdos necesarios

1. Priorizar las capacidades posteriores al MVP descritas en [PRODUCT.md](./PRODUCT.md).
2. Resolver los permisos y la cobertura requeridos para seleccionar la fuente externa, especialmente los datos de episodio.
3. Decidir qué metadatos externos puede conservar o mostrar AniHub y cómo actualizarlos, si las condiciones lo permiten.
4. Completar las decisiones técnicas pendientes en [ARCHITECTURE.md](./ARCHITECTURE.md).
5. Completar las reglas y campos pendientes en [DATABASE.md](./DATABASE.md) para el alcance aprobado.
6. Aprobar la revisión final de documentación antes de planificar la implementación.

El orden refleja dependencias de decisión, no fechas ni estimaciones. Las etapas de producto, arquitectura, datos y desarrollo pueden revisarse si cambian los requisitos; los documentos responsables de cada área contienen el detalle vigente.
