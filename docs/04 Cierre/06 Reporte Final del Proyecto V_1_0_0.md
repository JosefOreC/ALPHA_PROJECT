[⬅️ Volver al README Principal](../../README.md)

# Reporte Final del Proyecto (Final Project Report)

**Proyecto:** EcoLogística Lima – Optimizador de Rutas Sostenibles para DistriRápido S.A.C.  
**Fecha de cierre:** cierre técnico del 20/11/2026; el cierre administrativo queda pendiente de la sustentación final.  
**Versión:** 1.0.0

> Este reporte se elabora únicamente con la evidencia del repositorio. Los datos de costo real y de fechas reales por hito no están registrados; donde faltan, se indica de forma explícita y se completarán cuando el equipo los aporte.

## 1. Descripción General del Proyecto

EcoLogística Lima es un Producto Mínimo Viable (PMV) web para DistriRápido S.A.C., empresa que realiza más de 250 entregas diarias en Lima Metropolitana con 15 camionetas. El sistema gestiona pedidos, vehículos y conductores, genera rutas optimizadas, muestra los recorridos en un mapa y calcula indicadores ambientales, como la huella de CO₂. [Acta de constitución](../01%20Inicio/02.%20Acta%20de%20constituci%C3%B3n%20V_1_0_0.md).

El proyecto siguió un enfoque híbrido: una planificación predictiva de cinco hitos (H-01 a H-05) en 14 semanas y una ejecución adaptativa en cuatro sprints de Scrum. La solución usa React con TypeScript en el frontend, FastAPI en el backend y PostgreSQL con PostGIS como base de datos. El equipo estuvo integrado por cinco personas, bajo la dirección de Ore Campos, Josef Pablo.

## 2. Resumen de Desempeño

### 2.1 Alcance (Predictivo y Adaptativo)

**Objetivos y criterios de éxito:** el acta fija como criterios un PMV funcional y demostrable, al menos el 70 % de los requisitos RF-01 a RF-07, el algoritmo dentro de los tiempos establecidos, la seguridad y la calidad definidas, y la documentación disponible.

**Evidencia de cumplimiento:**

| Sprint | Alcance trabajado | Estado registrado |
|---|---|---|
| Sprint 1 (15/09 – 25/09/2026) | US-001 a US-004 y US-012: flota, pedidos y conductores. | Aceptación técnica y formal pendiente. [Revisión](../03%20Implementaci%C3%B3n/Sprint%201/03%20Revisi%C3%B3n%20del%20Sprint%20V_1_4_0.md) |
| Sprint 2 | Interfaz, mapa, sesiones, persistencia en PostgreSQL y administración. | Aceptación técnica y formal pendiente. [Revisión](../03%20Implementaci%C3%B3n/Sprint%202/03%20Revisi%C3%B3n%20del%20Sprint%20V_1_4_0.md) |
| Sprint 3 (10/10 – 30/10/2026) | US-010, US-011, EN-02 y EN-05 (20 puntos): reportes, CSV, seguridad y accesibilidad. | Aceptado con observaciones el 11/11/2026; los puntos se registran como provisionales. [Revisión](../03%20Implementaci%C3%B3n/Sprint%2003/01%20Revisi%C3%B3n%20del%20Sprint%20V_1_7_0.md) |
| Sprint 4 (cierre 20/11/2026) | US-003, US-004 y US-005: registro de pedidos, confirmación de entregas y rutas optimizadas. | 3 de 3 historias aceptadas por el líder del proyecto. [Acta](../03%20Implementaci%C3%B3n/Sprint%204/09%20Acta%20de%20revision%20y%20aceptacion%20V_1_0_0.md) |

Los siete requisitos funcionales tienen implementación en el código: flota, pedidos, rutas, mapa, dashboard, reportes y conductores. Sin embargo, solo las historias de los Sprints 3 y 4 cuentan con una decisión de aceptación registrada.

