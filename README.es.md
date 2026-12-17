# The Kraft Heinz Company (KHC) | Modelo Financiero de 3 Estados (2026E–2030E)

> 🌐 Leer en [English](README.md)

## 1. Introducción y Alcance

Este documento describe la estructura, los supuestos clave de proyección (*drivers*) y los resultados del modelo financiero de tres estados para **The Kraft Heinz Company (NASDAQ: KHC)**. Este modelo fue desarrollado en **Excel** utilizando como fuente única de datos históricos el informe presentado ante la SEC ([**Annual Report Form 10-K 2025**](data/KHC_Annual_Report_10K_2025.pdf?raw=true), expresado en millones de dólares), abarcando los períodos **2023A–2025A** para `Income Statement` y `Cash Flow Statement`, y **2024A–2025A** para `Balance Sheet`. Su propósito es establecer los inductores y ajustes contables necesarios para proyectar los estados financieros de la empresa a cinco años (**2026E–2030E**) bajo un escenario base de normalización, cumpliendo con los estándares de **FP&A** y asegurando un cuadre dinámico del balance.

[📥 **Descargar el Modelo Financiero en Excel**](KHC_3-Statement_Financial_Model_2026E-2030E.xlsx?raw=true)

### Vistas del Modelo

![Income Statement](images/IS_preview.png)

![Balance Sheet](images/BS_preview.png)

![Cash Flow Statement](images/CF_preview.png)

---

## 2. Estructura del Modelo

Se implementó un modelo financiero integrado de tres estados, estructurado mediante `Schedules` lógicos y basado en inductores (*driver-based*) para proyectar el desempeño futuro a partir de tendencias históricas, métricas de eficiencia, parámetros regulatorios y ajustes de normalización:

- **Schedules:** Contiene los módulos operativos (`Net Sales`, `Cost of Products Sold`, `OpEx`, `Net Working Capital`), de capital, financiamiento e impuestos (`CapEx`, `D&A & PP&E`, `Debt & Interest`, `Tax Rate`), y de conciliación contable (`Retained Earnings`, `Other Cash Flow Items`, `Restricted Cash`).
- **Income Statement:** Proyecta la rentabilidad (desde `Net Sales` hasta `Net Income`) consolidando los impactos de los `Schedules` operativos y financieros.
- **Balance Sheet:** Refleja la posición financiera (activos, pasivos y patrimonio) integrando un control de cuadre dinámico (`Balance Check`).
- **Cash Flow Statement:** Concilia la utilidad neta con la generación real de caja mediante el método indirecto, aislando partidas no monetarias y requerimientos de capital.

---

## 3. Supuestos Clave de Proyección (Drivers)

