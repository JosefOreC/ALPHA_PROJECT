[← Volver al README principal](../../README.md)

# Radiadores de información

**Proyecto:** EcoLogística Lima · **Corte técnico:** 20/11/2026 (Lima) · **Edición documental:** 1.1.0

## Burndown y Burnup del lote aceptado

Conciliamos los puntos del backlog (US-003: 5, US-004: 3 y US-005: 13) con la revisión y el acta del Sprint 4. Graficamos los dos cortes documentados del **lote de 21 puntos** y contabilizamos cada historia al registrar su aceptación. El primer corte corresponde a la revisión técnica y el segundo a la aceptación explícita. La serie mide aceptación documental por corte. [Backlog](../02%20Planificaci%C3%B3n/01%20Transformando%20a%20%C3%A1gil%20V_1_0_0.md) · [Revisión del Sprint 4](../03%20Implementaci%C3%B3n/Sprint%204/01%20Revisi%C3%B3n%20del%20Sprint%20V_1_0_0.md) · [Acta de aceptación](../03%20Implementaci%C3%B3n/Sprint%204/09%20Acta%20de%20revision%20y%20aceptacion%20V_1_0_0.md).

| Corte de evidencia | Alcance del lote | Puntos con aceptación registrada | Puntos por aceptar |
|---|---:|---:|---:|
| 19/11 · revisión técnica | 21 | 0 | 21 |
| 20/11 · acta de aceptación | 21 | 21 | 0 |

```mermaid
xychart-beta
    title "Burndown · puntos pendientes de aceptación"
    x-axis ["19/11 revisión", "20/11 acta"]
    y-axis "Puntos" 0 --> 21
    bar [21, 0]
```

```mermaid
xychart-beta
    title "Burnup · puntos aceptados y alcance del lote"
    x-axis ["19/11 revisión", "20/11 acta"]
    y-axis "Puntos" 0 --> 21
    bar [0, 21]
    line [21, 21]
```

Los tres tickets sumaron sus puntos el día de decisión. Esta concentración señala la importancia de registrar aceptación y cambios de estado durante el sprint, incluso cuando el desarrollo y las pruebas se reparten entre varias fechas.

## Tablero de tareas

![Tablero Scrum del equipo durante la planificación](../02%20Planificaci%C3%B3n/evidencias-jira/04-tablero-scrum.png)

| Ticket Jira | Historia | Puntos | Estado observado en el cierre |
|---|---|---:|---|
| ELODRSPDSC-17 | US-003 · Registrar pedido | 5 | Listo |
| ELODRSPDSC-18 | US-004 · Confirmar entrega | 3 | Listo |
| ELODRSPDSC-22 | US-005 · Generar rutas | 13 | Listo |

La captura final respalda estos estados. En la retrospectiva del Sprint 3 identificamos una espera en revisión por pares y una discrepancia entre Jira y los documentos. Al cierre del Sprint 4 conciliamos los tres tickets con las pruebas y el acta. La permanencia por columna sigue sin medición. [Captura de estado final](../03%20Implementaci%C3%B3n/Sprint%204/evidencias/inspeccion05/jira-lista-estados-17-18-22.png) · [Retrospectiva del Sprint 3](../03%20Implementaci%C3%B3n/Sprint%2003/02%20Retrospectiva%20del%20Sprint%20V_1_3_0.md).

## Clima del equipo y retrospectivas

Las retrospectivas permiten visibilizar señales del trabajo en equipo y las acciones asociadas. Una escala de ánimo requiere respuestas directas, fecha y participación registradas. El equipo conserva observaciones cualitativas por sprint.

| Corte | Señal documentada | Acción de equipo |
|---|---|---|
| Sprint 1 | Responsabilidades y criterios de cierre poco claros. | Precisar responsables y criterios antes de comprometer entregas. |
| Sprint 2 | Diagnósticos repetidos por diferencias entre contratos, datos y estados. | Contrastar cada estado con la implementación y la evidencia de pruebas. |
| Sprint 3 | Solicitudes de integración n.º 16 y n.º 19 sin revisor asignado. | Asignar revisión independiente y conciliar Jira antes de declarar historias terminadas. |
| Sprint 4 | Un perfil declarado en el SUS no coincidió con la tarea descrita. | Registrar perfil, cuenta y tarea por separado en la siguiente medición. |

En el próximo corte de equipo, Dirección puede consolidar un Mood Chart con respuestas voluntarias de 1 a 5, una observación opcional por integrante y el número de respuestas. En el cierre actual reportamos la participación y los acuerdos observables. [Retrospectiva del Sprint 1](../03%20Implementaci%C3%B3n/Sprint%201/04%20Retrospectiva%20del%20Sprint%20V_1_4_0.md) · [Sprint 2](../03%20Implementaci%C3%B3n/Sprint%202/04%20Retrospectiva%20del%20Sprint%20V_2_2_0.md) · [Sprint 4](../03%20Implementaci%C3%B3n/Sprint%204/02%20Retrospectiva%20del%20Sprint%20V_1_0_0.md) · [Lecciones aprendidas](07%20Reporte%20Final%20de%20Lecciones%20Aprendidas%20V_1_0_0.md).
