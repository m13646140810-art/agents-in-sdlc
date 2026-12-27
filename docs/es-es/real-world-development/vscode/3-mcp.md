---
title: "Ejercicio 3 - Pruebas con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Modo agente][previous-lesson] · [Siguiente ejercicio: Agentes personalizados →][next-lesson]

Ya has creado la funcionalidad de filtrado. Antes de abrir una solicitud de cambios, debes comprobar que funciona en el navegador. Conectarás el servidor **MCP de Playwright** y permitirás que Copilot controle un navegador real para probar la funcionalidad y publicar la rama.

En este ejercicio:

- aprenderás qué es Model Context Protocol (MCP);
- añadirás el servidor MCP de Playwright al espacio de trabajo;
- pedirás a Copilot que pruebe el filtrado en el navegador;
- publicarás la rama y abrirás una solicitud de cambios.

## Qué es Model Context Protocol (MCP)

El modo agente gana potencia cuando puede comunicarse con herramientas externas. [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) permite que el agente consulte servicios externos y realice acciones.

Un servidor MCP actúa como puente entre el agente y herramientas externas. Los dos servidores usados en este taller son:

- **[Servidor MCP de GitHub](https://github.com/github/github-mcp-server)**: gestiona repositorios, incidencias y solicitudes de cambios.
- **[Servidor MCP de Playwright](https://github.com/microsoft/playwright-mcp)**: automatiza navegadores mediante Playwright.

Hay otros servidores disponibles en el [registro MCP](https://github.com/mcp).

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Revisa su código fuente, verifica la organización responsable y considera las implicaciones de seguridad.

## Revisa la configuración MCP

El archivo `.vscode/mcp.json` configura los servidores disponibles en el espacio de trabajo.

1. Abre `.vscode/mcp.json`.
2. Deberías ver el servidor `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

Este servidor permite a Copilot leer el backlog de incidencias.

## Añade el servidor MCP de Playwright

Añade `playwright` junto a `github`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

Guarda el archivo. Playwright es un servidor local que VS Code inicia mediante `npx @playwright/mcp@latest`. La opción `--headless` ejecuta el navegador sin interfaz gráfica.

> [!NOTE]
> Tailspin Toys ya usa Playwright para las pruebas E2E. Si falta el navegador, pide a Copilot que ejecute `npx playwright install chromium`.

## Inicia y autoriza el servidor

VS Code inicia los servidores MCP a demanda. La primera vez que Copilot necesita uno, solicita confirmación.

1. En `.vscode/mcp.json`, selecciona **Start** encima de `playwright`.
2. Si se solicita confianza, revisa la configuración y autorízala.

## Prueba el filtrado

El servidor MCP de Playwright permite a Copilot abrir una página, navegar, aplicar filtros y comunicar el resultado.

Envía esta instrucción:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot abrirá el navegador, realizará los pasos y reportará el resultado. Compara el informe con los criterios de aceptación de la incidencia. Si algo falla, pide una corrección antes de abrir la solicitud.

> [!NOTE]
> La aplicación debe estar ejecutándose en `http://localhost:4321`. Si has detenido el servidor, inicia de nuevo `npm run dev`.

## Publica la rama y crea la solicitud de cambios

1. Abre el panel **Source Control** del Codespace.
2. Revisa los cambios de Copilot.
3. Prepara los cambios con el icono **+**.
4. Selecciona **Publish** para enviar la rama `filtering-vscode`.

## Crea la solicitud

1. Abre Copilot Chat y selecciona **New Chat**.
2. Confirma que **Agent** está seleccionado.
3. Pide:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Permite las acciones de GitHub cuando se soliciten.
5. Abre el enlace generado por Copilot y revisa la solicitud sin fusionarla todavía.

## Resumen y próximos pasos

En este ejercicio:

- has aprendido qué es MCP;
- has añadido Playwright MCP al espacio de trabajo;
- has probado el filtrado en un navegador;
- has publicado la rama y abierto una solicitud de cambios.

A continuación, [crearás un agente personalizado][next-lesson] para agilizar tareas como las revisiones de accesibilidad.

## Recursos

- [Qué es MCP y por qué está en todas partes][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]
- [Registro MCP de GitHub][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
