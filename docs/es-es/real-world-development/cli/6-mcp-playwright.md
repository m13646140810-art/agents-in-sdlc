---
title: "Lección 6 - Valida la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y úsalo para explorar el filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como hemos visto, escribir código implica mucho más que añadir líneas. Hay que trabajar con datos y servicios externos, además de proporcionar a Copilot automatizaciones adicionales. Aquí es donde entran los servidores MCP: permiten a Copilot usar herramientas y servicios que no están integrados en la CLI.

En esta lección:

- entenderás qué es Model Context Protocol (MCP) y cómo lo usa Copilot CLI;
- añadirás el servidor MCP de Playwright si aún no está disponible;
- pedirás al agente que controle un navegador y explore la funcionalidad de filtrado.

## Escenario

Las pruebas unitarias y E2E son importantes, pero validar cambios en la interfaz requiere interactuar con ella. Quieres permitir que Copilot use el sitio como lo haría una persona usuaria para automatizar las comprobaciones y aumentar la confianza en el resultado.

## Qué es Model Context Protocol (MCP)

[Model Context Protocol (MCP)][mcp-blog-post] ofrece a los agentes de IA una forma de comunicarse con herramientas y servicios externos en tiempo real. Cada servidor MCP funciona como puente entre el agente y un conjunto concreto de herramientas y recursos.

Entre los servidores existentes se encuentran:

- **[Servidor MCP de GitHub][github-mcp]**: proporciona acceso a API para gestionar repositorios, incidencias y solicitudes de cambios.
- **[Servidor MCP de Playwright][playwright-mcp-server]**: proporciona automatización de navegador mediante Playwright.

GitHub mantiene un [registro MCP][mcp-registry] para descubrir servidores y contribuir al ecosistema.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia del proyecto. Antes de usarlos, revisa su código fuente, verifica la organización responsable y considera las implicaciones de seguridad.

## Añade el servidor MCP de Playwright

Si el servidor MCP de Playwright aún no está disponible, añádelo para que Copilot pueda interactuar con el sitio.

> [!NOTE]
> Si Playwright MCP ya está configurado en Copilot CLI, omite estos pasos y pasa a la siguiente sección.

1. Vuelve a tu Codespace.
2. Introduce el siguiente comando en Copilot CLI para abrir el diálogo de servidores MCP:

   ```plaintext
   /mcp add
   ```

3. Introduce `playwright` como nombre y pulsa <kbd>Tab</kbd>.
4. Confirma el tipo **STDIO** pulsando <kbd>Enter</kbd> y después <kbd>Tab</kbd>.
5. Pega lo siguiente en el diálogo **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pulsa <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para guardar.
7. Pulsa <kbd>Esc</kbd> para salir del diálogo MCP.

## Pide a Copilot que explore la funcionalidad con Playwright

Ya has comprobado manualmente que la funcionalidad funciona. Ahora usa el servidor MCP de Playwright disponible en Copilot para hacer lo mismo.

1. Usa la siguiente instrucción para pedir a Copilot que valide la funcionalidad:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> No es estrictamente necesario indicar a Copilot que use MCP, porque normalmente lo detectará por sí mismo. Conocer la herramienta adecuada permite orientarlo y puede ahorrar tokens.

2. Observa los pasos que Copilot ejecuta en el navegador.
3. Lee el informe y comprueba que todo se comporta como se espera.

Copilot iniciará el servidor, usará Playwright para interactuar con el sitio, lo detendrá y te entregará el informe.

## Resumen y próximos pasos

Has usado el servidor MCP de Playwright para explorar la funcionalidad en un navegador real desde Copilot CLI:

- has aprendido qué es MCP y cómo lo usa Copilot CLI;
- has añadido el servidor MCP de Playwright;
- has pedido al agente que controle un navegador y explore el filtrado.

A continuación, [crearás un agente personalizado de QA][next-lesson] que reúne la habilidad y las herramientas de navegador.

## Recursos

- [Qué es MCP y por qué está en todas partes][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Añadir servidores MCP a Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
