# AniHub — Arquitectura

## Estado

Este documento registra las decisiones aprobadas y distingue de ellas las propuestas y decisiones pendientes. No describe una implementación ni autoriza la sincronización de datos externos.

## Decisiones aprobadas

- AniHub se organizará como un monorepo con aplicaciones de frontend y backend separadas. Los nombres y rutas concretas de esas aplicaciones siguen pendientes.
- El backend comenzará como un monolito modular con NestJS, no como un conjunto de microservicios.
- PostgreSQL será la base de datos propia y Supabase es la opción elegida para administrarla.
- El frontend se comunicará con la API propia de AniHub. El backend centralizará las reglas de la aplicación, el acceso a la base de datos y la integración con el proveedor de catálogo.
- AniList es la candidata preferida para la fuente externa, pero aún no está seleccionada. La API oficial de MyAnimeList (MAL) queda como alternativa.

## Componentes y comunicación

```text
Persona usuaria
      |
      v
Frontend de AniHub (tecnología pendiente)
      |
      v
API de AniHub (NestJS, monolito modular)
      |                         |
      v                         v
PostgreSQL administrado       Proveedor externo
por Supabase                  AniList (candidato) / MAL (alternativa)
```

El backend aislará la aplicación de las diferencias entre las APIs externas. Así, las consultas del frontend no dependerán directamente del formato de AniList o MAL y el proveedor podrá cambiarse si las condiciones o la cobertura dejan de ser adecuadas.

Los módulos y límites internos se definirán conforme se acuerden las reglas de producto y el modelo de datos. El monolito modular permite mantener esas responsabilidades separadas sin asumir desde el inicio el costo operativo de servicios independientes.

## Integración externa y datos propios

La API externa se considera una fuente candidata de información de catálogo; no es todavía la fuente aprobada para importar, almacenar ni redistribuir sus datos. Antes de habilitar persistencia o sincronización deben validarse las condiciones de uso, los campos necesarios y la cobertura de episodios.

Las puntuaciones que publique un proveedor no se considerarán automáticamente votaciones de AniHub. El alcance y almacenamiento de las valoraciones y del seguimiento propios se detallarán en el modelo de datos, manteniéndolos diferenciados de los datos externos.

## Decisiones pendientes

- Elegir el framework y la organización interna del frontend.
- Definir si AniHub requiere cuentas de usuario y, de ser así, comparar Supabase Auth con otras opciones.
- Decidir si Supabase se utilizará solo para PostgreSQL o también para autenticación u otros servicios.
- Elegir ORM o estrategia de acceso a datos para NestJS; Prisma es una opción conocida, no una decisión aprobada.
- Definir cómo y cuándo consultar o actualizar datos externos, sujeto a los permisos y límites del proveedor elegido.
- Elegir hosting, despliegue y configuración por entorno.
- Acordar las rutas concretas del frontend y backend dentro del monorepo.

Las decisiones sobre entidades, relaciones, restricciones y detalles de persistencia corresponden a [DATABASE.md](./DATABASE.md).
