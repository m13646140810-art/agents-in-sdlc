---
title: "Ejercicio 1 - Instrucciones personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: Modo agente →][next-lesson]

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe hacerse de una forma concreta, esa orientación debe estar disponible para Copilot. Los [archivos de instrucciones][instruction-files] permiten proporcionar pautas sobre la generación de código.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto del proyecto, las normas de programación y los estándares de documentación;
- crearás el primer bloque de datos para el filtrado con las instrucciones actuales;
- añadirás una norma nueva a `.github/copilot-instructions.md`;
- volverás a ejecutar la misma instrucción y observarás cómo cambia el código generado;
- confirmarás las instrucciones y el bloque de filtrado en `main`.

> [!CAUTION]
> El código generado puede diferir de algún estándar. Copilot no es determinista. El objetivo es observar la tendencia después de actualizar las instrucciones.

## Archivos de instrucciones

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices para las prácticas de desarrollo:

- la capa de datos necesita pruebas unitarias;
- la interfaz debe usar un tema oscuro y una apariencia moderna;
- el código debe incluir comentarios TSDoc;
- cada archivo debe incluir un bloque de comentarios que describa su finalidad.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo y tus requisitos. Puedes crear instrucciones para todo el repositorio o para tipos de archivos concretos.

Hay dos tipos:

- `.github/copilot-instructions.md`, enviada a Copilot en todas las solicitudes del repositorio;
- `.github/instructions/*.instructions.md`, con pautas para lenguajes, tipos de archivos o tareas concretas.

> [!NOTE]
> En el IDE, las instrucciones personalizadas se usan para la generación de código en Copilot Chat, no para autocompletado o sugerencias de edición.

Consulta [awesome-copilot][awesome-copilot] para encontrar plantillas y ejemplos.

[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[awesome-copilot]: https://github.com/github/awesome-copilot
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md

## Explora los archivos de instrucciones

1. Abre `.github/copilot-instructions.md`.
2. Revisa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions` y explora las instrucciones de Astro, Drizzle, pruebas y otros temas.
4. Abre `.github/instructions/unit-tests.instructions.md`. El campo `applyTo` define qué archivos reciben esas instrucciones.
5. Abre `.github/instructions/drizzle.instructions.md` y observa cómo enlaza con otros archivos de instrucciones y ejemplos del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** describe los estándares actuales, pero todavía no exige documentación dentro del código. En los siguientes pasos añadirás comentarios TSDoc y encabezados de archivo.

## Crea una rama

1. Vuelve al Codespace.
2. Abre un terminal nuevo.
3. Crea y activa una rama:

   ```bash
   git checkout -b custom-instructions
   ```

## Usa Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abre Copilot Chat**
>
> Abre el panel de Copilot Chat y selecciona **New Chat** para empezar una conversación limpia.

1. Cierra las pestañas del editor abiertas anteriormente.
2. Abre `src/lib/publishers.ts`.
3. Selecciona **Agent** en el selector de Copilot Chat.

   ![Captura del selector de modo en Copilot Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Revisa el archivo generado. Puede que falten comentarios TSDoc y el encabezado de archivo.

> [!CAUTION]
> Copilot puede añadir comentarios incluso sin una instrucción explícita. Si ocurre, el objetivo sigue siendo comparar la consistencia después de actualizar las instrucciones.

## Añade una nueva norma al repositorio

1. Abre `.github/copilot-instructions.md`.
2. Localiza **Code formatting requirements**, cerca de la línea 27.
3. Añade debajo de las normas existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda el archivo.

## Vuelve a ejecutar la instrucción

1. Selecciona **New Chat**.
2. Vuelve a abrir `src/lib/publishers.ts`.
3. Envía la misma instrucción del paso anterior.
4. Comprueba que el archivo comienza con un comentario similar a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Comprueba que la función incluye un comentario TSDoc similar a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

## Confirma las instrucciones y envía la rama

1. Abre un terminal y ejecuta `git status`.
2. Prepara y confirma los archivos modificados:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. Envía la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crea y fusiona una solicitud de cambios

Pide a Copilot que encuentre la incidencia relacionada con las instrucciones, cree la solicitud de cambios y la fusione.

1. Abre Copilot Chat y selecciona **Agent**.
2. Pide a Copilot que encuentre la incidencia y cree la solicitud:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

3. Cuando se solicite, revisa y permite las acciones de GitHub.
4. Después, pide a Copilot que fusione la solicitud y vuelva a `main`:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

Has creado y fusionado una solicitud de cambios con ayuda de GitHub Copilot.

## Resumen y próximos pasos

Has visto cómo las instrucciones influyen en el código generado y has confirmado una norma nueva junto con la base del helper de editores.

A continuación, pondrás esas instrucciones en práctica con el [modo agente][next-lesson] mientras Copilot añade una funcionalidad a todo el código.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Instrucciones personalizadas personales][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
