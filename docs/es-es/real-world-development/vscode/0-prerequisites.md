---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de empezar los ejercicios de VS Code, prepara el entorno. Crearás tu copia del repositorio Tailspin Toys, pondrás en marcha un [Codespace][codespaces] y comprobarás que GitHub Copilot Chat funciona en el editor.

## Configura el repositorio del laboratorio

1. Abre el [repositorio plantilla Tailspin Toys][tailspin-template] en una ventana nueva.
2. Selecciona **Use this template** y después **Create a new repository**.

   ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si participas en un evento dirigido por GitHub o Microsoft, sigue las instrucciones de las personas responsables. En otro caso, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.

   ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta creada (**organization-or-user-name/repository-name**), porque la usarás más adelante.

> [!NOTE]
> **Tu backlog está listo**
>
> Al crear el repositorio a partir de la plantilla, se genera automáticamente una lista de incidencias de GitHub. Trabajarás con ellas a lo largo del taller.

## Crea un Codespace

Usarás un Codespace para completar los ejercicios.

[GitHub Codespaces][codespaces] permite escribir, ejecutar y depurar código desde el navegador y proporciona un entorno compatible con varios lenguajes, extensiones y herramientas.

1. Vuelve al repositorio recién creado.
2. Selecciona el botón verde **Code**.

   ![Botón Code](../../../_images/ex0-code-button.png)

3. Selecciona **Codespaces** y pulsa **+** para crear uno.

   ![Creación de un Codespace](../../../_images/ex0-create-codespace.png)

La creación puede tardar varios minutos. Mientras tanto, puedes explorar otras funciones de GitHub Copilot.

> [!CAUTION]
> Volverás a este Codespace en un ejercicio posterior. Por ahora, déjalo abierto en una pestaña del navegador.

> [!NOTE]
> Este taller puede ejecutarse dentro de un Codespace o de un [dev container][dev-containers]. Ambos preparan las dependencias necesarias. Si prefieres trabajar localmente, abre el repositorio clonado en VS Code y selecciona **Reopen in Container** cuando aparezca la opción.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Usa Copilot Chat y el modo agente

Para usar el modo agente de GitHub Copilot Chat, debes tener instalada la extensión **GitHub Copilot Chat**. En un Codespace suele estar instalada.

> [!TIP]
> Si no está instalada, [descárgala desde Visual Studio Marketplace][copilot-chat-extension] o abre la vista **Extensions**, busca **GitHub Copilot Chat** y selecciona **Install**.

Puede que tengas que autenticarte con tu cuenta de GitHub.

1. Vuelve al Codespace.
2. Si Copilot Chat no aparece a la derecha, selecciona el icono **Copilot Chat** en la parte superior.
3. Escribe «Hello world» en Copilot Chat y pulsa <kbd>Enter</kbd>.
4. Si no estás autenticado, sigue las instrucciones para iniciar sesión.

   ![Aviso de autenticación de Copilot Chat](../../../_images/ex1-copilot-authentication.png)

## Resumen

Has creado una copia del repositorio y has iniciado la creación de tu Codespace. Lo usarás para comenzar a escribir código.

## Siguiente paso

Continúa con el [Ejercicio 1: Instrucciones personalizadas][next-lesson].

## Recursos

- [Descripción general de GitHub Codespaces][codespaces]
- [Crear un repositorio a partir de una plantilla][template-repository]
- [Primeros pasos con Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
