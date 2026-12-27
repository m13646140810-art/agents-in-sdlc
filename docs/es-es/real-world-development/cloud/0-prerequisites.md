---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de empezar los ejercicios del agente de la nube de Copilot, prepara el entorno. Crearás tu propia copia del repositorio Tailspin Toys y un [Codespace][codespaces] desde el que podrás editar archivos de instrucciones y revisar el trabajo del agente.

## Configura el repositorio del laboratorio

1. Abre el [repositorio plantilla Tailspin Toys][tailspin-template] en una ventana nueva del navegador.
2. Selecciona **Use this template** y después **Create a new repository**.

   ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si participas en un evento dirigido por GitHub o Microsoft, sigue las instrucciones de las personas responsables. En otro caso, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.

   ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio creado (**organization-or-user-name/repository-name**), porque la usarás más adelante.

## Crea un Codespace

Los [GitHub Codespaces][codespaces] son entornos de desarrollo alojados en la nube desde los que puedes escribir, ejecutar y depurar código en el navegador.

1. Vuelve al repositorio recién creado.
2. Selecciona el botón verde **Code**.

   ![Botón Code](../../../_images/ex0-code-button.png)

3. Selecciona la pestaña **Codespaces** y pulsa **+** para crear un Codespace.

   ![Creación de un Codespace](../../../_images/ex0-create-codespace.png)

La creación puede tardar varios minutos. Mientras tanto, puedes explorar otras funciones de GitHub Copilot.

> [!CAUTION]
> Volverás a este Codespace en un ejercicio posterior. Por ahora, déjalo abierto en una pestaña del navegador.

> [!NOTE]
> Este taller puede ejecutarse dentro de un Codespace o de un [dev container][dev-containers]. Ambos proporcionan las herramientas necesarias para una experiencia sin problemas. Si prefieres trabajar localmente, abre el repositorio clonado en VS Code y selecciona **Reopen in Container** cuando aparezca la opción.

## Resumen

Has creado una copia del repositorio del laboratorio y has iniciado la creación de tu Codespace. Lo usarás para trabajar junto al agente de la nube de Copilot.

## Siguiente paso

Continúa con el [Ejercicio 1: Instrucciones personalizadas][next-lesson].

## Recursos

- [Descripción general de GitHub Codespaces][codespaces]
- [Crear un repositorio a partir de una plantilla][template-repository]
- [Primeros pasos con Codespaces][codespaces-quickstart]

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
