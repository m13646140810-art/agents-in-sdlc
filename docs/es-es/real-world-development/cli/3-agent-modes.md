---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia y el modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezaste añadiendo una pequeña funcionalidad al proyecto. Los cambios mayores requieren un proceso más sólido. GitHub Copilot CLI está diseñado para integrarse en el flujo existente de una organización y asegurar que se construya lo adecuado de la forma correcta. En esta lección seguirás un proceso de desarrollo habitual dirigido por agentes: partirás de una incidencia, acordarás un enfoque, comprobarás el código y validarás la funcionalidad.

> [!NOTE]
> Utilizarás la misma conversación y rama mientras avanzas por el flujo de la funcionalidad. Normalmente usarías ramas o solicitudes de cambios distintas para distintos tipos de archivos, pero aquí compartiremos el flujo para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una conversación nueva de Copilot desde una incidencia de GitHub;
- definirás los requisitos en el modo Plan;
- implementarás la funcionalidad con el modo Autopilot;
- revisarás el código;
- validarás manualmente la funcionalidad en un navegador reenviado.

A medida que continúes, actualizarás las instrucciones del repositorio, personalizarás la habilidad `quality-checks`, añadirás validación con MCP, crearás un agente QA y abrirás la solicitud de cambios de la funcionalidad.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan reducir los juegos por categoría y editor. La incidencia describe la funcionalidad, pero detalles como la combinación de categorías requieren acordarse antes de programar. Usarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Contexto

Introducir agentes de programación con IA en el flujo de desarrollo no cambia sus fundamentos. Si acaso, los hace todavía más importantes. La mayoría de los equipos siguen un proceso similar:

1. Empezar con una incidencia que describa el trabajo.
2. Crear un plan de lo que debe desarrollarse.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de cambios.
7. Fusionar el código después de revisarlo y superar la integración continua.

> [!NOTE]
> Los detalles concretos varían según el equipo y la organización, pero la mayoría de los procesos siguen esta secuencia.

Este enfoque garantiza que el código generado por IA cumpla los requisitos y pase por el mismo proceso de validación que el código escrito manualmente.

## Modos de conversación

El **modo de conversación** controla la autonomía del agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre modos:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma, escribe código, ejecuta pruebas e itera hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y, después, usa Autopilot para implementarlo.

## Empieza desde la incidencia

Antes de empezar el trabajo de filtrado, vuelve a tu Codespace y prepara el repositorio y el terminal.

1. Vuelve a tu Codespace. Si está detenido, reinícialo.
2. Confirma que la solicitud de cambios de las valoraciones por estrellas está fusionada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Usa las teclas de dirección para seleccionar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia a la instrucción y volver a la pestaña **Session**.

El texto de la instrucción empezará por `#7` o un número similar. El prefijo `#` permite incorporar una incidencia o solicitud de cambios de GitHub al contexto.

## Planifica la funcionalidad de filtrado

Planificar te permite acordar el enfoque antes de entregar la tarea a Copilot.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar a Plan. Confirma que el indicador muestra **Plan**.
2. Después de la referencia a la incidencia añadida antes, introduce:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Responde las preguntas de Copilot sobre el comportamiento del filtrado y las decisiones que prefieras. No hay respuestas incorrectas.
4. Cuando termine el plan, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandirlo.
5. Revísalo y pide las modificaciones necesarias.

## Autoriza Autopilot

Con el plan escrito y revisado, ya puedes implementarlo.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción equivalente de tu versión.
2. Confirma que el indicador muestra **Autopilot**.
3. Observa cómo Copilot sigue el plan, crea código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato. Revisa primero el plan. Si Copilot informa de dependencias ausentes o conflictos de puerto, resuelve la configuración antes de dar las comprobaciones por superadas.

## Revisa y verifica la implementación

El código generado debe revisarse antes de fusionarlo.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactive.
2. Introduce `/diff` e inspecciona la implementación y las pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que corrija los fallos.

## Explora la nueva funcionalidad

El código puede verse bien, pero ¿funciona?

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, por editor y las combinaciones acordadas.
4. Confirma que el restablecimiento y el estado sin resultados coinciden con la incidencia y las decisiones tomadas.
5. Pide a Copilot que detenga el servidor de desarrollo.

## Resumen y próximos pasos

Has usado distintos modos de conversación para crear y revisar una funcionalidad. En esta lección:

- has iniciado una conversación desde una incidencia de GitHub;
- has definido los requisitos en el modo Plan;
- has implementado la funcionalidad con Autopilot;
- has revisado el código;
- has validado manualmente la funcionalidad en un navegador reenviado.

A continuación, profundizarás en cómo se genera el código y te asegurarás de que siga las prácticas documentadas mediante el [uso de instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
