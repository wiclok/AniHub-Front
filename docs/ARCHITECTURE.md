# AniHub — Arquitectura

## Estado

Este documento registra las decisiones aprobadas y distingue de ellas las propuestas y decisiones pendientes. No describe una implementación ni autoriza la sincronización de datos externos.

## Decisiones aprobadas

- AniHub se organizará como un monorepo con aplicaciones separadas en `apps/web` y `apps/api`, más recursos compartidos en `packages/shared`.
- El backend comenzará como un monolito modular con NestJS, no como un conjunto de microservicios.
- PostgreSQL será la base de datos propia y Supabase es la opción elegida para administrarla.
- El frontend se comunicará con la API propia de AniHub. El backend centralizará las reglas de la aplicación, el acceso a la base de datos y la integración con el proveedor de catálogo.
- El frontend será una aplicación Next.js con React, mantenida como una aplicación separada dentro del monorepo.
- Next.js usará una estrategia híbrida: páginas públicas de catálogo y ficha con SSG/SSR y datos privados y autenticados gestionados desde el cliente. La obtención externa seguirá sujeta a permisos y límites.
- El monorepo se organizará conceptualmente en `apps/web`, `apps/api` y `packages/shared`. Las carpetas físicas y los archivos de workspace se crearán solo en una etapa de implementación aprobada.
- pnpm será el gestor de paquetes y Turborepo la herramienta de ejecución y caché del monorepo. No se crearán workspaces ni archivos de configuración hasta una etapa de implementación aprobada.
- `packages/shared` contendrá únicamente tipos de API, enums de dominio, esquemas de validación agnósticos, utilidades de fecha/formato y constantes. No dependerá de Next.js ni NestJS.
- `apps/api` se organizará como un monolito NestJS modular con módulos para perfil/autenticación, catálogo, adaptador de proveedor externo, votos de obra, seguimiento y soporte técnico. Episodes existirá como dominio futuro sin habilitar votos ni endpoints en el MVP.
- La comunicación propia entre Next.js y NestJS será REST + JSON. GraphQL, si se usa en AniList, se mantendrá únicamente dentro del adaptador externo y no será el contrato público del frontend.
- AniList es la candidata preferida para la fuente externa, pero aún no está seleccionada. La API oficial de MyAnimeList (MAL) queda como alternativa.
- AniList y la API oficial de MAL se mantienen como finalistas sujetas a validación. Ninguna se seleccionará definitivamente hasta confirmar términos, atribución, cobertura de episodios e integridad de identificadores.
- La integración externa queda diferida hasta una etapa posterior; el primer desarrollo no dependerá de la selección ni credenciales de AniList/MAL.
- Una prueba representativa sin persistencia confirmó que AniList puede proporcionar los campos mínimos aprobados para una obra. La respuesta observada fue HTTP 200 y se obtuvo una cabecera de 30 solicitudes por minuto con 29 restantes. Esta prueba no confirma cobertura de todos los títulos ni permisos de uso.
- Supabase Auth será la dirección inicial para cuentas de usuario. El vínculo físico con el perfil interno sigue pendiente.
- El MVP ofrecerá registro y acceso por email/contraseña, Google y GitHub. El perfil interno conservará nombre visible, avatar, nombre de usuario, idioma, zona horaria y fecha de nacimiento.
- El email deberá verificarse antes de usar acciones privadas. La recuperación de cuenta usará restablecimiento por email; Google/GitHub se vincularán solo tras confirmación cuando coincida el email.
- El perfil público del MVP mostrará solo nombre de usuario y avatar. El nombre visible, idioma, zona horaria y fecha de nacimiento serán privados por defecto; la fecha podrá mostrarse opcionalmente como fecha exacta o edad.
- Prisma será la estrategia inicial de acceso a datos en el backend NestJS. El esquema y las migraciones no se crearán hasta aprobar una etapa de implementación concreta.
- Como política inicial, AniHub no persistirá metadatos externos ni imágenes obtenidas de proveedores. Las consultas podrán realizarse en tiempo real o mediante caché temporal solo si los permisos y límites lo permiten.
- La postura aprobada es lectura autorizada sin persistencia externa. La fuente no se seleccionará definitivamente hasta confirmar términos aplicables, atribución y uso permitido de datos e imágenes.
- Next.js se desplegará en Vercel, NestJS en Render y Auth/Postgres en Supabase. No se crearán cuentas, servicios, dominios ni secretos hasta una etapa de implementación aprobada.
- Los entornos mínimos serán local, preview y producción. Staging queda fuera del MVP.

## Componentes y comunicación

```text
Persona usuaria
      |
      v
Frontend Next.js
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

- `apps/web` se organizará por funcionalidades, con módulos separados para catálogo, ficha de obra, votos, seguimiento y autenticación. Las rutas concretas y los límites de componentes siguen pendientes.
- Decidir si Supabase se utilizará solo para PostgreSQL o también para autenticación u otros servicios.
- Definir cómo y cuándo consultar o actualizar datos externos, sujeto a los permisos y límites del proveedor elegido.
- Validar las condiciones de reutilización de datos e imágenes y la cobertura de episodios antes de seleccionar una fuente para almacenamiento o sincronización.
- Definir regiones, variables de entorno, dominios y configuración detallada por entorno.

Las decisiones sobre entidades, relaciones, restricciones y detalles de persistencia corresponden a [DATABASE.md](./DATABASE.md).
