---
title: "Lección 2: Añadir clasificaciones por estrellas, una mejora rápida"
description: "Inicia tu primera sesión de agente en la aplicación GitHub Copilot, haz un pequeño cambio en las tarjetas de juegos y fusiónalo en tu primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Ya has recorrido el espacio de trabajo y has probado un chat breve. Ahora iniciarás una **sesión de agente** y harás tu primer cambio en el proyecto. Será pequeño: los juegos ya incluyen una clasificación por estrellas en sus datos, pero aún no aparece en las tarjetas de la página principal. Pedirás al agente que la muestre, revisarás el cambio y lo fusionarás como tu primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una sesión de agente y aprenderás cómo está organizada;
- pedirás al agente un cambio pequeño y concreto en el proyecto;
- revisarás el cambio en la vista de diferencias del espacio de trabajo;
- ejecutarás la aplicación en local y comprobarás el cambio en el navegador;
- abrirás y fusionarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una clasificación por estrellas, que ya aparece en la página de detalles del juego. Sin embargo, las tarjetas de la página principal solo muestran el título, la categoría, la editorial y la descripción. Como ejercicio inicial, pedirás al agente que muestre la clasificación existente en cada tarjeta: un cambio pequeño e independiente, ideal para tu primera sesión.

## Anatomía de una sesión

Una **sesión** es una conversación con un agente que se ejecuta en su propio espacio de trabajo aislado. Cada sesión obtiene un **worktree y una rama de Git dedicados**, lo que permite ejecutar varias sesiones a la vez —una para añadir una función y otra para corregir un error, por ejemplo— sin que sus cambios interfieran. Las sesiones aparecen en la barra lateral, agrupadas por repositorio; selecciona una para cambiar a ella.

Dentro de una sesión verás tres elementos: la **conversación** con el agente, la **actividad de las herramientas** mientras explora y edita archivos, y la lista de **archivos modificados** con sus diferencias.

## Iniciar una sesión y solicitar el cambio

Vamos a iniciar una sesión nueva para explorar el proyecto e implementar la funcionalidad. Durante la [configuración de la aplicación][prior-lesson], añadiste el proyecto desde su repositorio de GitHub. Crearemos una sesión nueva para ese repositorio y solicitaremos el cambio.

1. Vuelve a abrir la aplicación GitHub Copilot.
2. Selecciona **+** en la parte superior de la barra lateral para iniciar una sesión.
3. Selecciona `tailspin-toys` como repositorio.
4. Debajo del cuadro del prompt, elige un **nuevo árbol de trabajo** y el modo **Interactive**. Envía este prompt:

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. Pulsa <kbd>Enter</kbd> para enviar el prompt a Copilot.

La aplicación Copilot empieza creando un worktree, es decir, una copia aislada del proyecto. Después, explora el proyecto, localiza los archivos que debe actualizar para añadir la funcionalidad y crea el código necesario. ¡Ya has añadido una función con la aplicación Copilot!

## Revisar el diff

Hay que revisar todos los cambios generados por IA antes de fusionarlos, incluso los pequeños. Vamos a inspeccionarlos en la aplicación Copilot.

1. En la esquina superior derecha de la aplicación, selecciona **Toggle review panel**. En el panel que aparece, selecciona **Changes** para ver los archivos modificados y sus diferencias.

    ![Barra de herramientas superior de la aplicación GitHub Copilot con una flecha que señala el botón Toggle review panel, a la derecha de Create PR](../../../_images/app-2-review-panel.png)

2. Deberías ver código añadido a `GameCard.astro`, el archivo principal para mostrar los detalles de los juegos. Debería parecerse a este pequeño bloque, que muestra la clasificación cuando existe y utiliza `No rating yet` cuando `starRating` es `null`:

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot, como todas las herramientas de IA generativa, es probabilístico, no determinista. Por eso, el código exacto puede variar, aunque debería ser parecido.

## Comprobar los cambios

Revisa los resultados de las comprobaciones automatizadas del agente antes de abrir un navegador. Confirma que las pruebas cubren una clasificación numérica de `starRating` y el valor alternativo para `null`. Una comprobación omitida o un requisito previo pendiente no cuentan como resultado correcto; revisa cualquier solicitud de instalación antes de aprobarla.

No basta con leer el código y dar por hecho que funciona. Vamos a pedir a Copilot que abra el sitio web para poder examinar la interfaz actualizada. Le pediremos que lo inicie y lo abra en un canvas de navegador.

> [!TIP]
> Un canvas es un elemento interactivo integrado en la aplicación Copilot. Más adelante explorarás canvases personalizados e incluso crearás uno, pero por ahora utilizaremos el canvas de navegador integrado.

1. Envía este prompt para pedir a Copilot que inicie la aplicación y abra la página en el canvas de navegador:

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. En unos instantes, la aplicación se iniciará y se abrirá una ventana del navegador dentro de la aplicación Copilot.
3. Confirma que las tarjetas con clasificación muestran el valor sobre cinco.
4. Cuando termines, pide a Copilot que detenga el servidor de desarrollo que inició en esta sesión:

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## Abrir y fusionar tu primera solicitud de incorporación de cambios

Ya has creado la funcionalidad. Ahora crearás una solicitud de incorporación de cambios (PR) para integrar el código en el proyecto.

1. Selecciona **Create PR** en la esquina superior derecha.
2. Si se te solicita, selecciona **Sign in with your browser** y sigue las instrucciones para autenticarte.
3. Si Copilot indica que la política del repositorio exige vincular una incidencia antes de crear la PR, confirma que debe seguir ese proceso.
4. Copilot empezará a crear la PR.
5. Selecciona la burbuja **PR** situada justo encima del chat para abrir la solicitud en el panel de revisión.
6. Cuando estés conforme, selecciona **Ready to merge**.
7. En el nuevo cuadro de diálogo, selecciona **Merge pull request** para fusionar la PR.

## Resumen y siguientes pasos

¡Enhorabuena! Has publicado tu primer cambio con la aplicación GitHub Copilot. En concreto:

- has iniciado una sesión de agente y aprendido cómo se organizan las sesiones;
- has indicado al agente que modificara las tarjetas de juegos de forma concreta;
- has revisado el cambio en la vista de diferencias del espacio de trabajo;
- has iniciado la aplicación en local y comprobado la clasificación por estrellas en el navegador;
- has abierto la PR 1, revisado sus comprobaciones y la has fusionado explícitamente.

A continuación, [empezarás por la incidencia de filtrado y utilizarás los modos Plan y Autopilot][next-lesson] para crear una funcionalidad más amplia.

## Recursos

- [Trabajar con sesiones de agente en la aplicación GitHub Copilot][agent-sessions]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]
- [Gestionar incidencias y solicitudes de incorporación de cambios con la aplicación GitHub Copilot][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#instalar-y-configurar-la-aplicacion-github-copilot
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