**Variaciones, causas y su impacto:** el PMV-3 completo (mapa, dashboard y tráfico: US-006 a US-009 y EN-04) no se declaró terminado en el Sprint 3 y pasó al Sprint 4, que priorizó el flujo de pedido, entrega y ruta. No se evidencian la integración con una fuente real de tráfico ni la reoptimización dinámica en menos de 30 segundos (OBJ-04). La causa principal fue que no se acordó una fuente de datos de tráfico y GPS (IMP-002). Por ello, el mapa y las rutas trabajan con datos sintéticos.

### 2.2 Calidad

**Requisitos y criterios de aceptación:** la Definition of Done exige una cobertura mínima de 80 % en el código nuevo, un análisis estático sin vulnerabilidades críticas, revisión por un par, verificación en preproducción, documentación de API y criterios Gherkin comprobados. [Criterios de calidad](../../development/calidad.md).

**Resultados de verificación y validación (corte del 20/11/2026, commit `64267bd`):** [Cierre técnico](../03%20Implementaci%C3%B3n/Sprint%204/08%20Cierre%20tecnico%20y%20trazabilidad%20V_1_0_0.md)

- Backend: 570 resultados de prueba sin errores ni fallos; cobertura de 93,57 % en líneas y 90,25 % en ramas.
- Frontend: cobertura de 97,03 % en líneas y 90,24 % en ramas.
- Pruebas de extremo a extremo: 12 de 12 aprobadas en Chromium, Firefox y WebKit.
- SonarCloud: Quality Gate aprobado, con 0 vulnerabilidades, 0 bugs y 0 code smells abiertos.
- Algoritmo de rutas: mediana de 3,5 s y máximo de 6,6 s para 150 pedidos y 15 vehículos, con datos sintéticos. Cumple el límite de 45 s de RNF-01. [Revisión del Sprint 3](../03%20Implementaci%C3%B3n/Sprint%2003/01%20Revisi%C3%B3n%20del%20Sprint%20V_1_7_0.md)
- Usabilidad: promedio SUS de 83,0 puntos con cinco participantes, por encima de la referencia de 68. [Informe de usabilidad](../03%20Implementaci%C3%B3n/Sprint%204/04%20Usabilidad%20V_1_0_0.md)
- Seguridad: la evaluación OWASP Top 10 2025 cubre las diez categorías, sin vulnerabilidades confirmadas. [OWASP](../03%20Implementaci%C3%B3n/Sprint%2003/04%20OWASP%20V_1_3_0.md)

**Requisitos eximidos o variaciones:**

- Lighthouse en la pantalla de Acceso superó el límite de TBT (167 ms frente a 85 ms). Se documentó como desviación, sin corrección (acción A-05).
- En el Sprint 3 quedaron sin completar la revisión por par (IMP-012) y la ejecución manual de los escenarios Gherkin (IMP-014).
- El algoritmo usa costos euclidianos y no es un solucionador VRPTW exacto.
- No hay mediciones de disponibilidad de 99,5 % (RNF-06) ni de escalabilidad a 1.000 pedidos y 50 vehículos (RNF-04).

### 2.3 Cronograma

| Hito / Entrega | Enfoque | Fecha Planificada | Fecha Real | Variación / Impacto |
|---|---|---|---|---|
| H-01 Inicio y análisis | Predictivo | Semanas 1-3 | Acta del 26/08/2026; planificación del 11/09/2026 | Fechas reales de cierre del hito no registradas. |
| H-02 Desarrollo inicial | Adaptativo | Semanas 4-7 | Sprint 1 (15/09 – 25/09) y Sprint 2 | El algoritmo básico se integró recién el 30/10/2026 (Sprint 3). |
| H-03 Integración | Adaptativo | Semanas 8-11 | Sprint 3 (10/10 – 30/10) | Mapa, dashboard y tráfico pasaron al Sprint 4. |
| H-04 Optimización y validación | Adaptativo | Semanas 12-14 | Sprint 4, cierre técnico el 20/11/2026 | Reoptimización dinámica no evidenciada. |
| H-05 Presentación final | Predictivo | Final del proyecto | Pendiente de la sustentación | — |

### 2.4 Costo

