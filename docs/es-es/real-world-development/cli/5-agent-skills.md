---
title: "Lección 5 - Personaliza y usa una habilidad quality-checks"
description: "Explora la habilidad existente quality-checks, personaliza el formato del informe y úsala para validar el filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Escribir código implica mucho más que escribir código. Ya has validado manualmente la funcionalidad y usado archivos de instrucciones para asegurar que sigue los estándares del equipo. Ahora necesitas ejecutar pruebas, lint y el resto de las comprobaciones de integración continua (CI).

Para estas tareas, las **habilidades de agente** son la opción adecuada. Las habilidades ayudan a Copilot a ejecutar operaciones repetibles.

En esta lección:

- explorarás la habilidad existente `quality-checks`;
- personalizarás el formato de sus resultados;
- recargarás y ejecutarás la habilidad.

## Escenario

Tailspin Toys usa la habilidad `quality-checks` para pruebas unitarias, lint y comprobaciones de tipos. El equipo quiere mejorar el informe para que los resultados sean más fáciles de leer.

## Instrucciones, scripts y recursos

Las habilidades de agente reúnen instrucciones reutilizables, scripts ejecutables y recursos de apoyo que el agente carga según se necesitan. Contienen una carpeta con el nombre de la habilidad y un archivo Markdown `SKILL.md`. Este archivo incluye frontmatter con nombre y descripción, una descripción general y orientación sobre cuándo debe llamarse. La carpeta también puede contener subcarpetas con scripts y recursos.

> [!NOTE]
> Los archivos y subcarpetas adicionales no son obligatorios. La habilidad `quality-checks` de Tailspin Toys solo contiene `SKILL.md`, porque usa los comandos existentes del proyecto.

Las habilidades pueden residir en `.github/skills` del proyecto para compartirse con el equipo, o en `~/.copilot/skills` para la cuenta de usuario.

## Explora la habilidad

Explora la habilidad creada por Tailspin Toys para ejecutar pruebas unitarias, lint y comprobaciones de tipos.

1. Vuelve a tu Codespace y abre `.github/skills/quality-checks/SKILL.md`.
2. Lee el `name` y el `description` del principio. Ayudan a Copilot a decidir cuándo llamar a la habilidad.
3. Lee las instrucciones y observa cómo guían el proceso de pruebas y lint.
4. Comprueba que la habilidad todavía no tiene una sección **Results output formatting**.

## Ejecuta la habilidad antes de modificarla

Las habilidades se pueden llamar directamente desde Copilot CLI o mediante lenguaje natural.

1. Vuelve a la conversación de filtrado en modo Interactive.
2. Usa esta instrucción:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Observa el informe final.

## Personaliza el informe

Actualiza la habilidad para indicar qué comandos se ejecutaron, si superaron la prueba y qué informaron las herramientas.

1. Abre `.github/skills/quality-checks/SKILL.md`.
2. Añade al final:

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. Guarda el archivo.

## Ejecuta la habilidad actualizada

Copilot CLI puede recargar habilidades modificadas sin reiniciar la conversación.

1. Introduce:

   ```plaintext
   /skills reload
   ```

2. Usa exactamente la misma instrucción anterior:

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. Compara el nuevo informe con el primero.

## Resumen y próximos pasos

Has personalizado y usado una habilidad de agente:

- has explorado `quality-checks`;
- has cambiado el formato de sus resultados;
- has recargado y ejecutado la habilidad.

Este cambio acompañará al filtrado en la solicitud de cambios de la funcionalidad. A continuación, permitirás que Copilot interactúe con el sitio mediante [el servidor MCP de Playwright][next-lesson].

## Más ejemplos de habilidades

Estos ejemplos comunitarios son referencias:

- [Especificación de Agent Skills][skill-spec]
- [Flujo de contribución: `make-repo-contribution`][contribution-example]
- [Documentos de requisitos: `prd`][prd-example]
- [Diagramas y script de exportación: `drawio`][drawio-example]
- [Pruebas en navegador: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
