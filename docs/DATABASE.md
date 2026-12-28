# AniHub — Base de datos

## Alcance

La base propia utilizará PostgreSQL administrado por Supabase. Este documento define el modelo conceptual, no un esquema SQL ni una implementación con ORM. La arquitectura general está en [ARCHITECTURE.md](./ARCHITECTURE.md).

## Decisiones aprobadas

- AniHub tendrá identidades de usuario propias para asociar votos y seguimiento.
- Supabase Auth será la dirección inicial para autenticación; el perfil interno de AniHub y su vínculo con la identidad externa siguen pendientes.
- El email debe estar verificado para acciones privadas. Las cuentas podrán recuperarse mediante restablecimiento por email y los proveedores OAuth deben vincularse con confirmación.
- Solo nombre de usuario y avatar serán públicos por defecto. Nombre visible, idioma, zona horaria y fecha de nacimiento son privados por defecto; la fecha podrá mostrarse opcionalmente como fecha exacta o edad.
- La desactivación de cuenta anonimizará datos personales y ocultará el perfil. Los datos agregados de votos podrán conservarse anonimizados; no se asignarán a una identidad después de la desactivación.
- Anime y episodios tendrán identificadores internos, independientes de cualquier proveedor externo.
- Los IDs externos se guardarán como referencias vinculadas a las entidades internas, no como identificadores principales de AniHub.
- Cada anime podrá tener episodios propios vinculados a él. Cada episodio tendrá una referencia inequívoca para sus votos.
- Una persona tendrá como máximo un voto vigente por anime y un voto vigente por episodio. El voto podrá editarse; el agregado se calculará a partir de los votos vigentes.
- El seguimiento tendrá un registro por usuario y anime, con progreso agregado. No se registrará individualmente cada episodio visto en esta etapa.
- El registro de seguimiento incluirá estado, número de episodios vistos, veces vistas, fechas de inicio y finalización, notas privadas y una visibilidad privada/pública.
- El número de episodios vistos no podrá superar el total confirmado del anime.
- Si el total no está confirmado, el progreso podrá mantenerse manualmente sin límite superior.
- Si una sincronización posterior confirma o corrige el total, el progreso se acotará al nuevo total y el ajuste deberá quedar visible.
- Al iniciar una repetición, el progreso volverá a cero y el contador de rewatch aumentará en uno.

## Entidades y relaciones conceptuales

- **User:** identidad propietaria de votos y seguimiento. No determina el mecanismo de autenticación.
- **UserProfile:** perfil propio asociado a la identidad de usuario, con nombre visible, avatar, nombre de usuario, idioma, zona horaria y fecha de nacimiento.
- **Anime:** obra del catálogo con identidad interna estable.
- **Episode:** episodio perteneciente a un anime.
- **ExternalAnimeReference:** asociación de un anime de AniHub con el identificador de un proveedor.
- **ExternalEpisodeReference:** asociación de un episodio con el identificador de un proveedor, cuando la fuente ofrezca ese dato y su uso esté permitido.
- **AnimeVote:** voto vigente de un usuario sobre un anime.
- **EpisodeVote:** voto vigente de un usuario sobre un episodio.
- **AnimeTracking:** estado y progreso personal de un usuario respecto de un anime.

Relaciones principales:

```text
User 1 ── 1 UserProfile
Anime 1 ── N Episode
Anime 1 ── N ExternalAnimeReference
Episode 1 ── N ExternalEpisodeReference
User 1 ── N AnimeVote       N ── 1 Anime
User 1 ── N EpisodeVote     N ── 1 Episode
User 1 ── N AnimeTracking   N ── 1 Anime
```

La combinación de usuario y anime será única en `AnimeVote` y `AnimeTracking`; la combinación de usuario y episodio será única en `EpisodeVote`. El nombre de usuario será único cuando se habilite el perfil. La combinación de proveedor e ID externo identificará una referencia externa.

## Datos externos

Las referencias externas permiten relacionar el catálogo de AniHub con una o más fuentes sin hacer que sus IDs sean la identidad interna. No se ha aprobado almacenar copias de descripciones, imágenes, puntuaciones u otros metadatos externos. Esa decisión depende de validar permisos, cobertura y política de actualización del proveedor elegido.

La política inicial aprobada es no persistir datos externos ni imágenes. Solo se admitirán consultas en tiempo real o caché temporal si los términos del proveedor y los límites técnicos lo permiten. La base propia se reserva para las entidades de AniHub y datos de usuario.

Las puntuaciones externas no son votos de AniHub. Los votos de AniHub se asocian a `Anime` o `Episode` internos. La disponibilidad y procedencia de episodios concretos siguen sujetas a la revisión de las APIs candidatas.

## Metadatos aprobados para el MVP

- Título principal y títulos alternativos.
- Portada.
- Sinopsis.
- Formato.
- Estado de emisión.
- Fechas de inicio y fin.
- Cantidad de episodios.
- Géneros.
- Estudios.
- Temporada y año.
- Origen de adaptación.
- Clasificación de contenido.
- Enlace multimedia opcional.

Estos campos son requisitos de la ficha del MVP. Su procedencia, persistencia y actualización siguen pendientes hasta validar permisos y cobertura de la fuente externa.

## Reglas aún por definir

- Validación concreta y representación del voto de obra en escala de 1 a 10.
- Definir si el voto por episodio se incorporará después y qué escala conservará.
- Fórmula, redondeo y presentación de los agregados.
- Campos exactos y tipo de progreso dentro de `AnimeTracking`. Los estados aprobados son: planeando, viendo, completado, pausa y abandonado.
- Campos descriptivos del catálogo y episodios.
- Formato de los IDs internos y representación concreta de los IDs externos.
- Reglas de numeración e identificación de especiales, recaps y episodios sin número convencional.
- Restricciones adicionales de unicidad, índices y comportamiento al eliminar entidades.
- Política de persistencia, sincronización y caché de datos externos, condicionada a los permisos del proveedor.
