# AniHub

AniHub es un proyecto personal en planificación: una plataforma dedicada al anime para consultar un catálogo e información de obras, votar anime y episodios, y llevar seguimiento personal. La comunidad se contempla para una etapa futura.

## Organización

AniHub se organizará como un monorepo con aplicaciones de frontend y backend separadas. La documentación compartida del proyecto vive en `docs/`; las instrucciones permanentes para el agente de VS Code están en `.github/`.

El frontend se basará en Next.js con React dentro del monorepo `apps/web`; el backend usará NestJS modular en `apps/api`, con Prisma y PostgreSQL/Supabase. `packages/shared` alojará recursos compartidos. El despliegue previsto será Vercel, Render y Supabase para entornos local, preview y producción. No hay funcionalidades implementadas ni cuentas o servicios desplegados.

## Documentación

- [Producto](docs/PRODUCT.md): visión, capacidades, alcance y decisiones de producto pendientes.
- [Arquitectura](docs/ARCHITECTURE.md): componentes, comunicación y decisiones técnicas aprobadas o pendientes.
- [Base de datos](docs/DATABASE.md): entidades, relaciones y reglas conceptuales de datos.
- [Desarrollo](docs/DEVELOPMENT.md): metodología, convenciones, Git y pruebas.
- [Roadmap](docs/ROADMAP.md): etapas, estado y próximos acuerdos.
- [Instrucciones del agente](.github/copilot-instructions.md): límites permanentes para el agente de desarrollo.

Cada documento tiene una responsabilidad específica. Para comenzar a colaborar, revisa las instrucciones del agente y el documento del área correspondiente; consulta el roadmap para conocer el estado vigente. Las tareas de implementación se definirán una vez acordado el alcance inicial y resueltas las decisiones que lo bloquean.

## Estado actual

La planificación fundacional está documentada y aprobada por etapas. AniList es una candidata preferida para datos externos, todavía no seleccionada; antes de persistir o redistribuir contenido deben validarse los permisos y la cobertura necesaria. No se ha iniciado la implementación.
