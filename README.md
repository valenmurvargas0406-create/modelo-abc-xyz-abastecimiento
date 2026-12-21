# 📦 Modelo de Segmentación ABC-XYZ y Política de Abastecimiento (DistriAndes)

<img width="964" height="542" alt="Captura de pantalla 2026-12-21 070048" src="https://github.com/user-attachments/assets/a2aece45-5a7d-4ce2-9e7e-6e4d5e11cb18" />

## 🎯 Objetivo del Proyecto
Optimizar la gestión de inventarios y el capital de trabajo de un catálogo de **25 SKUs** mediante la clasificación combinada **Pareto (ABC)** y **variabilidad de demanda (XYZ)**, estableciendo niveles dinámicos de Stock de Seguridad, Punto de Reorden (ROP) y alertas de sobrestock para la toma de decisiones gerenciales.

## ⬇️ Entregables del Proyecto
* 📊 **[Abrir / Descargar Modelo Excel ABC-XYZ (.xlsx)](Modelo_ABC_XYZ_Valentina.xlsx)** — Base de datos con fórmulas dinámicas, cálculo de SS, ROP y semáforo operativo.
* 📈 **[Abrir / Descargar Dashboard Power BI (.pbix)](Dashboard_ABC_XYZ_DistriAndes.pbix)** — Proceso ETL en Power Query, tabla de medidas DAX y visualización interactiva.

## 📊 Hallazgos Principales y Diagnóstico de Negocio
* **Valor Total del Inventario Actual:** `$1.096.381.100 COP`.
* **Consumo Total Trimestral:** `$1.618.701.600 COP`.
* **Salud del Inventario (Promedio DOH: 78,69 días):**
  * **13 SKUs (52%)** en estado **ÓPTIMO**.
  * **12 SKUs (48%)** en **SOBRE STOCK** (superando la política de 60 días de inventario disponible).
* **Focos Críticos de Liquidez:** La categoría **Ropa** concentra `$223 millones COP` en sobrestock. A nivel de referencia, destacan **SKU-022** (`268,59 días`) y **SKU-017** (`173,13 días`), sobre los cuales se recomienda frenar órdenes de reposición y ejecutar planes de evacuación comercial.

## 🛠️ Metodología Técnica Aplicada
* **Excel / Google Sheets:**
  * **Segmentación ABC:** Porcentaje acumulado del valor de consumo (`A`: 0–80%, `B`: 80–95%, `C`: 95–100%).
  * **Segmentación XYZ:** Coeficiente de Variación $CV = \frac{\sigma}{\mu}$ (`X`: < 0.25, `Y`: 0.25–0.50, `Z`: > 0.50).
  * **Stock de Seguridad (SS):** $SS = Z \times \sigma_{\text{diaria}} \times \sqrt{\text{Lead Time}}$ con factores de servicio diferenciados ($Z_A = 1.65$, $Z_B = 1.28$, $Z_C = 0.84$).
  * **Punto de Reorden (ROP):** $ROP = (\text{Consumo Diario} \times \text{Lead Time}) + SS$.
* **Power BI & DAX:** Limpieza de datos en Power Query, creación de tabla dedicada `_Medidas` y uso de funciones iteradoras y de contexto (`SUM`, `AVERAGE`, `SUMX`, `CALCULATE`, `COUNTROWS`).
