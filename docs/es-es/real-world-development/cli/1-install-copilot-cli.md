---
title: "Lección 1 - Instala GitHub Copilot CLI"
description: "Instala y autentica Copilot CLI en tu Codespace, familiarízate con el entorno y encuentra la incidencia de filtrado preparada."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] es un asistente de programación basado en agentes que se ejecuta en el terminal y permite explorar bases de código, generar código, ejecutar comandos e interactuar con herramientas externas. El primer paso es instalarlo.

En esta lección:

- instalarás GitHub Copilot CLI con npm;
- te autenticarás con tu cuenta de GitHub;
- confiarás en el repositorio del taller y probarás una conversación rápida;
- encontrarás la incidencia de filtrado mediante el servidor MCP integrado de GitHub.

## Escenario

Tu equipo empieza a usar agentes de IA para gestionar un backlog creciente. Copilot CLI lleva esa capacidad al terminal. Esta lección te deja instalado y autenticado para el resto del taller.

## Instala Copilot CLI

Puedes instalar Copilot CLI mediante [npm][install-cli], WinGet o Homebrew. Como GitHub Codespaces incluye Node.js, usarás npm.

1. Vuelve a tu Codespace y abre un terminal.
2. Comprueba que Node.js cumple la versión mínima:

   ```bash
   node --version
   ```

   Debe mostrar la versión 24 o superior.

3. Instala Copilot CLI de forma global:

   ```bash
   npm install -g @github/copilot
   ```

4. Comprueba la instalación:

   ```bash
   copilot --version
   ```

## Autentícate con GitHub

La primera vez que lo iniciamos, Copilot CLI solicitará autenticación con tu cuenta de GitHub.

1. Inicia Copilot CLI:

   ```bash
   copilot
   ```

2. Si se solicita, sigue las instrucciones del código de dispositivo.
3. Copilot mostrará:

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. Verifica que la ruta corresponde a Tailspin Toys y selecciona **Yes, and remember this folder for future sessions**.

> [!NOTE]
> En un Codespace es posible que ya estés autenticado mediante tu sesión de GitHub. Si Copilot CLI inicia sin pedir autenticación, puedes continuar.

## Familiarízate con el entorno

Los comandos del terminal se ejecutan directamente en el Codespace. Después de iniciar Copilot CLI, el lenguaje natural se envía al agente y los comandos de barra controlan la conversación.

1. Introduce `/model`, selecciona **Auto** con las teclas de dirección y pulsa <kbd>Enter</kbd> dos veces.
2. Introduce `/help` para ver los comandos disponibles y pulsa <kbd>Esc</kbd> para cerrar.
3. Haz una pregunta sencilla:

   ```plaintext
   What are the key files in this project?
   ```

4. Observa cómo Copilot explora el repositorio antes de responder.
5. Introduce `/mcp list` y confirma que el servidor MCP integrado de GitHub está disponible.
6. Pide a Copilot que encuentre la incidencia de filtrado:

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

7. Abre la URL y lee la incidencia.

> [!TIP]
> Una sesión normal de Copilot CLI trabaja en la rama actualmente activa en el terminal y no crea automáticamente un worktree. Crearás una rama de funcionalidad antes de cada cambio.

## Usa el acceso directo del taller

Copilot CLI normalmente pide permiso antes de usar herramientas fuera de sus permisos establecidos. En este taller puedes reiniciarlo con `--yolo`, una opción aprobada para el entorno aislado del Codespace.

> [!CAUTION]
> `--yolo` habilita permisos automáticos completos. Úsalo solo en un entorno aislado como un Codespace o una máquina virtual, nunca como configuración predeterminada.

Para este taller, `--enable-all-github-mcp-tools` activa las herramientas de lectura y escritura de GitHub MCP que se usan más adelante.

1. Sal de Copilot CLI con `/exit`.
2. Reinícialo desde la raíz del repositorio:

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. Haz otra pregunta breve sobre el proyecto y después sal con `/exit`.

Copilot guarda las conversaciones automáticamente. Más adelante usarás `copilot --resume` para volver a la conversación y a la rama de la funcionalidad.

## Resumen y próximos pasos

En esta lección:

- has instalado Copilot CLI con npm;
- te has autenticado con tu cuenta de GitHub;
- has comprobado el acceso al repositorio;
- has encontrado la incidencia de filtrado con el servidor MCP de GitHub.

A continuación, [iniciarás tu primer cambio][next-lesson] y harás que Copilot CLI muestre las valoraciones en las tarjetas de juegos.

## Recursos

- [Instalar GitHub Copilot CLI][install-cli]
- [Acerca de GitHub Copilot CLI][about-copilot-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
