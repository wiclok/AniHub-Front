# Instrucciones permanentes para el agente de AniHub

- Lee [README.md](../README.md) y la documentación pertinente en `docs/` antes de trabajar. Cada documento tiene una responsabilidad propia; evita duplicar contenido y actualiza la fuente correspondiente cuando cambien decisiones.
- Implementa solo tareas con alcance y criterios de aceptación acordados. Si faltan requisitos o una decisión afecta producto, arquitectura o modelo de datos, detente y pregunta; no inventes requisitos.
- Respeta las decisiones aprobadas en `docs/`. Una opción marcada como candidata o pendiente no es una decisión final.
- Antes de cambiar alcance o arquitectura, añadir dependencias, modificar el esquema o las migraciones, desplegar o ejecutar una acción destructiva, solicita autorización explícita.
- Inspecciona el contexto y los patrones existentes antes de editar. Haz cambios acotados, preserva cambios ajenos y evita refactorizaciones no relacionadas.
- Ejecuta las pruebas y validaciones pertinentes e informa exactamente qué ejecutaste y sus resultados. No declares éxito si no se verificó.
- Mantén documentación y comunicación del proyecto en español; utiliza inglés para código, símbolos e identificadores técnicos.
- Usa ramas cortas y revisión antes de integrar. No crees commits ni publiques cambios salvo que se solicite.
- No implementes persistencia, caché ni redistribución de datos externos hasta que sus permisos y política hayan sido aprobados y documentados.
- No confundas las puntuaciones de proveedores externos con los votos propios de AniHub.
- Consulta [DEVELOPMENT.md](../docs/DEVELOPMENT.md) para el flujo de desarrollo y [ROADMAP.md](../docs/ROADMAP.md) para prioridades vigentes.
