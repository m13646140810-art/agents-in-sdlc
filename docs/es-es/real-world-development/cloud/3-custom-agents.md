---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Qué son los agentes personalizados

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes de IA especializados para tareas o ámbitos concretos del flujo de desarrollo. Si defines agentes mediante archivos Markdown en la carpeta `.github/agents` del repositorio, puedes proporcionar a Copilot instrucciones centradas, buenas prácticas, patrones de código y conocimientos específicos del dominio que guían mejor su trabajo. Los equipos pueden convertir su experiencia en agentes reutilizables: un agente de accesibilidad que aplica las directrices [WCAG][wcag], un agente de seguridad que sigue prácticas de codificación segura o un agente de pruebas que mantiene patrones consistentes.

Los agentes personalizados se definen con archivos Markdown en `.github/agents` del proyecto o de forma global en `~/.copilot/agents`. Cada archivo tiene frontmatter YAML con al menos los campos `name` y `description`, seguido de una instrucción Markdown que define el comportamiento, la experiencia y las indicaciones del agente.

### Agentes personalizados frente a habilidades de agente

Los agentes personalizados y las [habilidades de agente][agent-skills-concept] tienen cierta superposición. Ambos se definen principalmente con archivos Markdown y indican a una IA cómo realizar operaciones. La forma más clara de distinguirlos es que un **agente personalizado** es el trabajador y las **habilidades** son las herramientas.

Los agentes personalizados tienen su propia ventana de contexto y pueden orquestar habilidades, e incluso otros agentes, mientras realizan el trabajo. En este laboratorio, el agente personalizado de accesibilidad revisa y actualiza el sitio según las directrices de accesibilidad.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Como ocurre con otros aspectos de la IA, prueba e itera para encontrar lo que funciona mejor en tus entornos y escenarios.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

En este ejercicio trabajarás con agentes personalizados para:

- comprender cómo se definen;
- asignar una tarea a un agente personalizado.

## Escenario

Tailspin Toys está comprometida con que su plataforma de financiación colectiva sea accesible para todas las personas, independientemente de su capacidad visual o preferencias. Los comentarios recientes indican que algunas personas encuentran difícil leer el tema oscuro actual por el contraste insuficiente entre el texto y el fondo. Para abordar este problema, el equipo de diseño ha solicitado un modo de alto contraste que las personas puedan activar y desactivar.

Como la accesibilidad es fundamental, quieres asegurarte de que la implementación llegue lo antes posible. Utilizarás un agente personalizado para generar la funcionalidad.

## Revisa el agente personalizado de accesibilidad

Ya existe un agente personalizado de accesibilidad preparado para este ejercicio. Revisa su contenido para entender cómo guiará a Copilot.

1. Vuelve a tu Codespace y abre `.github/agents/accessibility.md`.
2. Observa el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios para los agentes personalizados.

3. Revisa las secciones siguientes:
   - responsabilidades principales al generar código para un sitio accesible;
   - buenas prácticas de accesibilidad;
   - ejemplos de código HTML, CSS y JavaScript;
   - una lista de errores y problemas habituales.

## Crea y asigna una incidencia

Mission control es el lugar central para trabajar con todos los agentes del entorno. Puedes asignar tareas a Copilot cloud agent, supervisarlas y redirigirlas o proporcionar indicaciones adicionales.

1. Vuelve a tu repositorio.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** y después **Blank issue**.
4. Establece el título como `Add high contrast mode to website`.
5. Establece la descripción como:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

6. Selecciona **Create**.
7. En la parte derecha, selecciona **Assign to Copilot**.
8. Selecciona **Accessibility agent** en la lista de agentes personalizados.

   ![Captura de pantalla de la asignación del agente de la nube con el agente personalizado y la opción Accessibility resaltados](../../../_images/ex5-select-custom-agent.png)

9. Selecciona **Assign**. Copilot comenzará a trabajar en segundo plano.

## Resumen y próximos pasos

Este ejercicio ha presentado los [agentes personalizados][custom-agents] de GitHub Copilot, asistentes especializados adaptados a tareas y ámbitos concretos. Con ellos puedes convertir los conocimientos y estándares de tu equipo en agentes reutilizables que orienten a Copilot.

Has aprendido:

- cómo se definen los agentes personalizados;
- cómo asignarles una tarea.

Mientras Copilot trabaja en el modo de alto contraste, puedes pasar a [supervisar y dirigir la sesión del agente][next-lesson] desde Mission control.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Preparación para usar agentes personalizados en tu organización][org-custom-agents]
- [Preparación para usar agentes personalizados en tu empresa][enterprise-custom-agents]

---

| [← Lección anterior: GitHub Copilot cloud agent][previous-lesson] | [Siguiente lección: Supervisión y gestión de agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