- **Net Sales:** Proyección de ingresos por segmento a partir del crecimiento anual de ventas netas. Para el segmento `North America` se fijó un crecimiento *flat* (**0.00%**) para evitar arrastrar la contracción atípica del último año (`-4.90%`). Para los segmentos `International Developed Markets` (**0.11%**) y `Emerging Markets` (**1.77%**), se proyectó el último histórico, ya que sus valores son consistentes con la tasa de crecimiento natural propia de cada mercado.
- **Cost of Products Sold:** Costo directo (`COGS`) proyectado por segmento como porcentaje de ventas. Se aplica el último histórico (**66.69%**) para reflejar la estructura actual de costos directos de la empresa, considerando el impacto de la presión inflacionaria observada en **2025A** y manteniendo una postura conservadora ante la incertidumbre proyectada para el ejercicio **2026E** (p. 28 del 10-K).
- **OpEx:** Los gastos operativos recurrentes (`SG&A`, excluyendo deterioros) se proyectan como porcentaje de ventas aplicando el último histórico (**14.72%**) para mantener la estructura actual de gastos de la empresa y asegurar la consistencia entre la estabilización de los ingresos netos proyectados y la utilidad operativa. Por su carácter no recurrente, las pérdidas por deterioro de `Goodwill` e intangibles (**$9,306M** en **2025A**) y `Other expense/(income)` se proyectan en **$0**, normalizando el `Operating Income` a partir de **2026E**.
- **Net Working Capital:** Proyección de cuentas por cobrar (`DSO`: **33 días**), inventarios (`DIO`: **69 días**) y cuentas por pagar (`DPO`: **93 días**), ancladas al último histórico para reflejar el estado actual del ciclo de conversión de efectivo de la empresa, en relación con las medidas de optimización de inventario y extensión de plazos de pago a los proveedores (pp. 34 y 35 del 10-K), así como el aumento del riesgo futuro de cuentas incobrables y ciclos de cobro más largos (p. 14 del 10-K). Para su cálculo se asume un año comercial de **360 días** que promedia los cierres de año fiscal (52/53 semanas) por parte de la empresa. Respecto de los gastos anticipados (**1.00%**) y marketing devengado (**2.95%**), se proyectaron como porcentaje de ventas usando promedios históricos para vincularlos, por su naturaleza operativa, al nivel de actividad de la empresa.
- **CapEx, D&A & PP&E:** Proyectados como porcentaje de ventas, usando promedios históricos (**3.66%** y **3.72%**, respectivamente) para suavizar tanto la disminución atípica en inversión de bienes de capital como el aumento atípico en su depreciación dados en el año **2025A**. El `PP&E` suma el `CapEx` y resta la `D&A` en el *roll-forward* para trasladar el saldo neto correcto al `Balance Sheet`.
- **Debt & Interest:** Para la proyección de la deuda total (corriente y no corriente) de la empresa, se asume en el *roll-forward* un refinanciamiento del **100%** (*roll-over*), ante el vencimiento en junio de 2026 de **$1,900M** en notas *senior* (p. 36 del 10-K), registrando emisiones y repagos simétricos por dicho monto. Para el resto del período se registra una proyección en cero, manteniendo estable la estructura de capital (**$21,219M**). Para su desglose en el balance, se mantuvo constante el último histórico del **8.99%** correspondiente a la porción de corto plazo sobre la deuda total. Asimismo, la tasa de interés implícita (**4.61%**) se mantuvo estable para proyectar el gasto por intereses (**$978M**). Los ajustes contables (efectos `FX` y otras partidas no monetarias) se proyectaron en cero para evitar fluctuaciones irreales. Los intereses por pagar (**30.15%**) se proyectaron como porcentaje normalizado del gasto por intereses.
- **Tax Rate:** Ante la volatilidad histórica de la tasa impositiva efectiva, se utilizó la tasa impositiva estatutaria de EE. UU. (**21.00%**) reportada por la empresa (p. 73 del 10-K) para calcular la provisión de impuestos.
- **Retained Earnings:** El saldo proyectado en el *roll-forward* alimenta directamente las ganancias retenidas en el `Balance Sheet`. Los dividendos declarados de acciones ordinarias proceden de los históricos proporcionados por la empresa en el estado consolidado del patrimonio (p. 54 del 10-K) y se proyectan constantes en **$1,906M** anuales (anclados al total declarado en **2025A**). Dado que la utilidad neta anual estimada supera el dividendo del ejercicio, se asume el cargo total dentro del *roll-forward* de utilidades retenidas, reduciendo progresivamente el déficit acumulado sin proyectar nuevos cargos por retorno de capital (`APIC`) como el registrado en **2025A**.
- **Other Cash Flow Items:** Las cuentas secundarias no monetarias, de inversión y de financiamiento se agruparon como ajustes (*historical plugs*) en los años históricos y se proyectan en **$0** desde **2026E**, purificando el flujo proyectado de partidas atípicas o no operativas. En `Other NWC items`, el modelo registra únicamente un ajuste de transición de **`-$11M`** en **2026E** (que refleja la variación de `Interest payable` por `-$3M` y la baja de `Liabilities held for sale` por `-$8M`) y se normaliza en **$0** a partir de **2027E**.
- **Restricted Cash:** El año base **2025A** presentaba un descalce de **$329M** entre el saldo final del `Cash Flow Statement` y el efectivo líquido del `Balance Sheet`. Esta diferencia se identificó como efectivo restringido producto de un saldo remanente consolidado de fondos para el pago de beneficios médicos de los empleados mediante fideicomisos. Este saldo se registró al cierre del año fiscal en otros activos corrientes (**$164M**) y no corrientes (**$165M**) en el `Balance Sheet` (p. 88 del 10-K) y se concilió en el saldo final del `Cash Flow Statement` (p. 57 del 10-K). Para integrar el modelo, se incorporó este concepto como un anexo constante (*flat*) desde **2026E** y se restó directamente del saldo final del flujo, absorbiendo el desbalance y garantizando un cuadre exacto.

---

## 4. Resultados Clave de la Proyección (2026E–2030E)

- **Ingresos y rentabilidad operativa:** `Net Sales` avanza de **$24,942M** (**2025A**) a **$25,220M** (**2030E**). Al normalizar los cargos no recurrentes por deterioro, `Operating Income` pasa de **-$4,669M** (**2025A**) a estabilizarse entre **$4,647M** y **$4,689M**, mientras que `Net Income` se recupera a un rango de **$2,898M–$2,931M** anuales.
- **Generación de caja y liquidez:** El modelo proyecta un `Operating Cash Flow` de **$3,793M–$3,868M** anuales (equivalente a un `Free Cash Flow` de **$2,878M–$2,945M** tras descontar `CapEx`), suficiente para cubrir los dividendos anuales (**$1,906M**) sin nueva deuda neta y elevar `Cash and cash equivalents` de **$2,615M** (**2025A**) a **$7,694M** (**2030E**).
- **Recuperación patrimonial y cuadre del balance:** La retención neta de utilidades revierte el déficit de `Retained Earnings` desde **-$4,629M** (**2025A**) hasta terreno positivo en **2030E** (**$415M**), impulsando `Total Equity` de **$41,777M** a **$46,821M** con `Balance Check = OK` en toda la serie proyectada.

---

### Disclaimer

Este modelo tiene fines estrictamente informativos y de demostración para portafolio. No constituye asesoría financiera ni recomendación de inversión sobre The Kraft Heinz Company (KHC). Las proyecciones representan estimaciones hipotéticas basadas en datos históricos públicos. El autor no asume responsabilidad alguna por el uso de este material.