**Presupuesto aprobado (y rango de tolerancia):** USD 8.092 como subtotal de ejecución del equipo, más una reserva de contingencia de 12 % (USD 971,04), para un total de USD 9.063,04. [Presupuesto](../02%20Planificaci%C3%B3n/04%20Presupuesto%20del%20proyecto%20V_1_0_0.md). El monto de S/ 500.000 del acta corresponde a la inversión del cliente para un despliegue productivo, no al costo del equipo.

**Costo final real del proyecto:** no registrado. El equipo no llevó un registro de horas reales por integrante. Las herramientas de gestión y análisis se usaron en planes gratuitos (Jira, GitHub y SonarQube), según el presupuesto.

**Análisis de variaciones e impacto:** no se puede calcular sin el costo real. El análisis se completará en el reporte EVM cuando se disponga de las horas reales.

## 3. Resumen de Riesgos, Incidentes e Impedimentos

| ID / Descripción | Tipo (Riesgo/Incidente/Impedimento) | Impacto Real | Respuesta Aplicada |
|---|---|---|---|
| RSK-01 / IMP-003: el algoritmo no cumple los tiempos | Riesgo | No se materializó: 6,6 s como máximo frente a 45 s. | Heurística de inserción de menor costo con mejora 2-opt, medida con datos sintéticos. |
| RSK-02, RSK-03 / IMP-002: falta de fuente de tráfico, GPS y ETA | Riesgo materializado | Tráfico y reoptimización no demostrados con datos reales. | Generador de datos sintéticos, declarado como tal. |
| RSK-04: baja disponibilidad de interesados | Riesgo materializado | Revisiones sin comentarios del cliente; aceptación del Sprint 4 en revisión asíncrona. | Sesión breve con el representante del cliente el 11/11/2026 y acta de aceptación. |
| RSK-05 / IMP-013: vulnerabilidades de seguridad | Riesgo | 10 avisos B608, cabeceras ausentes y cookie sin `Secure`. | Correcciones integradas el 30/10 y el 11/11/2026; SonarCloud sin vulnerabilidades. |
| IMP-004, IMP-005, IMP-012: entregas sin revisión por par | Impedimento | Incumplimiento parcial de la Definition of Done. | Asignar revisor al abrir cada solicitud de integración. |
| IMP-006: persistencia sin validar | Impedimento | Retraso en la validación del Sprint 2. | Integración con PostgreSQL y PostGIS reales en las pruebas. |
| IMP-014: escenarios Gherkin sin ejecutar | Impedimento | Aceptación del Sprint 3 con observaciones. | Pruebas de extremo a extremo y comprobación manual en Render en el Sprint 4. |
| IMP-015: Jira y documentos no coincidían | Incidente | No se calculó la velocidad del Sprint 3. | Conciliación de los tickets 17, 18 y 22 en el Sprint 4. |
| A-05: Lighthouse fuera de límite | Incidente | TBT de 167 ms frente a 85 ms en Acceso. | Desviación documentada; sin corrección. |

[Registro de impedimentos](../03%20Implementaci%C3%B3n/Sprint%202/02%20Registro%20de%20Impedimentos%20V_1_6_0.md) · [Registro de riesgos](../02%20Planificaci%C3%B3n/03%20Registro%20de%20riesgos%20V_1_0_0.md).

## 4. Evaluación del Éxito y Cierre

**Satisfacción de los interesados (Stakeholders):** el líder del proyecto aceptó las tres historias del Sprint 4. El representante del cliente asistió a la revisión del 11/11/2026, pero no respaldó todavía la aceptación del Sprint 3. Los cinco participantes de la encuesta SUS dieron puntajes entre 80,0 y 92,5. No hay una encuesta formal de satisfacción del cliente.

**Satisfacción y reconocimiento del equipo:** los cinco integrantes participaron en las retrospectivas de los Sprints 1, 2 y 3. No existe un registro del estado de ánimo del equipo por sprint.

**Transición operativa y cierre administrativo:** la aplicación está desplegada en Render, con despliegue automático aprobado y 5 de 5 comprobaciones de salud correctas. El repositorio conserva el código, las guías técnicas y el paquete de evidencias del 20/11/2026. Quedan pendientes la reunión de cierre, el registro del costo real y la entrega formal al cliente.
