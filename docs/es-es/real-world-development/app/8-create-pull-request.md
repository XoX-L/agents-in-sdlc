---
title: "Lección 8: Crear y fusionar la PR de la funcionalidad"
description: "Revisa en conjunto el filtrado, las instrucciones, la actualización de la aptitud, el perfil de control de calidad y las pruebas; después, utiliza Agent Merge para crear y fusionar la segunda PR."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación del filtrado, las actualizaciones de instrucciones, la actualización de la aptitud, el perfil de control de calidad y las pruebas están guardados en una sola rama. Es hora de revisarlos en conjunto y abrir una solicitud de incorporación de cambios. Tú mismo fusionaste la solicitud de las clasificaciones por estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la funcionalidad, las instrucciones, la actualización de la aptitud y el agente de control de calidad en varias PR. Para simplificar el taller, has mantenido todo el flujo de filtrado y calidad en una sola sesión y rama, y lo incluirás en esta PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una solicitud;
- inspeccionarás todos los cambios de la PR de la funcionalidad y las pruebas de verificación;
- autorizarás Agent Merge solo después de revisar los cambios y confirmarás que la PR se ha fusionado.

## Escenario

Durante el flujo de trabajo de filtrado has utilizado Copilot para planificar, implementar y verificar una funcionalidad. Tailspin Toys quiere ahora automatizar el trabajo restante de la PR, pero mantener el control de autorización de la fusión en manos del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para integrar una solicitud de incorporación de cambios en la aplicación GitHub Copilot. Al habilitarlo, la sesión de la aplicación lee la solicitud y resuelve lo que esté bloqueándola: corrige las comprobaciones de integración continua (CI) que fallan, responde a los comentarios de revisión y vuelve a basar la rama cuando es necesario. La fusiona en cuanto GitHub lo permite. El proceso se ejecuta en segundo plano, continúa aunque se reinicie la aplicación y se desactiva cuando la solicitud se ha fusionado.

Hasta ahora has seleccionado **Merge pull request** personalmente. Agent Merge puede encargarse de esa responsabilidad, pero aún necesitas autorizar explícitamente que edite código y fusione los cambios. Revisa las acciones que puede realizar y el trabajo antes de concederle permiso de fusión.

## Usar Agent Merge para gestionar la PR

Ya tienes todo el código y lo has revisado. Vamos a permitir que Agent Merge gestione la PR.

1. Utiliza el selector de agentes para elegir **Default agent**.
2. Selecciona el menú desplegable situado junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambiará a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Elegir la opción en el menú desplegable no lo inicia por sí solo.

Se inicia el proceso de Agent Merge, que:

- crea la solicitud de incorporación de cambios con un título y una descripción;
- si has iniciado la sesión desde una incidencia, la menciona en la descripción;
- actualiza la base de la rama o gestiona posibles conflictos de fusión con la rama de destino;
- supervisa la integración continua para comprobar que pasan todas las comprobaciones;
- supervisa los comentarios de otros desarrolladores y de la revisión de código de Copilot, y actualiza el código para resolverlos;
- puede fusionar la PR automáticamente cuando todo se haya completado correctamente.

Vamos a permitir que Agent Merge fusione también la PR cuando se hayan superado todas las comprobaciones.

5. Revisa el diff de la PR y las pruebas de verificación antes de conceder permiso de fusión.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Confirma que está marcada la opción **Merge pull request**.
8. Pide explícitamente al agente que fusione:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Supervisa el proceso y resuelve los impedimentos que se indiquen. Antes de continuar, confirma que el estado de la PR es **Merged**. Tener habilitado el permiso de fusión o un agente en ejecución no confirma que la fusión haya terminado.

> [!IMPORTANT]
> Agent Merge no omite la protección del repositorio ni los permisos que falten. Resuelve esos impedimentos antes de continuar.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: generación de código, pruebas y validación y, ahora, gestión de solicitudes de incorporación de cambios. En esta lección:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de una solicitud;
- has inspeccionado todos los cambios de la PR de la funcionalidad y las pruebas de verificación;
- has autorizado Agent Merge después de revisar los cambios y has confirmado la fusión.

A continuación, [utilizarás un canvas existente y crearás otro para clasificar el trabajo][next-lesson], y explorarás una forma más completa de revisar, planificar y visualizar tareas con el agente.

## Recursos

- [Gestionar incidencias y solicitudes de incorporación de cambios con la aplicación GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
