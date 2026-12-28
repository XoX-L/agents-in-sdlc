---
title: "Lección 1: Instalar la aplicación GitHub Copilot"
description: "Instala la aplicación GitHub Copilot, conecta el repositorio creado a partir de la plantilla, conoce el espacio de trabajo y prueba un chat breve."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La **[aplicación GitHub Copilot][about-copilot-app]** es una aplicación de escritorio para el desarrollo con agentes. Está basada en GitHub Copilot CLI y se integra de forma nativa con GitHub, por lo que los repositorios, las ramas y las canalizaciones de CI funcionan directamente. Está diseñada para flujos de trabajo en los que diriges varios agentes en paralelo, cada uno en su propio espacio de trabajo aislado, en lugar de hacerlo todo por tu cuenta, y automatizas tareas repetitivas. Ya tienes Node.js instalado y una copia del proyecto preparada; el siguiente paso es instalar la aplicación y conectar ese repositorio.

En esta lección:

- instalarás la aplicación GitHub Copilot e iniciarás sesión;
- añadirás el proyecto a la aplicación desde su repositorio de GitHub;
- te familiarizarás con el espacio de trabajo y el backlog que generó la plantilla;
- probarás un chat breve para conocer mejor la aplicación.

## Escenario

Tu equipo está empezando a utilizar agentes de IA para gestionar un backlog cada vez mayor. La aplicación Copilot permite dirigir ese trabajo desde un único lugar: elegir incidencias, ejecutar agentes, revisar cambios y fusionar solicitudes de incorporación de cambios. En esta lección instalarás y conectarás la aplicación y aprenderás a iniciar una conversación sobre el proyecto.

> [!NOTE]
> Necesitas un plan de Copilot válido: Copilot Free, Copilot Student o cualquier plan de pago (Pro, Pro+, Business o Enterprise). Si utilizas Copilot Business o Copilot Enterprise, el administrador debe mantener habilitada la directiva **GitHub Copilot app**.

## Instalar y configurar la aplicación GitHub Copilot

El primer paso para utilizar la aplicación GitHub Copilot es instalarla. Hay versiones para Windows, macOS y Linux. Vamos a instalar la aplicación, autenticarnos y añadir el repositorio Tailspin Toys.

1. En un navegador, abre la [página de la aplicación GitHub Copilot][download-app].
2. Descarga la aplicación para tu plataforma e instálala siguiendo las instrucciones de la página.
3. Abre la aplicación después de instalarla.
4. Selecciona **Sign in to GitHub** y sigue las instrucciones para iniciar sesión con una cuenta de GitHub.com o GHE.com. Si utilizas GitHub Enterprise Cloud con residencia de datos, selecciona **GitHub Enterprise Cloud** y escribe el nombre de host `*.ghe.com` cuando se te solicite.

   Si utilizas GitHub Enterprise Server, primero completa la incorporación con tu cuenta en la nube. Después, abre **Settings**, selecciona **Accounts**, selecciona **Add account** y elige **GitHub Enterprise Server**. Sigue las instrucciones para autorizar la aplicación en el navegador, tal como se describe en la [guía de inicio de sesión de Enterprise Server][ghes-sign-in].

5. Si durante la configuración se te ofrece seleccionar un repositorio, elige el repositorio de Tailspin Toys que creaste a partir de la plantilla. También puedes omitir este paso y añadirlo más adelante.
6. Elige un tema cuando se te solicite y termina la configuración.
7. Busca el repositorio en **Sessions**, en la barra lateral. Si ya aparece, no hace falta volver a añadirlo.
8. Si todavía no está conectado, selecciona **+** junto a **Sessions** para crear una sesión y, después, selecciona **Add GitHub repository**. Escribe el propietario y el nombre del repositorio que anotaste en la lección de requisitos previos.
9. Comprueba que el repositorio aparece en la barra lateral. En esta vista, las carpetas de repositorio, como `tailspin-toys`, se agrupan en **Sessions** y las sesiones individuales aparecen debajo de cada repositorio.

## Familiarizarte con el espacio de trabajo

Con el proyecto conectado, dedica un momento a conocer la aplicación. La barra lateral organiza sus funciones en varias áreas:

