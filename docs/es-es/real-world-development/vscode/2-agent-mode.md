---
title: "Ejercicio 2 - Añadir funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Una actualización pequeña puede exigir modificar varios archivos y ejecutar pruebas. El modo agente de Copilot actúa de forma más autónoma en el IDE: explora la estructura del proyecto, realiza cambios coordinados, ejecuta tareas como las pruebas y corrige errores detectados.

> [!NOTE]
> El modo agente trabaja dentro del IDE y permite ciclos rápidos de revisión e interacción. Cloud agent trabaja de forma asincrónica como miembro del equipo mediante incidencias y solicitudes de cambios.

En este ejercicio aprenderás cómo:

- Copilot Agent Mode explora el proyecto, identifica archivos relevantes y realiza cambios coordinados;
- implementa funciones nuevas en la interfaz y la capa de datos;
- revisar cambios y pruebas antes de fusionarlos.

## Escenario

La lista de juegos crece y los usuarios necesitan filtrar por categoría y editor. Ya añadiste el helper de editores en el ejercicio anterior. Ahora completarás la capa de datos, la interfaz y las pruebas con Agent Mode.

## Ejecuta el sitio

El sitio de Tailspin Toys es una aplicación Astro única. Obtiene datos de una base SQLite local mediante Drizzle ORM. Los helpers reutilizables están en `src/lib/` y la interactividad utiliza scripts Astro con APIs DOM estándar.

1. Vuelve al Codespace. Deberías estar de nuevo en `main`.
2. Crea una rama nueva:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicia el sitio:

   ```bash
   npm run dev
   ```

4. Mantén pulsada <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona `http://localhost:4321` en el terminal.

> [!NOTE]
> En un Codespace, el enlace local puede redirigir a una URL privada del Codespace, como `https://<nombre>-4321.app.github.dev/`.

## Revisa el backlog

> [!TIP]
> **Abre Copilot Chat**
>
> Selecciona **New Chat** para iniciar una conversación limpia.

1. Selecciona **Agent** en el selector de Copilot Chat.
2. Selecciona un modelo disponible, por ejemplo **Claude Sonnet 4.5**.

> [!CAUTION]
> Las sugerencias pueden variar entre ejecuciones, porque los modelos de IA son probabilísticos.

3. Pide el backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** y revisa los resultados. Copilot puede priorizar las incidencias según su utilidad.

## Revisa las instrucciones

Antes de generar código, abre `.github/instructions/ui.instructions.md`. Revisa la arquitectura, los principios de componentes, la comprobación, la accesibilidad y los enlaces a instrucciones de Astro, Tailwind CSS y Drizzle.

Las rutas dentro de un archivo de instrucciones son relativas a su ubicación, lo que permite reutilizar pautas y dividir conjuntos complejos.

## Implementa el filtrado

Necesitarás al menos tres cambios:

- actualizar la lógica de filtrado en `src/lib/`;
- añadir o actualizar pruebas;
- modificar la página de juegos para añadir la interfaz de filtrado.

1. En Copilot Chat, selecciona **Add Context** y después **Instructions** y **ui**.
2. Confirma que el modo **Agent** y el modelo siguen seleccionados.
3. Envía:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

4. Observa cómo Copilot identifica los helpers de datos, la interfaz y las pruebas.
5. Si se solicita, selecciona **Continue** para ejecutar las pruebas.
6. Copilot puede iterar entre código y pruebas hasta corregir los fallos.
7. Revisa el código generado y confirma que no tiene problemas.
8. Vuelve al navegador y prueba el filtrado.
9. Cuando todo funcione, selecciona **Keep** en Copilot Chat.

> [!CAUTION]
> Siempre debes revisar el código generado por Copilot o cualquier herramienta de IA.

## Resumen y próximos pasos

Has usado el modo agente de Copilot para añadir una funcionalidad a Tailspin Toys:

- Copilot ha identificado y actualizado archivos coordinadamente;
- ha implementado cambios en la interfaz y la capa de datos;
- has revisado los cambios y las pruebas.

A continuación, [probarás la funcionalidad con el servidor MCP de Playwright][next-lesson] y abrirás una solicitud de cambios.

### Exploración opcional: paginación

Como la lista de juegos puede crecer, puedes pedir a Copilot que implemente paginación. Decide si el usuario podrá seleccionar el tamaño de página o si será fijo y proporciona instrucciones claras.

## Recursos

- [Modos Ask, Edit y Agent: cuándo usar cada uno][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
