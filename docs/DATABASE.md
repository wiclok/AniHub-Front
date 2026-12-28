# AniHub — Base de datos

## Alcance

La base propia utilizará PostgreSQL administrado por Supabase. Este documento define el modelo conceptual, no un esquema SQL ni una implementación con ORM. La arquitectura general está en [ARCHITECTURE.md](./ARCHITECTURE.md).

## Decisiones aprobadas

- AniHub tendrá identidades de usuario propias para asociar votos y seguimiento. La forma de autenticación y el proveedor de cuentas siguen pendientes.
- Anime y episodios tendrán identificadores internos, independientes de cualquier proveedor externo.
- Los IDs externos se guardarán como referencias vinculadas a las entidades internas, no como identificadores principales de AniHub.
- Cada anime podrá tener episodios propios vinculados a él. Cada episodio tendrá una referencia inequívoca para sus votos.
- Una persona tendrá como máximo un voto vigente por anime y un voto vigente por episodio. El voto podrá editarse; el agregado se calculará a partir de los votos vigentes.
- El seguimiento tendrá un registro por usuario y anime, con progreso agregado. No se registrará individualmente cada episodio visto en esta etapa.

## Entidades y relaciones conceptuales

- **User:** identidad propietaria de votos y seguimiento. No determina el mecanismo de autenticación.
- **Anime:** obra del catálogo con identidad interna estable.
- **Episode:** episodio perteneciente a un anime.
- **ExternalAnimeReference:** asociación de un anime de AniHub con el identificador de un proveedor.
- **ExternalEpisodeReference:** asociación de un episodio con el identificador de un proveedor, cuando la fuente ofrezca ese dato y su uso esté permitido.
- **AnimeVote:** voto vigente de un usuario sobre un anime.
- **EpisodeVote:** voto vigente de un usuario sobre un episodio.
- **AnimeTracking:** estado y progreso personal de un usuario respecto de un anime.

Relaciones principales:

```text
Anime 1 ── N Episode
Anime 1 ── N ExternalAnimeReference
Episode 1 ── N ExternalEpisodeReference
User 1 ── N AnimeVote       N ── 1 Anime
User 1 ── N EpisodeVote     N ── 1 Episode
User 1 ── N AnimeTracking   N ── 1 Anime
```

La combinación de usuario y anime será única en `AnimeVote` y `AnimeTracking`; la combinación de usuario y episodio será única en `EpisodeVote`. La combinación de proveedor e ID externo identificará una referencia externa.

## Datos externos

Las referencias externas permiten relacionar el catálogo de AniHub con una o más fuentes sin hacer que sus IDs sean la identidad interna. No se ha aprobado almacenar copias de descripciones, imágenes, puntuaciones u otros metadatos externos. Esa decisión depende de validar permisos, cobertura y política de actualización del proveedor elegido.

Las puntuaciones externas no son votos de AniHub. Los votos de AniHub se asocian a `Anime` o `Episode` internos. La disponibilidad y procedencia de episodios concretos siguen sujetas a la revisión de las APIs candidatas.

## Reglas aún por definir

- Escala, validación y representación del valor de un voto.
- Fórmula, redondeo y presentación de los agregados.
- Estados y campos exactos de `AnimeTracking`.
- Campos descriptivos del catálogo y episodios.
- Formato de los IDs internos y representación concreta de los IDs externos.
- Reglas de numeración e identificación de especiales, recaps y episodios sin número convencional.
- Reglas de baja, privacidad, retención y eliminación de datos de usuario.
- Restricciones adicionales de unicidad, índices y comportamiento al eliminar entidades.
- Política de persistencia, sincronización y caché de datos externos, condicionada a los permisos del proveedor.
