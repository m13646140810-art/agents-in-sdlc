---
title: "Ejercicio 1 - Instrucciones personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: Cloud agent →][next-lesson]

El contexto es fundamental al trabajar con IA generativa. Cuando una tarea debe realizarse de una forma concreta o Copilot necesita información de fondo, esa orientación debe estar disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar ese contexto.

En este ejercicio:

- explorarás cómo llegan a Copilot las instrucciones del repositorio y las instrucciones con ámbito por ruta;
- añadirás una norma nueva al repositorio;
- comprobarás su influencia en las solicitudes de cambios generadas por el agente de la nube.

> [!NOTE]
> El agente de la nube trabaja de forma asincrónica en GitHub, por lo que no podrás realizar una comparación inmediata antes/después. Verás el efecto al revisar sus solicitudes de cambios.

## Archivos de instrucciones

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices:

- la capa de datos necesita pruebas unitarias;
- la interfaz debe usar un tema oscuro y una apariencia moderna;
- la documentación debe incluir comentarios TSDoc;
- cada archivo debe incluir un bloque de comentarios que describa su finalidad.

Los archivos de instrucciones permiten proporcionar estas pautas a Copilot.

### Instrucciones personalizadas

Hay dos tipos:

- `.github/copilot-instructions.md`, una única instrucción enviada a Copilot en todas las solicitudes del repositorio;
- `.github/instructions/*.instructions.md`, con pautas para lenguajes, tipos de archivos o tareas concretas.

> [!NOTE]
> Copilot Chat, Copilot CLI y Copilot cloud agent usan instrucciones del repositorio y archivos con `applyTo`.

## Explora las instrucciones del proyecto

1. Abre `.github/copilot-instructions.md`.
2. Revisa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions` y explora las instrucciones de Astro, Drizzle, pruebas y otros temas.
4. Abre `.github/instructions/unit-tests.instructions.md` y revisa el campo `applyTo`.
5. Abre `.github/instructions/drizzle.instructions.md` y observa cómo enlaza con otros archivos de instrucciones.

## Añade una norma de repositorio

El siguiente paso consiste en añadir una regla para que la documentación viva dentro del código mediante comentarios TSDoc y encabezados de archivo.

1. Desde el terminal del Codespace, crea una rama:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abre `.github/copilot-instructions.md`.
3. Localiza **Code formatting requirements**, cerca de la línea 27.
4. Añade:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. Guarda el archivo.

## Confirma y envía la actualización

El agente de la nube lee las instrucciones de la rama que asigna a la incidencia. Haz que lleguen a `main`.

1. Prepara y confirma:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de cambios desde `custom-instructions-cloud` hacia `main` y fusiónala.

> [!TIP]
> También puedes confirmar directamente en `main`, pero la rama permite reproducir el flujo habitual de un proyecto real.

## Resumen y próximos pasos

Has explorado cómo las instrucciones aportan contexto a Copilot y has añadido una norma nueva al repositorio. Verás cómo se aplica en las solicitudes de cambios generadas por el agente de la nube.

A continuación, [asignarás tu primera incidencia al agente de la nube][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[awesome-copilot]: https://github.com/github/awesome-copilot