- **New**: inicia una sesión de chat con Copilot.
- **Pull requests**: muestra las solicitudes de incorporación de cambios mediante la integración nativa con GitHub. Puedes explorarlas, filtrarlas, consultar el estado de CI y revisarlas sin salir de la aplicación.
- **Issues**: muestra las incidencias de la misma forma. Puedes explorarlas, filtrarlas e iniciar una sesión a partir de una incidencia.
- **Automations**: contiene tareas guardadas de agente que se ejecutan según un horario o a petición. Resultan útiles para gestionar listas de tareas, mantenimiento periódico del proyecto u otras actividades repetitivas. El resumen las menciona como siguiente paso, no como otro ejercicio del taller.
- **Customize**: añade funciones a la aplicación Copilot, como servidores MCP, complementos, aptitudes y otros componentes. La utilizarás para configurar Playwright MCP.
- **Chats**: contiene conversaciones breves para preguntas y lluvias de ideas que no necesitan una rama ni un espacio de trabajo. Esta sección aparece después de iniciar el primer chat. Si no está visible, selecciona **+** junto a **Sessions** para iniciar un chat.
- **Sessions**: agrupa las carpetas de repositorio y las sesiones de agente. Selecciona el nombre de un repositorio, como `tailspin-toys`, para abrir su vista, o selecciona una sesión debajo para volver a esa conversación. Cada sesión se ejecuta en su propio espacio de trabajo aislado, así que puedes ejecutar varias a la vez sin que sus cambios interfieran. Iniciarás la primera sesión al añadir las clasificaciones por estrellas.

Explorarás el espacio de trabajo durante todo el taller.

> [!TIP]
> Si tienes dudas, pregunta a Copilot. Si no sabes cómo hacer algo o si es posible, Copilot puede orientarte.

### Encontrar el backlog precargado

Es probable que todos los proyectos tengan un backlog, y Tailspin Toys no es una excepción. Vamos a explorar el backlog que se creó al crear la plantilla.

1. En **Sessions**, en la barra lateral, selecciona la carpeta del repositorio Tailspin Toys, no una sesión individual. Después, selecciona **Issues** en la navegación superior del repositorio.
2. Busca estas incidencias por título; no des por hecho que tienen un número concreto:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecciona una incidencia y lee sus detalles. Cada incidencia también permite iniciar una sesión de agente. Empezarás por la incidencia de filtrado después de realizar un primer cambio breve.

> [!NOTE]
> Las listas de **Issues** y **Pull requests** se filtran automáticamente para mostrar solo elementos de los repositorios que has añadido a la aplicación Copilot. Si quieres ver elementos de otros repositorios, añádelos a la aplicación.

## Probar un chat breve

Una buena forma de familiarizarte con la aplicación es utilizarla para aprender sobre la propia aplicación. Para ello, un **chat breve** es justo lo que necesitas. Puedes hacer una pregunta o intercambiar ideas sin crear una rama o un worktree, por lo que es ideal para preguntas rápidas y puntuales que no necesitan una sesión.

1. En la barra lateral, selecciona **+** junto a **Chats** para abrir un chat. Si aún no aparece **Chats**, selecciona **+** junto a **Sessions** para iniciar tu primer chat; después aparecerá **Chats**.
2. Pregunta cómo funcionan las sesiones de la propia aplicación:

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. Lee la respuesta en la vista de conversación. Verás que cada sesión se ejecuta en su propio worktree de Git aislado, lo que permite ejecutar varios agentes en paralelo sin que sus cambios interfieran. Puedes continuar la conversación o iniciar otro chat cuando quieras.

## Resumen y siguientes pasos

¡Enhorabuena! Has instalado la aplicación GitHub Copilot, conectado el proyecto y explorado el espacio de trabajo. Has aprendido a:

- instalar la aplicación e iniciar sesión en GitHub;
- añadir un proyecto desde su repositorio de GitHub;
- familiarizarte con el espacio de trabajo y encontrar el backlog precargado en **Issues**;
- utilizar un chat breve para hacer una pregunta rápida y puntual.

A continuación, [iniciarás tu primera sesión de agente][next-lesson] y utilizarás Copilot para mostrar una clasificación por estrellas en las tarjetas de juegos.

## Recursos

- [Acerca de la aplicación GitHub Copilot][about-copilot-app]
- [Primeros pasos con la aplicación GitHub Copilot][getting-started]
- [Trabajar con sesiones de agente en la aplicación GitHub Copilot][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
