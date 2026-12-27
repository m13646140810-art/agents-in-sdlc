---
title: "Lección 8 - Crea y fusiona la solicitud de cambios"
description: "Revisa conjuntamente el filtrado, las instrucciones, la habilidad, el perfil QA y las pruebas; después, crea la solicitud y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones y la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Ha llegado el momento de revisarlos juntos y abrir una solicitud de cambios. Ya fusionaste personalmente la solicitud de las valoraciones por estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la funcionalidad, las instrucciones, la habilidad y el agente QA en varias solicitudes de cambios. Para simplificar el taller, todo el flujo de filtrado y calidad se mantiene en una conversación y una rama.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de fusión;
- inspeccionarás el cambio completo y sus evidencias de verificación;
- crearás la solicitud de cambios del filtrado;
- activarás Agent Merge solo después de la revisión y confirmarás la fusión.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo necesario para integrar una solicitud de cambios. Cuando lo activas, Copilot puede corregir comprobaciones fallidas de integración continua (CI), responder a comentarios de revisión y realizar un rebase, y después habilitar la fusión automática si el repositorio lo permite.

Hasta ahora habías seleccionado tú **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y confirma que está listo antes de activarlo.

## Usa Agent Merge para gestionar la solicitud

1. Vuelve a tu Codespace.
2. Introduce `/agent` para abrir el selector de agentes.
3. Selecciona **Default** y pulsa <kbd>Enter</kbd>.
4. Crea una solicitud nueva con `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot seguirá el proceso de integración continua. Cuando todo funcione, realizará la fusión.
7. Comprueba que aparece un mensaje similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita aprobaciones obligatorias, protecciones de rama, colas de fusión, configuración del repositorio ni permisos ausentes. Si queda bloqueado, lee la causa indicada y completa manualmente la fusión revisada cuando el repositorio lo permita.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo: creación de código, pruebas, verificación y solicitud de cambios. En esta lección:

- has aprendido qué es Agent Merge;
- has inspeccionado el cambio completo y las evidencias;
- has creado la solicitud de cambios del filtrado;
- has activado Agent Merge solo después de revisar el trabajo.

A continuación, [explorarás otros comandos de barra útiles][next-lesson] para contexto, modelos, uso compartido y delegación opcional.

## Recursos

- [Gestionar solicitudes de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
