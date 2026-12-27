---
title: "Lección 12 - Despliega el sitio con GitHub Pages"
description: "Usa la aplicación de GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su solicitud de cambios y comprobar la Space Quiz publicada."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Dale a Space Quiz un hogar público mediante GitHub Pages. Copilot puede preparar el flujo de trabajo y guiar el despliegue, pero tú eres responsable de revisar los cambios y confirmar que el sitio esté activo.

En esta lección tendrás que:

- pedir a Copilot que configure un despliegue con GitHub Pages.
- revisar el flujo de trabajo y la solicitud de cambios antes de fusionarla.
- seguir el despliegue y comprobar el sitio publicado.

## Escenario

Space Quiz ya está en un repositorio de GitHub, pero las personas necesitan una forma sencilla de probarla. Publicar el sitio de un único archivo con GitHub Pages lo hará disponible desde una URL pública sin añadir un servidor ni una dependencia de runtime.

## Pide a Copilot que prepare el despliegue

> [!WARNING]
> Crear una solicitud de cambios puede confirmar y enviar código. Revisa la configuración de aprobaciones y el repositorio de destino antes de enviar esta instrucción. Con **Approve all**, no esperes otro aviso de confirmación.

En la sesión de Copilot app para `space-quiz`, envía esta instrucción:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Revisa el flujo de trabajo y la solicitud de cambios

1. Confirma que el README se añade solo si el repositorio aún no tiene uno.
2. Revisa los cambios de la solicitud de cambios, incluidos los pasos de compilación y despliegue del flujo de trabajo, los desencadenadores y los permisos.
3. Confirma que el flujo de trabajo despliegue desde la rama predeterminada, no desde una solicitud de cambios sin fusionar.
4. Solicita las correcciones necesarias y revisa el diff actualizado. Espera a que superen las comprobaciones requeridas de la solicitud de cambios antes de autorizar la fusión.

## Autoriza la fusión y el despliegue

> [!WARNING]
> La siguiente instrucción autoriza al agente a fusionar la solicitud de cambios revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala solo después de revisar los cambios y confirmar el repositorio y la solicitud de cambios. La configuración de aprobaciones puede permitir estas acciones sin otro aviso de confirmación.

Sustituye `<PR_NUMBER>` por el número de la solicitud de cambios que has revisado y envía esta instrucción independiente:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagrama de tres etapas: una solicitud de cambios fusionada de space-quiz; una ejecución correcta de GitHub Actions Deploy website con los pasos Build website, Upload artifact y Deploy to Pages; y el Space Quiz publicado en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Comprueba el despliegue

1. Sigue la ejecución de despliegue de GitHub Actions hasta que termine correctamente.
2. Abre la URL indicada y confirma que Space Quiz se carga.

Si el agente no puede activar Pages o fusionar la solicitud de cambios, sigue las instrucciones específicas que te proporcione. No des la tarea por completa hasta que el despliegue haya terminado y el sitio publicado se haya cargado.

## Resumen y siguientes pasos

Ahora, Space Quiz está disponible como sitio activo y has comprobado el despliegue en lugar de confiar en el informe del agente. Continúa con la [Lección 13: Repaso y próximos pasos][next-lesson].

[next-lesson]: ../13-review/
