# AniHub — Desarrollo

## Metodología

- Trabajar en tareas acotadas con alcance y criterios de aceptación explícitos.
- Antes de modificar, revisar el contexto, los patrones existentes y la documentación pertinente.
- Preferir cambios pequeños y coherentes; evitar ampliar el alcance sin aprobación.
- Ejecutar las pruebas, validaciones y comprobaciones pertinentes al cambio, e informar sus resultados.
- Actualizar la documentación afectada cuando cambie una decisión aprobada.
- Si faltan requisitos o una elección afecta producto, arquitectura o datos, detenerse y solicitar orientación en lugar de inventar una decisión.

## Convenciones

- Mantener la documentación del proyecto y la comunicación en español.
- Usar inglés para código, nombres de símbolos e identificadores técnicos.
- Seguir las convenciones del lenguaje, framework y herramientas que se aprueben para cada aplicación.
- Mantener cada documento dentro de su responsabilidad y enlazar a la fuente de información correspondiente en vez de duplicarla.

## Git e integración

- Organizar el trabajo en ramas cortas y revisar los cambios antes de integrarlos.
- No crear commits ni publicar cambios automáticamente; hacerlo solo cuando se solicite.
- No sobrescribir ni descartar cambios ajenos al trabajo en curso.

## Pruebas y calidad

- Añadir o actualizar pruebas para el comportamiento nuevo o corregido.
- Ejecutar la validación más pequeña que cubra el cambio y escalar a comprobaciones más amplias cuando el resultado lo requiera.
- No afirmar que una validación pasó si no se ejecutó; informar con claridad las pruebas omitidas o fallidas.
- Frontend: Vitest y Testing Library para componentes y lógica; Playwright para los flujos críticos E2E.
- Backend NestJS: Jest para pruebas unitarias y de integración.
- Base de datos: probar migraciones y reglas relevantes con una base aislada antes de cambiar el esquema compartido.
- Monorepo: Turborepo ejecutará y cacheará las validaciones por proyecto y dependencias.

Los flujos E2E mínimos del MVP serán: registro/verificación/login, búsqueda y apertura de una obra, voto y edición de voto, actualización de seguimiento, edición de perfil y cierre de sesión.

## Control de decisiones y acciones

El agente puede implementar tareas aprobadas dentro del alcance definido. Debe pedir autorización antes de cambiar el alcance o la arquitectura, añadir dependencias, modificar el esquema o las migraciones, desplegar o ejecutar acciones destructivas. Las reglas permanentes para el agente de VS Code están en [copilot-instructions.md](../.github/copilot-instructions.md).
