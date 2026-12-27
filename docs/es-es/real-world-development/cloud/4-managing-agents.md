---
title: "Ejercicio 4 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los ejercicios anteriores pediste al agente de la nube de Copilot que asumiera varias tareas centradas en mejorar la experiencia de usuario y añadir funcionalidades. Aunque el agente está diseñado para operar de forma asincrónica y autónoma, supervisar esas tareas sigue siendo importante.

Dispones de varias herramientas para gestionar las tareas asignadas al agente de la nube, incluida [la página de agentes][agents-page] de GitHub.com. Desde este Mission control puedes ver todas las tareas de agentes con solicitudes de cambios abiertas, explorar las operaciones realizadas y dirigir una sesión en curso.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente de la nube;
- dirigirás una sesión activa para solicitar una funcionalidad adicional.

## Escenario

Después de pedir al agente que creara un modo de alto contraste, el equipo decidió que también sería útil añadir un modo claro. Como ya se estaban modificando los estilos y la funcionalidad de alternancia, parece lógico incluir ambos modos. Quieres dirigir el trabajo del agente para que añada también el modo claro.

## Revisa las tareas del agente de la nube de Copilot

1. Vuelve a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas del panel principal y del panel izquierdo. Deberías ver las tareas que has asignado:
   - actualizar la documentación;
   - generar API para modificar juegos;
   - añadir un modo de alto contraste al sitio.
3. Selecciona una tarea en ejecución y revisa las operaciones realizadas por Copilot. Pueden incluir:
   - extraer el código del repositorio;
   - crear el entorno;
   - configurar servidores MCP;
   - ejecutar los pasos necesarios para completar la tarea.

> [!NOTE]
> Los pasos exactos varían según el estado del trabajo de Copilot y el enfoque que haya utilizado.

4. También observa el panel de la solicitud de cambios que aparece a la derecha. Permite ver la solicitud y los archivos modificados para una supervisión adicional.

## Dirige al agente de la nube

Ahora que has visto las tareas activas, pide a Copilot que incluya el conmutador de modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con el modo de alto contraste. El título exacto variará según el nombre que haya usado Copilot y el estado actual del trabajo.

   ![Sesión de accesibilidad en Mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos hasta que indique que ha terminado la configuración y ha empezado a trabajar.
3. En el cuadro de diálogo **Steer active session while Copilot is working**, añade la siguiente instrucción:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de pantalla de la tarea del agente de la nube con el cuadro de dirección resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar la instrucción.
5. Observa cómo Copilot reconoce la instrucción y la incorpora a su flujo de trabajo.

## Deja que Copilot termine el trabajo

Al igual que antes, Copilot continuará trabajando en la tarea actualizada e incorporará la nueva solicitud al flujo después del paso que estaba realizando cuando enviaste el mensaje.

## Resumen y próximos pasos

Este ejercicio ha presentado la página de agentes de Copilot, el centro desde el que supervisas y diriges las tareas del agente de la nube de GitHub Copilot. Con este Mission control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado y redirigir sesiones en curso.

Has aprendido a:

- explorar Mission control y la página de agentes;
- redirigir una sesión activa para solicitar una funcionalidad adicional.

Cuando Copilot termine las funciones de accesibilidad, podrás [iterar sobre las solicitudes de cambios que haya creado][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Ejercicio anterior: Agentes personalizados][previous-lesson] | [Siguiente ejercicio: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
