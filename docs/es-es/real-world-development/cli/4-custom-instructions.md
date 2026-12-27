---
title: "Lección 4 - Guía a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta, esa orientación debe estar disponible para Copilot. Los [archivos de instrucciones][instruction-files] describen no solo qué código quieres, sino cómo debe estructurarse. Ahora que has creado el filtrado, explorarás las instrucciones usadas por Copilot, añadirás un estándar de documentación y lo aplicarás al código.

En esta lección:

- explorarás cómo llegan al agente las instrucciones del repositorio y las instrucciones con ámbito por ruta;
- actualizarás el archivo de instrucciones para asegurar que se siga el estándar de programación;
- comprobarás el impacto de los archivos de instrucciones en el código.

## Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos para las prácticas de desarrollo. Incluyen:

- los comentarios deben explicar la intención y las decisiones no evidentes, no repetir el código;
- las funciones exportadas en `db/` y `src/lib/` deben documentar su finalidad, parámetros y valores de retorno con TSDoc/JSDoc, incluido un argumento `db` inyectable cuando exista;
- los componentes reutilizables de Astro deben documentar el contrato de sus `Props`, y los comentarios deben mantenerse actualizados;
- deben conservarse las reglas existentes de formato y lint.

Los archivos de instrucciones hacen que Copilot tenga la información necesaria para trabajar según estas prácticas.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de código y tus requisitos. Puedes definir convenciones de programación, bibliotecas y tipos de comentarios preferidos. Puedes crear instrucciones para todo el repositorio o para tipos de archivos concretos.

Hay dos tipos:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en todas las solicitudes del repositorio. Debe contener información general del proyecto relevante para la mayoría de las solicitudes.
- `.github/instructions/*.instructions.md`, que proporciona directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Los formatos adicionales de instrucciones y su compatibilidad varían según el entorno. Consulta la [referencia de compatibilidad de instrucciones personalizadas][custom-instructions-support] antes de depender de un formato concreto.

## Explora los archivos de instrucciones del proyecto

El proyecto inicial ya incluye un conjunto de archivos de instrucciones. Exploraremos qué contiene antes de modificarlo.

1. Vuelve a tu Codespace.
2. En el editor de Codespaces, abre `.github/copilot-instructions.md`.
3. Observa la descripción breve del proyecto y sus normas de código. Estas instrucciones se aplican a todas las interacciones de Copilot en el repositorio.
4. Abre `.github/instructions` y explora los archivos. Encontrarás instrucciones para archivos Astro, la capa de datos Drizzle, pruebas y otros elementos.
5. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo`, que usa un glob para determinar qué archivos reciben las instrucciones.
6. Abre `.github/instructions/drizzle.instructions.md` y observa sus enlaces a otros archivos de instrucciones y a archivos existentes del proyecto.

## Actualiza las instrucciones con las directrices del equipo

Los archivos existentes son un buen comienzo, pero falta una norma. Modifica `.github/copilot-instructions.md` para exigir comentarios TSDoc en el nuevo código TypeScript.

1. En `.github/copilot-instructions.md`, localiza la sección **Code formatting guidance**, alrededor de la línea 35.
2. Añade este texto como último elemento:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

El archivo se guarda automáticamente.

## Usa las directrices actualizadas

Copilot CLI carga las instrucciones del repositorio al iniciar una conversación. Después de guardar el cambio, sal y reanuda la conversación de filtrado para que Copilot reciba las nuevas directrices sin perder el contexto de la funcionalidad.

1. Si la conversación sigue abierta, introduce `/exit`.
2. Desde la raíz del repositorio y en la rama `game-filters-cli`, reanuda la conversación:

   ```bash
   copilot --resume
   ```

   Si se solicita, selecciona la conversación de filtrado y confirma que tienes activa la rama `game-filters-cli`.
3. Pide a Copilot que aplique las directrices actualizadas:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Introduce `/diff` y revisa los archivos TypeScript modificados. Comprueba que los comentarios TSDoc nuevos explican el código con precisión.

## Resumen y próximos pasos

Has explorado cómo Copilot CLI obtiene contexto de los archivos de instrucciones y has aplicado una norma nueva a la funcionalidad:

- has explorado el alcance de las instrucciones del repositorio;
- has actualizado el archivo de instrucciones;
- has comprobado su impacto en el código.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson] para que el lint y las pruebas se ejecuten de forma uniforme.

## Recursos

- [Añadir instrucciones personalizadas a Copilot CLI][instruction-files]
- [Compatibilidad de instrucciones personalizadas][custom-instructions-support]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot: colección de instrucciones y otros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
