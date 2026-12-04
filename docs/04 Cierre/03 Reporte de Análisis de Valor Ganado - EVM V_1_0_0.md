[← Volver al README principal](../../README.md)

# Reporte de análisis de valor ganado (EVM)

**Proyecto:** EcoLogística Lima · **Corte técnico:** 20/11/2026 (Lima) · **Versión:** V_1_0_0

**Estado:** línea base presupuestaria referencial identificada. El registro disponible no permite calcular el desempeño monetario.

## Presupuesto de referencia

El presupuesto académico modela 700 horas y contiene USD 7.980,00 de personal, USD 12,00 de herramientas y USD 100,00 de infraestructura. El subtotal es USD 8.092,00. La reserva de contingencia es USD 971,04 (12 % del subtotal), para un total de **USD 9.063,04**. Este total es el presupuesto de referencia hasta la conclusión (BAC) del modelo académico. No consta una distribución aprobada de ese monto por periodo y entregable. [Presupuesto académico](../02%20Planificaci%C3%B3n/04%20Presupuesto%20del%20proyecto%20V_1_0_0.md).

## Comparación por periodo

| Métrica | Periodo actual | Acumulado actual | Acumulado anterior | Dato necesario |
|---|---|---|---|---|
| Valor planificado (PV) | Sin cálculo | Sin cálculo | Sin cálculo | Presupuesto del trabajo programado por paquete y fecha de corte. |
| Valor ganado (EV) | Sin cálculo | Sin cálculo | Sin cálculo | Valor presupuestado de los paquetes completados y criterio documentado para reconocerlo. |
| Costo real (AC) | Sin registro | Sin registro | Sin registro | Horas reales valorizadas por rol y gastos atribuibles a cada periodo. |

El corte técnico acredita tres historias aceptadas; el acta permite identificar qué trabajo fue aceptado. Para convertirlo en valor ganado se necesitan sus importes presupuestados. [Acta de aceptación](../03%20Implementaci%C3%B3n/Sprint%204/09%20Acta%20de%20revision%20y%20aceptacion%20V_1_0_0.md).

## Indicadores y proyección

| Indicador | Fórmula | Interpretación |
|---|---|---|
| Variación del cronograma (SV) | EV − PV | Diferencia monetaria entre trabajo ganado y planificado. |
| Variación del costo (CV) | EV − AC | Diferencia entre valor ganado y costo incurrido. |
| Índice de cronograma (SPI) | EV / PV | Menor que 1 indica avance por debajo de lo planificado. |
| Índice de costo (CPI) | EV / AC | Menor que 1 indica que el costo supera el valor ganado. |
| Avance planificado, ganado y gasto | PV / BAC, EV / BAC, AC / BAC | Expresar los cocientes en porcentaje. |
| EAC según eficiencia de costo | BAC / CPI | Si se espera que la eficiencia de costo observada continúe. |
| EAC según costo y cronograma | BAC / (CPI × SPI) | Si ambos desempeños afectan el costo del conjunto. |
| EAC desde el costo incurrido | AC + (BAC − EV) / (CPI × SPI) | Aplica ambos índices al trabajo presupuestado que falta. |

Los resultados y la selección de una fórmula de EAC quedan sin determinar hasta recuperar los datos. Antes de calcular, conciliar los importes y las fechas con el presupuesto, los hitos y la aceptación, y comprobar que los denominadores estén disponibles y sean distintos de cero.
