---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora los comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente trabajo al agente de la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como ocurre con otras herramientas de terminal, GitHub Copilot CLI incluye varios comandos de barra para interactuar con él. Estos comandos muestran funcionalidades avanzadas, información interna y opciones de configuración. Ya has usado comandos como `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. En esta lección explorarás otros útiles.

En esta lección:

- usarás `/context` y `/compact` para ver cómo Copilot gestiona el contexto de la conversación;
- usarás `/model` para consultar los modelos disponibles;
- aprenderás cómo `/share` puede exportar o compartir una sesión;
- explorarás opciones de trabajo en paralelo, worktrees y delegación al agente de la nube.

## Escenario

Ya has completado el flujo principal de la CLI. Ahora revisarás algunas capacidades adicionales: gestión del contexto, selección de modelos, uso compartido de sesiones y delegación opcional a [Copilot cloud agent][about-cloud-agent].

## Explora el contexto de Copilot CLI

Cuando trabajas con tareas grandes o complejas, puedes alcanzar el límite máximo de contexto del modelo. Copilot CLI compacta automáticamente la conversación cuando es necesario, y tú también puedes inspeccionarla o compactarla con comandos de barra.

1. Vuelve a tu Codespace y abre Copilot CLI desde la raíz del repositorio si aún no está abierto.
2. Introduce:

   ```plaintext
   /context
   ```

3. Observa el modelo, el uso actual de tokens y cómo se divide el contexto entre instrucciones del sistema, herramientas, mensajes y espacio libre.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Introduce `/context` de nuevo y compara el resultado. Puede haber pocos cambios si la conversación ya era breve.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto a medida que se llena la ventana. Usa `/compact` cuando quieras elegir el momento. Usa `/clear` o `/new` al cambiar a una tarea distinta y quieras una conversación nueva.

## Elige tu modelo

Los distintos modelos tienen fortalezas diferentes y cada desarrollador puede tener preferencias distintas. Copilot CLI permite listar y seleccionar el modelo que quieres usar.

1. Introduce:

   ```plaintext
   /model
   ```

2. Explora los modelos disponibles y la información de uso.
3. Conserva el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Comparte una sesión

Trabajar en equipo y compartir aprendizajes ayuda a todas las personas a mejorar su uso de las herramientas de IA. El comando `/share` puede exportar una sesión a un archivo Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share` disponibles en tu versión instalada.
2. Si quieres compartir esta sesión, elige el destino que se ajuste a tus necesidades, por ejemplo `/share file` para exportar Markdown localmente.
3. Revisa el contenido exportado antes de enviarlo o publicarlo. Las exportaciones de sesiones pueden incluir instrucciones, respuestas y detalles del proyecto.

Publicar un enlace o gist es opcional. No publiques contenido del repositorio ni de la conversación que tu equipo no haya previsto compartir.

## Opcional: amplía el trabajo o delega

El taller principal está completo. Copilot CLI también proporciona comandos para tareas mayores:

- `/fleet` puede dividir subtareas independientes entre subagentes y ejecutarlas en paralelo.
- `/worktree` puede crear un worktree de Git aislado para una tarea independiente.
- `/delegate` puede enviar una tarea a Copilot cloud agent, que trabaja de forma asincrónica y puede abrir una solicitud de cambios.

Estos comandos son opcionales, porque pueden crear worktrees adicionales o trabajo remoto. Empieza con una tarea nueva y bien definida antes de probarlos y revisa el resultado mediante tu flujo de trabajo habitual. Si quieres profundizar en el trabajo asincrónico con agentes, continúa con el [taller sobre el agente de la nube][cloud-workshop].

## Resumen y próximos pasos

Usar comandos de barra en Copilot CLI permite configurarlo, compartir sesiones y conocer qué ocurre internamente. En esta lección:

- has usado `/context` y `/compact` para explorar cómo Copilot gestiona el contexto;
- has usado `/model` para consultar los modelos disponibles;
- has aprendido cómo `/share` puede exportar o compartir una sesión;
- has explorado opciones de trabajo en paralelo, worktrees y delegación al agente de la nube.

Hay más comandos de barra disponibles para seguir explorando Copilot CLI. [Revisa lo aprendido][next-lesson] y los próximos pasos para continuar aprendiendo.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Acerca de Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
