[← Volver al README principal](../../README.md)

# Reporte de estado del proyecto

**Proyecto:** EcoLogística Lima · **Corte técnico:** 20/11/2026 (Lima) · **Edición documental:** 1.2.0

| Dimensión | Situación al corte |
|---|---|
| Alcance | Cerramos el incremento de registro de pedidos (US-003), confirmación de entrega (US-004) y generación de rutas (US-005), con aceptación del líder. En Render aprobamos una ruta de dos pedidos y verificamos la confirmación del pedido S4-02 desde ambos perfiles. [Acta de aceptación](../03%20Implementaci%C3%B3n/Sprint%204/09%20Acta%20de%20revision%20y%20aceptacion%20V_1_0_0.md) · [Resultado de la demostración](evidencias/README.md#resultado-verificado-en-render). |
| Calidad | Verificamos 12 de 12 pruebas de extremo a extremo en la ejecución remota. En otra corrida una consulta de salud excedió su umbral. En Render, la mediana del listado de Pedidos bajó de 818,116 ms a 312,896 ms entre la serie inicial y la última serie optimizada. En esta última, 3 de 5 respuestas quedaron bajo 500 ms. [Cierre técnico del Sprint 4](../03%20Implementaci%C3%B3n/Sprint%204/08%20Cierre%20tecnico%20y%20trazabilidad%20V_1_0_0.md) · [Tablero híbrido](04%20Tableros%20de%20Control%20-%20H%C3%ADbridos%20V_1_0_0.md). |
| Cronograma | El algoritmo básico, previsto para H-02, aparece integrado el 30/10 en el Sprint 3. El alcance completo de integración del tercer incremento pasó al Sprint 4. El cierre técnico se registró el 20/11. Sin fechas de cierre por hito ni ruta crítica actualizada, el impacto en días queda indeterminado. [Acta de constitución](../01%20Inicio/02.%20Acta%20de%20constituci%C3%B3n%20V_1_0_0.md) · [Reporte final](06%20Reporte%20Final%20del%20Proyecto%20V_1_0_0.md). |
| Costos | Cerramos el análisis financiero del caso de curso con un PV de USD 8.092,00, un EV de USD 7.692,00 y un AC de USD 8.187,00. El costo a la conclusión es de USD 8.634,88 ante un presupuesto total con reserva de USD 9.063,04. [Análisis de valor ganado](03%20Reporte%20de%20An%C3%A1lisis%20de%20Valor%20Ganado%20-%20EVM%20V_1_0_0.md). |
| Próximo hito | Sustentación H-05 programada para el 4/12/2026 a las 15:40, hora de Lima. Preparamos el acta y el recorrido funcional. La decisión del evaluador se incorporará después de la sesión. [Acta de entrega y cierre](evidencias/acta-entrega-h05.md). |
| Riesgos e incidentes | La respuesta lenta de salud en una ejecución y las brechas de alcance requieren seguimiento. Se conserva el resultado de la corrida afectada, la serie separada y la evidencia de aceptación de las tres historias. [Cierre técnico del Sprint 4](../03%20Implementaci%C3%B3n/Sprint%204/08%20Cierre%20tecnico%20y%20trazabilidad%20V_1_0_0.md). |

Dirección coordina la sustentación y registra el resultado de la entrega. QA vincula cada criterio con la prueba correspondiente y conserva los resultados por versión. [Evidencias y recorrido de sustentación](evidencias/README.md).
