---
title: "Ejercicio 5: Iteración sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Ejercicio anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisión del trabajo

A lo largo de este laboratorio has trabajado con GitHub Copilot en varias tareas centradas en mejorar la experiencia de usuario y añadir funcionalidad. Has pedido a Copilot que añada documentación al código, cree una sección de juegos relacionados y implemente funciones de accesibilidad con modos de alto contraste y claro. Ahora explorarás los cambios de código y, si es necesario, proporcionarás comentarios a Copilot para mejorar su trabajo.

### Escenario

Los fundamentos del diseño de software y de DevOps no cambian con la incorporación de la IA generativa. Debes revisar siempre el código generado y seguir el proceso habitual de DevOps. Con esa idea, revisa las propuestas de GitHub Copilot para la documentación, los juegos relacionados y las funciones de accesibilidad antes de habilitar la revisión del resto del equipo.

## Seguridad y GitHub Copilot cloud agent

Como Copilot cloud agent realiza las tareas de forma asincrónica y sin supervisión, existen restricciones de seguridad para mantener el entorno protegido:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura únicamente a la rama que usará para el código.
- El agente de la nube se ejecuta dentro de GitHub Actions y crea un entorno efímero separado.
- Los flujos de trabajo de GitHub Actions requieren la aprobación de una persona antes de ejecutarse.
- [El acceso a recursos externos está limitado de forma predeterminada][agent-firewall], incluidos los servidores MCP.

## Revisa la documentación generada

Empieza por explorar la primera solicitud de cambios generada por GitHub Copilot cloud agent para añadir documentación al código. Usa la interfaz habitual de solicitudes de cambios en GitHub.com.

> [!NOTE]
> Cuando explores la solicitud de cambios puede aparecer una advertencia de que GitHub Copilot está bloqueado por un firewall. Esto es lo esperado: Copilot tiene acceso limitado a recursos externos de forma predeterminada, incluidas las llamadas a servidores MCP externos. Si lo deseas, puedes [personalizar o desactivar el firewall][agent-firewall].

1. Vuelve a tu repositorio en github.com.
2. Selecciona **Pull Requests** y abre la solicitud titulada como **Add missing documentation** o un nombre similar.
3. Si Copilot sigue trabajando, puede aparecer el indicador **[WIP]**; espera a que termine.
4. Cuando esté lista, selecciona **Files changed** y revisa los cambios.

   ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Revisa el código nuevo, incluidos los comentarios TSDoc y otra documentación. Los cambios exactos pueden variar.
6. Busca comentarios TSDoc, convenciones de TypeScript y encabezados de archivo procedentes de los archivos de instrucciones personalizados.
7. Si todo es correcto, vuelve a la pestaña **Conversation** y aprueba los flujos de trabajo que estén pendientes con **Approve and run workflows**.

   ![Aprobación de flujos de trabajo](../../../_images/shared-approve-workflows.png)

## Solicita cambios a GitHub Copilot

Trabajar con Copilot en una solicitud de cambios es bidireccional. Puedes mencionar a Copilot en un comentario, como a cualquier miembro del equipo, o añadir comentarios en línea al código. Copilot iniciará otra sesión para atenderlos.

Algunas ideas de cambios:

- añade encabezados a cada archivo con una breve descripción;
- añade comentarios TSDoc a los archivos TypeScript y Astro;
- crea un README que describa la estructura de la aplicación Astro.

1. Añade un comentario con la solicitud de cambio y menciona **@copilot**.
2. Selecciona **View Session** para observar cómo Copilot realiza las modificaciones.
3. Vuelve a la solicitud de cambios con **Back to pull request**.
4. Revisa los nuevos cambios en **Files changed**.

Continúa iterando hasta que estés satisfecho. Después puedes marcar la solicitud como lista y fusionarla en la rama principal.

![Conversión de una solicitud en lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisa la funcionalidad de juegos relacionados

Vuelve a la solicitud de cambios que Copilot creó para mostrar juegos relacionados en la página de detalles del juego.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona **Pull Requests** y abre la solicitud con un título similar a **Show related games on the game details page**.
3. Selecciona **Files changed** y revisa el código generado.
4. Revisa los cambios y, si todo es correcto, vuelve a **Conversation**.
5. Si quedan flujos de trabajo pendientes, selecciona **Approve and run workflows**.

## Revisa las funciones de accesibilidad

Revisa por último las funciones de accesibilidad implementadas mediante el agente personalizado. La solicitud debe incluir el modo de alto contraste asignado en el ejercicio 3 y el modo claro solicitado en el ejercicio 4.

1. Vuelve a tu repositorio y abre la solicitud titulada de forma similar a **Add high contrast mode to website**.
2. Selecciona **Files changed** y revisa la implementación.
3. Comprueba:
   - los componentes de alternancia;
   - el uso de almacenamiento local;
   - los cambios CSS de alto contraste y modo claro;
   - los atributos de accesibilidad, como etiquetas ARIA y navegación por teclado;
   - el código JavaScript/TypeScript que gestiona el cambio de modo.
4. Si todo es correcto, vuelve a **Conversation** y aprueba los flujos de trabajo pendientes.

## Ejercicio opcional: sigue delegando

El agente de la nube funciona mejor cuando puede asumir elementos reales del backlog y liberarte para otras tareas:

- crea un formulario de interés de patrocinadores;
- añade paginación a la lista de juegos;
- añade validación de entradas y gestión de errores a las funciones de acceso a datos.

## Resumen

Has completado el recorrido del agente de la nube. A lo largo de las lecciones:

- has inspeccionado los archivos de instrucciones personalizadas;
- has asignado incidencias al agente de la nube y has observado su entorno, planificación y ejecución;
- has creado y usado un agente personalizado para mejorar la accesibilidad;
- has usado la página de agentes como Mission control;
- has revisado y iterado sobre las solicitudes de cambios.

## Revisión y próximos pasos

Si quieres seguir explorando, los otros recorridos complementan lo practicado aquí:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: usa el modo agente de Copilot Chat y MCP desde el IDE.
- 💻 **[Recorrido de CLI](../../cli/)**: entrega cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades, agentes QA, Playwright MCP y delegación a la nube.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignación de incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas del flujo de configuración del agente de la nube][cloud-agent-best-practices]
- [Configuración del firewall del agente de la nube][agent-firewall]

---

| [← Ejercicio anterior: Gestión de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
