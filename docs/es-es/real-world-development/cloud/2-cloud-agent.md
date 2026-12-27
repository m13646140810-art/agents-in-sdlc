---
title: "Ejercicio 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Hay pocas organizaciones que no tengan deuda técnica. Puede tratarse de problemas de seguridad sin resolver, código heredado que requiere actualizaciones o solicitudes de funcionalidades que llevan tiempo pendientes en el backlog por falta de tiempo. GitHub Copilot cloud agent está diseñado para actualizar código y añadir funcionalidad de forma autónoma. Cuando termina, crea una solicitud de cambios en borrador para que una persona la revise.

Trabajarás con el agente de la nube en estos temas:

- personalizar el entorno para generar código;
- garantizar que las operaciones se realizan de forma segura;
- comprender la importancia de definir bien el alcance de las incidencias;
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys quiere abordar parte de su deuda técnica. Los contratistas que crearon la primera versión dejaron la documentación incompleta y, como primer paso, quieren añadir comentarios TSDoc a todas las funciones exportadas.

El equipo de diseño también quiere mejorar el descubrimiento de juegos. Cada página de detalles debería mostrar juegos relacionados de la misma categoría, aunque todavía no necesitan una implementación pulida: solo quieren algo utilizable para probar la experiencia.

Estos ejemplos son tareas que pueden aplazarse con facilidad y resultan adecuadas para asignarlas al agente de la nube de Copilot.

## Presentación de GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, igual que una persona desarrolladora. Puede hacerlo mediante [la asignación de una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Cuando la asignas, Copilot crea una solicitud de cambios en borrador, prepara un entorno y empieza a trabajar. Puedes consultar la sesión mientras está en curso o después de completarla.

## Importancia de las instrucciones bien definidas

GitHub Copilot no sustituye el razonamiento necesario para una tarea. Incluso las operaciones sencillas pueden ganar complejidad al revisar sus detalles. Consulta las [buenas prácticas para definir tareas del agente de la nube][cloud-agent-best-practices] y trátalo como a una pareja de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque.

## Instrucciones personalizadas del repositorio

Los ejercicios anteriores presentaron las instrucciones personalizadas y cómo orientan a Copilot. Antes de asignar trabajo al agente de la nube, consulta los archivos de instrucciones incluidos en el repositorio para anticipar su efecto.

Abre los siguientes archivos desde la interfaz web de GitHub o desde tu Codespace:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que define el ámbito `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation`, revisa la solicitud de cambios resultante para comprobar los comentarios TSDoc, las convenciones de TypeScript y los encabezados de archivo.

## Configuración del entorno de desarrollo

Crear código requiere un entorno específico y scripts de preparación. GitHub Copilot cloud agent utiliza [GitHub Actions][github-actions] para preparar el entorno antes de trabajar. Puedes personalizarlo mediante el flujo `.github/workflows/copilot-setup-steps.yml`.

Este flujo ya está configurado en el laboratorio y proporciona Node.js, las dependencias del proyecto, los navegadores de Playwright y una base de datos SQLite migrada y poblada:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

El flujo contiene el trabajo anterior en GitHub Actions. El desencadenador `workflow_dispatch` permite ejecutarlo manualmente desde la pestaña **Actions**.

## Añade documentación

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Issues** y después **New issue**.
3. Selecciona **Blank issue**.
4. Establece el título como `Code lacks documentation`.
5. Establece la descripción como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Crea la incidencia.
7. En la parte derecha, selecciona **Assign to Copilot**.

   ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

8. Selecciona **Assign**.
9. Abre la solicitud de cambios generada y revisa su progreso.
10. Cuando aparezca **View session**, abre la sesión y observa cómo Copilot explora el repositorio y crea el plan y el código.

> [!NOTE]
> La sesión y el resultado pueden tardar varios minutos. Copilot prepara el entorno, analiza el proyecto y determina cómo abordar el problema.

## Añade una sección de juegos relacionados

1. Vuelve a tu repositorio y crea otra incidencia.
2. Selecciona **Blank issue**.
3. Establece el título como `Show related games on the game details page`.
4. Establece la descripción como:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

5. Crea la incidencia y selecciónala con **Assign to Copilot**.

Después podrás revisar el trabajo cuando Copilot complete la solicitud de cambios.

## Resumen y próximos pasos

Este ejercicio ha presentado [GitHub Copilot cloud agent][copilot-agents]. Puedes asignarle incidencias para realizar trabajo de forma asincrónica, abordar deuda técnica, crear funciones o migrar código entre frameworks.

Has trabajado estos conceptos:

- personalización del entorno para generar código;
- seguridad de las operaciones;
- definición clara del alcance;
- asignación de incidencias a Copilot.

Ahora puedes pasar a crear y usar [agentes personalizados][next-lesson].

## Recursos

- [Acerca de GitHub Copilot cloud agent][copilot-agents]
- [Asignación de incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas del flujo de configuración del agente de la nube][cloud-agent-best-practices]

| [Siguiente ejercicio: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
