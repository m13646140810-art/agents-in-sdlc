---
title: "Lección 10 - Repaso y próximos pasos"
description: "Repasa el flujo de Copilot CLI, las dos solicitudes de cambios, las personalizaciones reutilizables y los recursos adicionales."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has usado GitHub Copilot CLI durante un flujo continuo con Tailspin Toys:

- preparaste un Codespace, instalaste Copilot CLI, exploraste el proyecto y encontraste la incidencia de filtrado preparada;
- añadiste valoraciones por estrellas, revisaste el resultado en un navegador reenviado y fusionaste manualmente tu primera solicitud;
- partiste de la incidencia de filtrado, definiste el enfoque en el modo Plan, lo implementaste en Autopilot y lo revisaste en Interactive;
- guiaste al agente con instrucciones personalizadas y personalizaste `quality-checks` para ejecutar pruebas unitarias, lint y comprobaciones de tipos;
- añadiste Playwright MCP y lo usaste para explorar el filtrado en un navegador real;
- creaste y seleccionaste un agente personalizado de QA para evaluar requisitos, cobertura, resultados y evidencias;
- revisaste el cambio completo y autorizaste Agent Merge;
- exploraste comandos de barra para contexto, modelos, uso compartido y delegación opcional.

## Qué has enviado

El taller tiene dos hitos de solicitudes de cambios, cada uno en una rama propia creada desde `main` actualizado:

1. **Valoraciones por estrellas:** muestra `starRating` y un estado claro para juegos sin valoración.
2. **Filtrado y calidad:** implementa el filtrado, actualiza las instrucciones y aplícalas a la funcionalidad, personaliza el informe de `quality-checks`, crea un perfil QA e incluye las pruebas.

Desde la planificación hasta la apertura de la solicitud de filtrado usaste la misma conversación y rama. El trabajo se reunió en una solicitud para simplificar el taller.

## Distintas formas de verificar

Comprobaste el código mediante pruebas automatizadas, inspección manual del navegador y exploración del navegador con MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos, y presentó los resultados en el formato nuevo. QA reunió esos resultados con la revisión de requisitos y cobertura antes de abrir la solicitud.

Las pruebas deben cubrir vacíos reales; una ejecución de QA que no necesita nuevas pruebas puede ser correcta. Revisa el código y las evidencias antes de autorizar una fusión, y actualiza las evidencias afectadas después de realizar cambios.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo. En este taller actualizaste instrucciones, personalizaste una habilidad, creaste un perfil QA y configuraste MCP. Puedes reutilizar estas personalizaciones y ajustarlas a las necesidades del equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen perfiles especializados y MCP conecta herramientas externas.

Haz coincidir el **modo y el modelo** con la tarea:

- usa **Plan** para acordar un enfoque;
- usa **Interactive** para mantenerte en el proceso de cambios pequeños o mediados;
- usa **Autopilot** para tareas acotadas y bien definidas;
- elige un modelo rápido para modificaciones rutinarias y uno más capaz para trabajo complejo.

El contexto sigue siendo tan importante como la infraestructura. Explicar qué quieres construir, por qué y cómo cambia significativamente el resultado.

## Más por explorar

El taller cubre el flujo principal. Estas funciones de la CLI merecen una prueba:

- `/review` para pedir al agente de revisión que analice cambios;
- `/rubber-duck` para conversar sobre un problema y obtener otra perspectiva;
- `/fleet` para coordinar subtareas independientes en paralelo;
- `/worktree` para aislar una tarea separada;
- `/delegate` para enviar una tarea a Copilot cloud agent.

## Próximos pasos

La mejor forma de mejorar con una herramienta es seguir utilizándola. Úsala en código de producción, proyectos personales o aquella pequeña aplicación que llevas años aplazando. Comparte los aprendizajes con tu equipo y aprende de sus experiencias. Como siempre, consulta la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, consulta el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente de la nube][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
