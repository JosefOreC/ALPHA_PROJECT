[⬅️ Volver al README Principal](../../README.md)

# Reporte Final de Lecciones Aprendidas (Final Lessons Learned Report)

**Proyecto:** EcoLogística Lima – Optimizador de Rutas Sostenibles para DistriRápido S.A.C.

**Corte técnico:** 20/11/2026 · **Edición documental:** 1.2.0

Consolidamos estas lecciones a partir de las cuatro retrospectivas, los registros de impedimentos y riesgos, y el cierre técnico. La reunión de cierre confirmará los compromisos de seguimiento.

## 1. Matriz Consolidada de Aprendizajes

| Categoría de Gestión | Prácticas Efectivas (Qué mantener) | Oportunidades de Mejora (Qué evitar/ajustar) | Recomendación para Futuros Equipos |
|---|---|---|---|
| **Desempeño del Equipo** (Dinámica ágil y general) | Los cinco integrantes asistieron a las retrospectivas y cada acción de mejora tuvo un responsable. | Al inicio, las responsabilidades eran difusas y las solicitudes de integración n.º 16 y n.º 19 quedaron sin revisor. | Definir responsables y revisores en la planificación de cada sprint, antes de comprometer el trabajo. |
| **Evolución y Control del Alcance** (Predictivo vs. Adaptativo) | El alcance del producto se mantuvo dentro de RF-01 a RF-07 y los cambios se registraron por sprint. | El PMV-3 (mapa, dashboard y tráfico) pasó del Sprint 3 al Sprint 4, y algunas historias aparecieron en varios sprints. | Dividir las historias grandes, como US-005, en partes pequeñas con dependencias claras antes de la planificación. |
| **Desempeño e Integración del Cronograma Híbrido** | Los hitos predictivos sirvieron de marco y los sprints permitieron ajustar las prioridades. | El algoritmo, previsto para el H-02, se integró recién en el Sprint 3. No se registraron las fechas reales de cada hito. | Registrar la fecha real de cierre de cada hito y comparar el plan con lo ejecutado al final de cada sprint. |
| **Gestión del Presupuesto y Costos** | Priorizamos planes gratuitos de Jira, GitHub y SonarQube. El caso financiero reúne horas, costo por rol y presupuesto por paquete. | El resultado del caso mostró un CPI de 0,940 en el H-04. Las horas y el costo necesitan seguimiento desde el primer corte. | Registrar horas por rol, costos y alcance completado al cierre de cada sprint. [Reporte EVM](03%20Reporte%20de%20An%C3%A1lisis%20de%20Valor%20Ganado%20-%20EVM%20V_1_0_0.md). |
| **Planificación del esfuerzo** (Velocidad, duración, recursos) | Asignamos puntos a las historias. El Sprint 3 comprometió 20 puntos. | La diferencia entre Jira y los documentos impidió calcular la velocidad (IMP-015). | Conciliar Jira con el backlog antes de cada cierre y calcular la velocidad con las historias aceptadas. |
| **Procesos de Aseguramiento de Calidad** | Hubo cobertura superior al 90 %, pruebas de extremo a extremo en tres navegadores y un Quality Gate aprobado en SonarCloud. | Las historias pasaron a cierre sin cumplir toda la Definition of Done. Un análisis aprobado no garantizó la seguridad: Bandit y la revisión manual encontraron avisos reales. | Usar una lista de verificación de la Definition of Done por historia y combinar varias herramientas de análisis con revisión manual. |
| **Involucramiento de Interesados** (Stakeholders) | El representante del cliente planteó observaciones en la revisión del 11/11/2026. La encuesta SUS recogió la opinión de cinco participantes. | El cierre definitivo requiere conformidad explícita del cliente. En una respuesta SUS, el perfil declarado y la tarea descrita correspondían a roles distintos. | Programar las revisiones con el cliente, registrar su decisión por criterio y vincular en la encuesta el perfil, la cuenta y la tarea. |
| **Gestión de Riesgos, Incidentes e Impedimentos** | Los impedimentos se registraron con identificador y seguimiento entre sprints, y se distinguieron de los riesgos. | El riesgo de falta de datos de tráfico se materializó sin respuesta efectiva, y algunos impedimentos quedaron abiertos varios sprints. | Revisar los riesgos principales en cada planificación y asignar una fecha límite para cerrar cada impedimento. |

## 2. Conclusiones de la Retrospectiva de Cierre

El proyecto entregó un PMV funcional y demostrable, con pedidos, entregas y rutas optimizadas aceptados, y con indicadores técnicos de calidad favorables. El aprendizaje principal es que implementar una funcionalidad no equivale a terminarla: la aceptación requiere revisión por un par, pruebas de los escenarios y validación con los interesados.

También se aprendió que cada métrica necesita su alcance, es decir, la herramienta, la versión y el entorno que la produjeron. En los primeros sprints se confundieron coberturas de distintas fuentes, y eso generó correcciones documentales.

## 3. Acciones de continuidad

| Prioridad | Responsable por función | Acción | Evidencia de cierre |
|---|---|---|---|
| Control de costos | Datos e integración y Dirección | Aplicar el control por paquete y por corte al siguiente incremento. Revisar el CPI y el uso de la reserva al evaluar cambios de alcance. | PV, EV y AC con el mismo conjunto de paquetes y sus fuentes documentadas. |
| Calidad de la aceptación | QA y responsables de desarrollo | Asignar revisor al abrir cada solicitud de integración y adjuntar prueba por historia antes de pasarla a Listo. | Solicitud con revisor, evidencia por criterio y fecha de aceptación registrada. |
| Validación con el cliente | Dirección y Frontend | Programar una revisión con las tareas por rol, registrar sus observaciones y recoger una valoración formal. | Acta con decisión del cliente y medición que identifica tareas, entorno y número de participantes. |
| Integración externa | Backend y Datos e integración | Verificar una fuente de tráfico, su cobertura, frecuencia y reglas de uso con un escenario reproducible. | Recibo de una incidencia vial, recálculo de la ruta y medición para RNF-004. |
| Radiadores | Dirección y equipo | Mantener el historial de transiciones en Jira y recoger el ánimo por iteración con participación voluntaria. | Cortes por fecha, alcance y respuestas verificables, disponibles para el tablero y la retrospectiva. |

[Retrospectiva del Sprint 1](../03%20Implementaci%C3%B3n/Sprint%201/04%20Retrospectiva%20del%20Sprint%20V_1_4_0.md) · [Sprint 2](../03%20Implementaci%C3%B3n/Sprint%202/04%20Retrospectiva%20del%20Sprint%20V_2_2_0.md) · [Sprint 3](../03%20Implementaci%C3%B3n/Sprint%2003/02%20Retrospectiva%20del%20Sprint%20V_1_3_0.md) · [Sprint 4](../03%20Implementaci%C3%B3n/Sprint%204/02%20Retrospectiva%20del%20Sprint%20V_1_0_0.md)
