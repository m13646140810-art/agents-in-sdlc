---
title: "Ejercicio 5 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Ejercicio anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando activas el modo agente de GitHub Copilot, explora el código, propone cambios, modifica archivos y ejecuta comandos de forma autónoma. Como el trabajo sucede en tu equipo en tiempo real, Copilot Chat en VS Code muestra cada llamada a herramientas y cada modificación de archivo. Puedes revisar cada diff en línea, aceptar o rechazar cambios y dirigir la conversación con nuevas instrucciones.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad en tiempo real;
- revisarás y aceptarás las modificaciones propuestas;
- dirigirás el agente para añadir un modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad utilizado en el [ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño solicita también un conmutador de modo claro para quienes prefieran un tema menos oscuro. En lugar de iniciar una conversación nueva, ampliarás la sesión existente.

## Supervisa el progreso de Copilot

La vista de Copilot Chat muestra cada paso del agente: archivos explorados, comandos ejecutados y modificaciones propuestas.

1. Vuelve al panel de Copilot Chat del ejercicio 4.
2. Mientras el agente trabaja, revisa las llamadas a herramientas, lecturas de archivos, modificaciones y comandos del terminal.
3. Cuando se proponga una modificación, aparecerá un diff en línea:
   - selecciona **Keep** para aceptar el cambio;
   - selecciona **Undo** para revertirlo y pedir otro intento.
4. También puedes abrir el indicador **Files changed** para ver el conjunto completo de archivos modificados.

> [!NOTE]
> Si una llamada a una herramienta solicita permiso, por ejemplo para ejecutar un comando, el agente mostrará una petición **Allow**. Aprueba solo los comandos con los que te sientas cómodo.

5. Espera a que el agente termine el modo de alto contraste y resume sus cambios.

## Dirige al agente para añadir el modo claro

Ahora ampliarás la misma conversación para añadir el modo claro.

1. En el cuadro de entrada de Copilot Chat, envía:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. Revisa cada modificación nueva y usa **Keep** o **Undo** según corresponda.
3. Si el agente propone una dirección que no deseas, pulsa el botón **Stop** y envía una instrucción aclaratoria.

> [!TIP]
> Dirigir una sesión activa suele ser más rápido que empezar de cero. Usa nuevas instrucciones para simplificar estilos, corregir el enfoque o ampliar el alcance.

## Revisa los archivos modificados

Antes de confirmar el trabajo, haz una revisión rápida de los archivos modificados.

1. Abre la vista **Control de código fuente** en VS Code.
2. Revisa la lista completa de archivos cambiados.
3. Abre varios archivos y analiza sus diffs. Confirma que se mantienen atributos ARIA, navegación por teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés satisfecho, prepara y confirma los cambios desde el panel de Control de código fuente. Los publicarás en la [siguiente lección][next-lesson].

## Resumen y próximos pasos

Has usado el modo agente de Copilot Chat para supervisar y dirigir una sesión activa, revisar modificaciones y enviar nuevas instrucciones sin perder el contexto.

Has trabajado:

- supervisión del trabajo de un agente en tiempo real;
- aceptación o rechazo de modificaciones individuales;
- dirección de una sesión activa con instrucciones de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como solicitud de cambios y revisarás los cambios producidos por el agente personalizado.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

---

| [← Ejercicio anterior: Agentes personalizados][previous-lesson] | [Siguiente ejercicio: Iteración sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
