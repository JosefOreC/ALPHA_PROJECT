[⬅️ Volver al README Principal](../../README.md)

# Reporte Final del Proyecto (Final Project Report)

**Proyecto:** EcoLogística Lima – Optimizador de Rutas Sostenibles para DistriRápido S.A.C.

**Cierre técnico:** 20/11/2026 · **Sustentación H-05:** 04/12/2026 a las 15:40, hora de Lima · **Edición documental:** 1.2.0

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

Implementamos funciones de flota, pedidos, rutas, mapa, dashboard, reportes y conductores. Tenemos decisión de aceptación registrada para historias de los Sprints 3 y 4. Evaluamos el cumplimiento por criterio y por el alcance de cada revisión.

**Variaciones de alcance.** El PMV-3 (mapa, dashboard y tráfico) continuó en el Sprint 4. Priorizamos el flujo de pedido, ruta y entrega. La falta de una fuente acordada de tráfico y GPS (IMP-002) impidió validar la reoptimización dinámica en menos de 30 segundos (OBJ-04 y RNF-004). La planificación operativa dispone de un proveedor vial para la geometría y el cálculo del recorrido. [Requisitos no funcionales](../01%20Inicio/07.%20Requisitos%20no%20funcionales%20V_1_0_0.md) · [Arquitectura de rutas y evidencia](../03%20Implementaci%C3%B3n/Sprint%204/evidencias/ruta-demo-lima/README.md).

