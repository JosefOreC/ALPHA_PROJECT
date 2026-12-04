[⬅️ Volver al README Principal](../../README.md)

# Reporte Final de Lecciones Aprendidas (Final Lessons Learned Report)

**Proyecto:** EcoLogística Lima – Optimizador de Rutas Sostenibles para DistriRápido S.A.C.  
**Fecha de reunión de cierre:** pendiente; aún no se realiza la reunión de cierre del proyecto.  
**Versión:** 1.0.0

> Las lecciones se consolidan a partir de las cuatro retrospectivas, los registros de impedimentos y riesgos, y el cierre técnico del 20/11/2026. Deben ratificarse en la reunión de cierre.

## 1. Matriz Consolidada de Aprendizajes

| Categoría de Gestión | Prácticas Efectivas (Qué mantener) | Oportunidades de Mejora (Qué evitar/ajustar) | Recomendación para Futuros Equipos |
|---|---|---|---|
| **Desempeño del Equipo** (Dinámica ágil y general) | Los cinco integrantes asistieron a las retrospectivas y cada acción de mejora tuvo un responsable. | Al inicio, las responsabilidades eran difusas y las solicitudes de integración n.º 16 y n.º 19 quedaron sin revisor. | Definir responsables y revisores en la planificación de cada sprint, antes de comprometer el trabajo. |
| **Evolución y Control del Alcance** (Predictivo vs. Adaptativo) | El alcance del producto se mantuvo dentro de RF-01 a RF-07 y los cambios se registraron por sprint. | El PMV-3 (mapa, dashboard y tráfico) pasó del Sprint 3 al Sprint 4, y algunas historias aparecieron en varios sprints. | Dividir las historias grandes, como US-005, en partes pequeñas con dependencias claras antes de la planificación. |
| **Desempeño e Integración del Cronograma Híbrido** | Los hitos predictivos sirvieron de marco y los sprints permitieron ajustar las prioridades. | El algoritmo, previsto para el H-02, se integró recién en el Sprint 3. No se registraron las fechas reales de cada hito. | Registrar la fecha real de cierre de cada hito y comparar el plan con lo ejecutado al final de cada sprint. |
| **Gestión del Presupuesto y Costos** | Se priorizaron herramientas gratuitas: Jira, GitHub y SonarQube. | No se registraron las horas reales por integrante, por lo que no se puede calcular el costo real ni el EVM. | Llevar desde el primer sprint una hoja de horas semanal por integrante. |
| **Técnicas de Estimación** (Velocidad, duración, recursos) | Las historias se estimaron en puntos; el Sprint 3 comprometió 20 puntos. | La velocidad no se calculó, porque Jira y los documentos no coincidían (IMP-015). | Conciliar Jira con el backlog antes de cada cierre y calcular la velocidad solo con historias aceptadas. |
| **Procesos de Aseguramiento de Calidad** | Hubo cobertura superior al 90 %, pruebas de extremo a extremo en tres navegadores y un Quality Gate aprobado en SonarCloud. | Las historias pasaron a cierre sin cumplir toda la Definition of Done. Un análisis aprobado no garantizó la seguridad: Bandit y la revisión manual encontraron avisos reales. | Usar una lista de verificación de la Definition of Done por historia y combinar varias herramientas de análisis con revisión manual. |
| **Involucramiento de Interesados** (Stakeholders) | El representante del cliente participó en la revisión del 11/11/2026, y la encuesta SUS recogió la opinión de cinco usuarios. | Faltaron demostraciones presenciales y comentarios registrados del cliente. En la encuesta, el perfil declarado no se vinculó con la tarea realizada. | Programar con anticipación las demostraciones con el cliente y registrar en un acta las decisiones y comentarios. |
| **Gestión de Riesgos, Incidentes e Impedimentos** | Los impedimentos se registraron con identificador y seguimiento entre sprints, y se distinguieron de los riesgos. | El riesgo de falta de datos de tráfico se materializó sin respuesta efectiva, y algunos impedimentos quedaron abiertos varios sprints. | Revisar los riesgos principales en cada planificación y asignar una fecha límite para cerrar cada impedimento. |

## 2. Conclusiones de la Retrospectiva de Cierre

El proyecto entregó un PMV funcional y demostrable, con pedidos, entregas y rutas optimizadas aceptados, y con indicadores técnicos de calidad favorables. El aprendizaje principal es que implementar una funcionalidad no equivale a terminarla: la aceptación requiere revisión por un par, pruebas de los escenarios y validación con los interesados.

También se aprendió que cada métrica necesita su alcance, es decir, la herramienta, la versión y el entorno que la produjeron. En los primeros sprints se confundieron coberturas de distintas fuentes, y eso generó correcciones documentales.

Para futuros proyectos, se recomienda planificar desde el inicio el registro de horas, la fuente de datos externos y las sesiones con el cliente. Estos tres elementos fueron las principales brechas del cierre: el costo real, la integración con tráfico y la validación con el cliente.

[Retrospectiva del Sprint 1](../03%20Implementaci%C3%B3n/Sprint%201/04%20Retrospectiva%20del%20Sprint%20V_1_4_0.md) · [Sprint 2](../03%20Implementaci%C3%B3n/Sprint%202/04%20Retrospectiva%20del%20Sprint%20V_2_2_0.md) · [Sprint 3](../03%20Implementaci%C3%B3n/Sprint%2003/02%20Retrospectiva%20del%20Sprint%20V_1_3_0.md) · [Sprint 4](../03%20Implementaci%C3%B3n/Sprint%204/02%20Retrospectiva%20del%20Sprint%20V_1_0_0.md)
