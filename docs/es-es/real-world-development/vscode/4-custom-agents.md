---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Qué son los agentes personalizados

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes de IA especializados para tareas o ámbitos concretos del desarrollo. Se definen mediante archivos Markdown en la carpeta `.github/agents` del proyecto o de forma global en `~/.copilot/agents`. Cada archivo contiene frontmatter YAML con al menos `name` y `description`, seguido de las instrucciones que guían al agente.

Los agentes personalizados permiten codificar los conocimientos del equipo en asistentes reutilizables. Por ejemplo, un agente de accesibilidad puede aplicar las directrices [WCAG][wcag], un agente de seguridad puede seguir prácticas de codificación segura y un agente de pruebas puede mantener patrones consistentes.

### Agentes personalizados frente a habilidades de agente

Los agentes personalizados y las [habilidades de agente][agent-skills-concept] tienen puntos en común. Ambos se definen principalmente con archivos Markdown. La diferencia práctica es que un **agente personalizado** es el trabajador y las **habilidades** son herramientas que puede usar.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Prueba e itera para encontrar el enfoque que mejor se adapte al entorno y al escenario.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

En este ejercicio:

- revisarás un agente personalizado de accesibilidad existente;
- usarás ese agente en Copilot Chat para implementar un modo de alto contraste.

## Escenario

Tailspin Toys quiere que su plataforma de financiación colectiva sea accesible para todas las personas. Los comentarios recientes indican que algunas personas encuentran difícil leer el tema oscuro actual debido al contraste insuficiente. El equipo de diseño ha solicitado un modo de alto contraste que se pueda activar y desactivar.

## Revisa el agente personalizado de accesibilidad

1. Vuelve a tu Codespace y crea una rama nueva a partir de `main`:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abre `.github/agents/accessibility.md`.
3. Observa el frontmatter YAML con `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios para los agentes personalizados.

4. Revisa las responsabilidades principales, las buenas prácticas de accesibilidad, los ejemplos de HTML, CSS y JavaScript y los errores habituales.

## Usa el agente personalizado en Copilot Chat

VS Code muestra los agentes personalizados definidos en `.github/agents` en el selector de agentes de Copilot Chat.

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de comenzar, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia.

1. Selecciona **Agent** en el selector de modo del panel de Chat.
2. Selecciona el menú de agentes situado bajo el cuadro de entrada.
3. Selecciona **Accessibility agent**.
4. Envía la siguiente instrucción:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Revisa los cambios que Copilot propone y aplica a los archivos del proyecto.
6. Observa el indicador **Files changed** para revisar el conjunto de archivos modificados.

> [!NOTE]
> El proceso puede tardar varios minutos. Copilot puede modificar componentes Astro, estilos y pruebas relacionadas.

Revisarás y dirigirás este trabajo en el siguiente ejercicio.

## Resumen y próximos pasos

Este ejercicio ha presentado los agentes personalizados de GitHub Copilot. Estos asistentes permiten codificar los conocimientos del equipo en instrucciones reutilizables.

Has aprendido:

- cómo se definen los agentes personalizados;
- cómo usarlos en el modo agente de Copilot Chat.

A continuación, [supervisarás y dirigirás el trabajo del agente][next-lesson], revisarás los cambios y añadirás un modo claro a la misma sesión.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Creación de agentes personalizados en tu IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]
- [Agentes personalizados en awesome-copilot][awesome-copilot-agents]

---

| [← Lección anterior: Pruebas con el servidor Playwright MCP][previous-lesson] | [Siguiente lección: Supervisión y gestión de agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