**Demostración funcional cerrada.** El 20/11/2026 registramos dos pedidos en Render, aprobamos una ruta con ambos pedidos, despachamos el S4-02 y confirmamos la entrega. En Planificación comprobamos el estado «Entregado» y la confirmación de las 09:15. En «Mi ruta» el conductor vio **1 de 2 paradas entregadas**. Estos pasos respaldan el incremento aceptado. [Resultado de la demostración](evidencias/README.md#resultado-verificado-en-render).

### 2.2 Calidad

**Requisitos y criterios de aceptación:** la Definition of Done exige una cobertura mínima de 80 % en el código nuevo, un análisis estático sin vulnerabilidades críticas, revisión por un par, verificación en preproducción, documentación de API y criterios Gherkin comprobados. [Criterios de calidad](../../development/calidad.md).

**Resultados de verificación y validación (corte del 20/11/2026, commit `64267bd`):** [Cierre técnico](../03%20Implementaci%C3%B3n/Sprint%204/08%20Cierre%20tecnico%20y%20trazabilidad%20V_1_0_0.md)

- Backend: 570 resultados de prueba sin errores ni fallos; cobertura de 93,57 % en líneas y 90,25 % en ramas.
- Frontend: cobertura de 97,03 % en líneas y 90,24 % en ramas.
- Pruebas de extremo a extremo: 12 de 12 aprobadas en Chromium, Firefox y WebKit en la ejecución remota. Otra corrida registró 11 de 12 por una consulta de salud fuera del umbral.
- SonarCloud: Quality Gate aprobado, con 0 vulnerabilidades, 0 bugs y 0 code smells abiertos.
- Algoritmo de rutas: mediana de 3,5 s y máximo de 6,6 s en el banco de pruebas de 150 pedidos y 15 vehículos, con un límite de 45 s según RNF-001. La demostración en Render registró 2,14 s para la propuesta de dos pedidos. [Revisión del Sprint 3](../03%20Implementaci%C3%B3n/Sprint%2003/01%20Revisi%C3%B3n%20del%20Sprint%20V_1_7_0.md) · [Resultado de la demostración](evidencias/README.md#resultado-verificado-en-render).
- Usabilidad: promedio SUS de 83,0 puntos con cinco participantes, por encima de la referencia de 68. [Informe de usabilidad](../03%20Implementaci%C3%B3n/Sprint%204/04%20Usabilidad%20V_1_0_0.md)
- Seguridad: la evaluación OWASP Top 10 2025 cubre las diez categorías, sin vulnerabilidades confirmadas. [OWASP](../03%20Implementaci%C3%B3n/Sprint%2003/04%20OWASP%20V_1_3_0.md)

**Requisitos eximidos o variaciones:**

- Lighthouse en la pantalla de Acceso superó el límite de TBT (167 ms frente a 85 ms). Se documentó como desviación, sin corrección (acción A-05).
- En el Sprint 3 quedaron sin completar la revisión por par (IMP-012) y la ejecución manual de los escenarios Gherkin (IMP-014).
- La planificación vial utiliza una heurística sobre una matriz de tiempos y distancias de recorrido. Los indicadores de distancia, emisiones y ventana de la propuesta corresponden al recorrido calculado. En Render, el 100 % en ventana correspondió a la propuesta. La confirmación del pedido S4-02 se registró antes del inicio de su ventana. [Resultado de la demostración](evidencias/README.md#resultado-verificado-en-render).
- La disponibilidad anual de 99,5 % (RNF-003) y la capacidad objetivo de 1.000 pedidos y 50 vehículos (RNF-006) quedan sin verificar a la escala especificada. Las comprobaciones de salud del despliegue acreditan las respuestas observadas en ese sondeo.

### 2.3 Cronograma

| Hito / Entrega | Enfoque | Fecha Planificada | Fecha Real | Variación / Impacto |
|---|---|---|---|---|
| H-01 Inicio y análisis | Predictivo | Semanas 1-3 | Acta del 26/08/2026; planificación del 11/09/2026 | Fechas reales de cierre del hito no registradas. |
| H-02 Desarrollo inicial | Adaptativo | Semanas 4-7 | Sprint 1 (15/09 – 25/09) y Sprint 2 | El algoritmo básico se integró recién el 30/10/2026 (Sprint 3). |
| H-03 Integración | Adaptativo | Semanas 8-11 | Sprint 3 (10/10 – 30/10) | Mapa, dashboard y tráfico pasaron al Sprint 4. |
| H-04 Optimización y validación | Adaptativo | Semanas 12-14 | Sprint 4, cierre técnico el 20/11/2026 | Reoptimización dinámica no evidenciada. |
| H-05 Presentación final | Predictivo | 04/12/2026 a las 15:40, hora de Lima | Sesión programada | El resultado se registrará en el [acta de entrega y cierre](evidencias/acta-entrega-h05.md). |

### 2.4 Costo

**Presupuesto del proyecto.** Contemplamos USD 8.092,00 de ejecución y una reserva del 12 % (USD 971,04), para un total de USD 9.063,04. [Presupuesto](../02%20Planificaci%C3%B3n/04%20Presupuesto%20del%20proyecto%20V_1_0_0.md).

**Resultado financiero del caso de curso.** Al H-04, el costo incurrido alcanzó USD 8.187,00 ante un presupuesto de ejecución de USD 8.092,00. Reconocimos USD 7.692,00 de valor ganado. El costo a la conclusión es de USD 8.634,88, con un margen de USD 428,16 frente al presupuesto con reserva. El alcance aceptado en el Sprint 4 comprende 21 puntos. [Análisis EVM](03%20Reporte%20de%20An%C3%A1lisis%20de%20Valor%20Ganado%20-%20EVM%20V_1_0_0.md).

## 3. Resumen de Riesgos, Incidentes e Impedimentos

| ID / Descripción | Tipo (Riesgo/Incidente/Impedimento) | Impacto Real | Respuesta Aplicada |
|---|---|---|---|
| RSK-01 / IMP-003: el algoritmo no cumple los tiempos | Riesgo | El máximo registrado en el banco de pruebas fue 6,6 s frente a 45 s. | Aplicamos la heurística de inserción de menor costo con mejora 2-opt y verificamos el tiempo de respuesta. |
| RSK-02, RSK-03 / IMP-002: falta de fuente de tráfico, GPS y ETA | Riesgo materializado | Reoptimización dinámica pendiente de validación. | Cerramos la planificación vial y mantenemos la integración de la fuente de tráfico en seguimiento. |
| RSK-04: baja disponibilidad de interesados | Riesgo materializado | Revisiones sin comentarios del cliente; aceptación del Sprint 4 en revisión asíncrona. | Sesión breve con el representante del cliente el 11/11/2026 y acta de aceptación. |
| RSK-05 / IMP-013: vulnerabilidades de seguridad | Riesgo | 10 avisos B608, cabeceras ausentes y cookie sin `Secure`. | Correcciones integradas el 30/10 y el 11/11/2026; SonarCloud sin vulnerabilidades. |
| IMP-004, IMP-005, IMP-012: entregas sin revisión por par | Impedimento | Incumplimiento parcial de la Definition of Done. | Asignar revisor al abrir cada solicitud de integración. |
| IMP-006: persistencia sin validar | Impedimento | Retraso en la validación del Sprint 2. | Integración con PostgreSQL y PostGIS reales en las pruebas. |
| IMP-014: escenarios Gherkin sin ejecutar | Impedimento | Aceptación del Sprint 3 con observaciones. | Pruebas de extremo a extremo y comprobación manual en Render en el Sprint 4. |
| IMP-015: Jira y documentos no coincidían | Incidente | No se calculó la velocidad del Sprint 3. | Conciliación de los tickets 17, 18 y 22 en el Sprint 4. |
| A-05: Lighthouse fuera de límite | Incidente | TBT de 167 ms frente a 85 ms en Acceso. | Desviación documentada; sin corrección. |

[Registro de impedimentos](../03%20Implementaci%C3%B3n/Sprint%202/02%20Registro%20de%20Impedimentos%20V_1_6_0.md) · [Registro de riesgos](../02%20Planificaci%C3%B3n/03%20Registro%20de%20riesgos%20V_1_0_0.md).

## 4. Evaluación del Éxito y Cierre

| Dimensión del éxito | Resultado de nuestro equipo | Condición de cierre |
|---|---|---|
| Aceptación del incremento | El líder aceptó las tres historias del Sprint 4. El representante del cliente dejó observaciones en la revisión del Sprint 3. | Registrar la decisión del evaluador sobre la entrega académica en el [acta H-05](evidencias/acta-entrega-h05.md). |
| Usabilidad y satisfacción | La encuesta SUS obtuvo un promedio de 83,0/100 con cinco participantes, con resultados entre 80,0 y 92,5. El equipo conserva observaciones de retrospectiva. | Recoger una valoración formal del cliente y registrar la evaluación del equipo en su propio corte. |
| Transición operativa | Dejamos un despliegue automático comprobado en Render, cinco respuestas de salud correctas y guías de arranque, operación y pruebas. | Validar versión, responsable de continuidad, accesos de entrega y observaciones en el acta correspondiente. |
| Cierre administrativo | Consolidamos los reportes, el análisis financiero del caso y el paquete de entrega. La sustentación está programada para el 4/12/2026 a las 15:40, hora de Lima. | Incorporar al acta la hora efectiva de la presentación, la decisión del evaluador y las observaciones de entrega. |

El [recorrido de sustentación](evidencias/README.md) reúne la evidencia por competencia, la prueba de aceptación del producto y las funciones asignadas a los cinco integrantes.
