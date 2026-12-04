[← Volver al README principal](../../README.md)

# Tablero de control híbrido

**Proyecto:** EcoLogística Lima · **Corte técnico:** 20/11/2026 (Lima) · **Edición documental:** 1.2.0

El equipo sigue seis indicadores vinculados a decisiones de alcance, aceptación y calidad. Actualizamos los indicadores de gestión al cierre de cada iteración y los de calidad tras cada serie comparable. Dirección usa el tablero para decidir el cierre. QA y responsables técnicos usan la serie de latencia para orientar la revisión.

| Indicador | Enfoque y frecuencia | Estado | Resultado y decisión |
|---|---|---|---|
| Hitos H-02 a H-04 | Predictivo · por iteración | 🟡 Ámbar | El algoritmo se integró en Sprint 3 y el trabajo de integración continuó en Sprint 4. Dirección debe conciliar las fechas reales por hito. |
| Desempeño financiero del caso de curso | Predictivo · por corte financiero | 🟡 Ámbar | SPI 0,951 y CPI 0,940. El costo a la conclusión de USD 8.634,88 se mantiene dentro del presupuesto total con reserva. |
| Aceptación Sprint 4 | Adaptativo · por revisión | 🟢 Verde | Cerramos las tres historias aceptadas por el líder (21 puntos). En Render verificamos el recorrido completo con el pedido S4-02. [Resultado de la demostración](evidencias/README.md#resultado-verificado-en-render). |
| Pruebas E2E remotas | Técnico · por versión candidata | 🟢 Verde | 12 de 12 casos aprobados en el corte remoto. |
| Salud en corrida independiente | Técnico · por ejecución | 🔴 Rojo | 6.202,893 ms en una consulta con umbral de 500 ms. Conservamos la muestra y la repetición de QA como ejecuciones distintas. |
| Latencia del listado de pedidos | Técnico · por despliegue y diagnóstico | 🟡 Ámbar | Medianas posteriores por debajo de 500 ms. Las series de la versión optimizada aún contienen muestras fuera del umbral. |

Verde indica criterio comprobado, ámbar indica evidencia parcial, rojo indica incumplimiento observado y blanco indica ausencia de datos suficientes para medir el indicador.

## Tendencia observada de latencia en Render

```mermaid
xychart-beta
    title "Pedidos en Render · mediana y umbral (ms)"
    x-axis ["Inicial", "Diagnóstico", "Optimizada A", "Optimizada B"]
    y-axis "ms" 0 --> 900
    bar [818.116, 378.870, 383.634, 312.896]
    line [500, 500, 500, 500]
```

| Serie | Mediana (ms) | Máxima (ms) | Respuestas inferiores a 500 ms |
|---|---:|---:|---:|
| [Inicial](../03%20Implementaci%C3%B3n/Sprint%204/evidencias/inspeccion05/latencia-render.csv) | 818,116 | 952,629 | 0/5 |
| [Diagnóstico](../03%20Implementaci%C3%B3n/Sprint%204/evidencias/inspeccion05/latencia-render-diagnostico.csv) | 378,870 | 421,015 | 5/5 |
| [Optimizada A](../03%20Implementaci%C3%B3n/Sprint%204/evidencias/inspeccion05/latencia-render-optimizada-2.csv) | 383,634 | 693,430 | 4/5 |
| [Optimizada B](../03%20Implementaci%C3%B3n/Sprint%204/evidencias/inspeccion05/latencia-render-cierre.csv) | 312,896 | 883,707 | 3/5 |

Cada mediana usa las cinco respuestas autenticadas válidas del listado. La mejora de la mediana se mantuvo en las series posteriores. El máximo de la segunda serie optimizada muestra que seguimos expuestos a picos. QA registra entorno, versión y tiempo por solicitud para distinguir regresiones de variación de red o entorno.

## Tendencia financiera del caso de curso

```mermaid
xychart-beta
    title "Valor y costo acumulados por hito"
    x-axis ["H-03", "H-04"]
    y-axis "USD" 0 --> 9000
    line [6360.57, 8092]
    line [5800, 7692]
    line [6122, 8187]
```

| Corte | PV (USD) | EV (USD) | AC (USD) | SPI | CPI | CSI (SPI × CPI) |
|---|---:|---:|---:|---:|---:|---:|
| H-03 | 6.360,57 | 5.800,00 | 6.122,00 | 0,912 | 0,947 | 0,864 |
| H-04 | 8.092,00 | 7.692,00 | 8.187,00 | 0,951 | 0,940 | 0,893 |

Las líneas siguen el orden PV, EV y AC. El SPI mejoró en el último periodo al cerrar el incremento, mientras el CPI bajó de 0,947 a 0,940. El [reporte EVM](03%20Reporte%20de%20An%C3%A1lisis%20de%20Valor%20Ganado%20-%20EVM%20V_1_0_0.md) documenta los paquetes y las horas. Los [radiadores de aceptación](05%20Radiadores%20de%20Informaci%C3%B3n%20V_1_0_0.md) muestran los puntos del lote del Sprint 4.

[Cierre técnico del Sprint 4](../03%20Implementaci%C3%B3n/Sprint%204/08%20Cierre%20tecnico%20y%20trazabilidad%20V_1_0_0.md) · [Acta de aceptación](../03%20Implementaci%C3%B3n/Sprint%204/09%20Acta%20de%20revision%20y%20aceptacion%20V_1_0_0.md).
