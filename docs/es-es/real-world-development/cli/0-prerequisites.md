---
title: "Lección 0 - Requisitos previos"
description: "Crea tu propia copia de Tailspin Toys y prepara un Codespace de GitHub para el taller de Copilot CLI."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Antes de empezar las lecciones de Copilot CLI, prepara el entorno. Crearás tu propia copia del repositorio Tailspin Toys y pondrás en marcha un [Codespace][codespaces], cuyo terminal integrado usarás para instalar y ejecutar Copilot CLI.

En esta lección:

- crearás tu propia copia del proyecto Tailspin Toys a partir de la plantilla;
- crearás un Codespace y comprobarás que el proyecto está listo.

## Configura el repositorio del laboratorio

Trabajarás con tu propia copia de Tailspin Toys. Créala a partir del [repositorio plantilla][tailspin-template]. El nuevo repositorio contiene todos los archivos necesarios.

1. Abre el [repositorio plantilla Tailspin Toys][tailspin-template] en una ventana nueva del navegador.
2. Selecciona **Use this template** y después **Create a new repository**.
3. Si participas en un evento dirigido por GitHub o Microsoft, sigue las instrucciones de las personas responsables. En otro caso, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.
4. Anota la ruta del repositorio creado (`organization-or-user-name/repository-name`), porque la usarás más adelante.

> [!NOTE]
> Al crear el repositorio a partir de la plantilla, se genera automáticamente una lista de incidencias de GitHub. Trabajarás con ellas a lo largo del taller.

Usa una copia nueva de la plantilla. Incluye instrucciones del repositorio, código de la aplicación, pruebas, una habilidad `quality-checks` y la lista de trabajo pendiente que usarás.

## Crea un Codespace

Usarás un Codespace para completar el taller.

[GitHub Codespaces][codespaces] es un entorno de desarrollo alojado en la nube que permite escribir, ejecutar y depurar código desde el navegador.

1. Vuelve a tu repositorio recién creado.
2. Selecciona **Code**.
3. Selecciona **Codespaces** y después **Create codespace on main**.
4. Espera a que termine la configuración del Codespace. La plantilla instala las dependencias, el Chromium de Playwright y la base de datos local.
5. Si aparece la pregunta **Do you trust the authors of the files in this folder?**, selecciona **Trust Folder & Continue**.
6. Abre un terminal en la raíz del repositorio e inicia la aplicación:

   ```bash
   npm run dev
   ```

7. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser** y confirma que Tailspin Toys se carga.
8. Vuelve al terminal y detén el servidor con <kbd>Ctrl</kbd>+<kbd>C</kbd>.

## Resumen y próximos pasos

Ya tienes el entorno preparado:

- has creado tu copia de Tailspin Toys;
- has creado un Codespace y confirmado que el proyecto está listo.

A continuación, [instalarás GitHub Copilot CLI][next-lesson] en tu Codespace y lo autenticarás con tu cuenta de GitHub.

## Recursos

- [Descripción general de GitHub Codespaces][codespaces]
- [Crear un repositorio a partir de una plantilla][template-repository]
- [Primeros pasos con Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-install-copilot-cli/
[codespaces]: https://github.com/features/codespaces
