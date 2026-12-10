# Modelo de Datos y Reglas de Cálculo — Control de Mermas Flexográfica

Este documento detalla la arquitectura de datos, entidades, relaciones, reglas operativas y lógica de cálculo del proyecto **Control de Mermas en Línea Flexográfica**, integrando el origen normalizado en **Excel** (`excel/Control_Mermas_Flexo_anonimizado.xlsx`) con su explotación analítica en **Power BI** (`powerbi/powerbiControlMermas.pbix`).

> **Contexto del dataset:** Los registros corresponden a un **piloto anonimizado de 5 días** (del 20 al 25 de noviembre de 2026), con clientes (`CLIENTE_255`, `CLIENTE_297`, etc.), operadores (`Operador A`, `Operador B`), supervisores (`Supervisor A`, etc.) y proveedores (`PROVEEDOR_A`, `PROVEEDOR_D`, etc.) anonimizados para proteger información confidencial.

---

## 1. Propósito y Granularidad del Modelo

El diseño separa la producción por boleta/orden de venta de los eventos individuales de merma para evitar duplicidades, mantener la trazabilidad y evaluar el desperdicio frente a los umbrales operativos definidos (`1.00 %` mínimo y `2.00 %` máximo).

| Nivel / Entidad | Grano (Qué representa una fila) | Rol en el Modelo |
| :--- | :--- | :--- |
| **Cabecera de producción (`00_PRODUCCION_OV` / `tbl_ProduccionOV`)** | Una boleta / orden de venta (`OV`) registrada | Contexto de boleta, fecha, turno, máquina, operador, supervisor, dimensiones, gramaje, consumo y merma agregada |
| **Detalle de mermas (`01_REGISTRO_MERMAS` / `tbl_RegistroMermas`)** | Un evento o registro de merma asociado a una boleta | Detalle de planchas mermadas, motivo, categoría, flujo (`Ingreso` / `Salida`) y kilogramos de merma |
| **Catálogos maestros (`02_CATALOGOS` y `03_TEST_PROVEEDOR`)** | Valores de referencia y parámetros de gramaje | Listas desplegables (`INDIRECT`), clasificación de motivos/flujos y gramaje por `Test_Proveedor` |
| **Cálculos y tablero Excel (`05_CALC` y `04_RESUMEN_ANALISIS`)** | Parámetros, agregaciones, rankings y control de calidad | Filtros (`p_Desde`, `p_Hasta`, `p_Maq`, `p_Min`, `p_Max`), KPIs en Excel y alertas de calidad de datos |

---

## 2. Arquitectura Cabecera / Detalle y Tablas

### 2.1. Origen en Excel (`Control_Mermas_Flexo_anonimizado.xlsx`)

- **`00_PRODUCCION_OV` (`tbl_ProduccionOV` — Cabecera):** Almacena **18 boletas** del piloto con `ID_Boleta` generado automáticamente a partir de fecha, OV, código de producto, cliente y turno (`TEXT(B3,"yymmdd")&"-"&CLEAN(H3)&"-T"&I3&"-"&UPPER(LEFT(TRIM(J3),4))&"-TR"&C3`). Incluye `Fecha`, `Turno`, `Proceso`, `Maquina`, `Operador`, `Supervisor`, `OV`, `Cod_Producto`, `Cliente`, `Test_Proveedor`, `Ancho_cm`, `Largo_cm`, `Planchas_Totales_Corrida`, `Area_m2`, `Gramaje_g_m2`, `Peso_Unit_kg`, `Consumo_Total_kg`, `Merma_Planchas_OV`, `Merma_kg_OV`, `Pct_Merma_OV` y `Planchas_Buenas_Est`.
- **`01_REGISTRO_MERMAS` (`tbl_RegistroMermas` — Detalle):** Registra **76 eventos de merma** enlazados mediante `ID_Boleta`, capturando `Motivo_Merma`, `Cant_Planchas`, `Justificacion` y `Obs_Maquina`, recuperando por fórmula (`INDEX/MATCH`) atributos de la boleta (`Fecha`, `Turno`, `Maquina`, `Operador`, `OV`, `Cliente`, `Test_Proveedor`, `Peso_Unit_kg`) y del catálogo de motivos (`Categoria_Merma` y `Flujo`), y calculando `Merma_kg` (`Cant_Planchas * Peso_Unit_kg`).
- **`02_CATALOGOS`:** Contiene las tablas estructuradas `tbl_Operadores`, `tbl_Supervisores`, `tbl_Maquinas`, `tbl_Motivos` (`Motivo`, `Categoria_Merma`, `Flujo`) y `tbl_Clientes` (`CLIENTE`) para validación de datos mediante listas desplegables (`INDIRECT`).
- **`03_TEST_PROVEEDOR` (`tbl_TestProveedor`):** Define `Test_Proveedor` a partir de `Tipo_Test` y `Proveedor`, asignando el `Gramaje_g_m2` de referencia utilizado en el cálculo de peso unitario y consumo.
- **`05_CALC` y `04_RESUMEN_ANALISIS`:** Centralizan los parámetros de control (`p_Desde`, `p_Hasta`, `p_Maq`, `p_Min` = `1 %`, `p_Max` = `2 %`), las agregaciones del periodo, el ranking de motivos/Pareto, la tendencia diaria, el ranking de boletas y los indicadores de calidad de datos.

### 2.2. Consumo en Power BI (`powerbiControlMermas.pbix`)

En Power BI, las tablas procedentes del libro anonimizado alimentan la vista de análisis y auditoría con:

- **Segmentadores:** `Rango de Fecha`, `Maquina` y `Operador`.
- **Tarjetas KPI:** `Total Boleta`, `Consumo Láminas (kg)`, `Merma Total (kg)` (con desglose de `Ingreso` y `Salida`), `% Merma Total` (con estado dinámico frente al rango `1 %–2 %`), `% Merma Ingreso`, `% Merma Salida`, `Exceso sobre máximo` y `Boletas sobre máximo`.
- **Visuales analíticos:** `% Merma Total Diario` (eje X categórico de fecha corta y líneas de referencia en `1.00 %` y `2.00 %`), `Pareto de Merma por Motivo` (`kg` y `% acumulado`), `Merma por Categoría y Flujo` (`Ingreso` vs. `Salida`) y la tabla de detalle de boletas con semáforo en `Estado Boleta`.

---

## 3. Relaciones y Cuidado de Cardinalidad

- **Enlace cabecera–detalle (`ID_Boleta`):** Relaciona `tbl_ProduccionOV` (una fila por boleta) con `tbl_RegistroMermas` (múltiples eventos de merma por boleta).
- **Enlace con catálogos:** `Motivo_Merma` asocia cada evento con `Categoria_Merma` y `Flujo` en `tbl_Motivos`, mientras que `Test_Proveedor` permite obtener `Gramaje_g_m2` desde `tbl_TestProveedor`.
- **Prevención de doble conteo:** Mantener separado el consumo en la cabecera (`Consumo_Total_kg` en `tbl_ProduccionOV`) y los eventos en el detalle (`Merma_kg` en `tbl_RegistroMermas`) evita sumar varias veces el consumo total de una boleta cuando tiene varios registros de merma.

---

## 4. Reglas de Negocio y Lógica de Cálculo

### 4.1. Flujos de Merma (`Ingreso` vs. `Salida`)

- **Ingreso:** Merma originada **antes de la operación de la flexográfica** (traslado, almacenamiento, corrugadora o laminadora). En el piloto completo suma **101.54 kg** (**≈ 38.84 %** del total de merma en 31 eventos).
- **Salida:** Merma generada **en la operación de la flexográfica** durante el proceso de impresión/conversión. En el piloto completo suma **159.90 kg** (**≈ 61.16 %** del total de merma en 45 eventos).

### 4.2. Umbrales de Control y `Estado Boleta`

El modelo evalúa el desempeño frente a un rango objetivo de **1.00 % (mínimo)** a **2.00 % (máximo)** sobre el consumo:

| Estado (`Estado Boleta`) | Condición sobre `% Merma` | Interpretación Operativa |
| :--- | :--- | :--- |
| **`BAJO`** | Menor a `1.00 %` | Por debajo del límite inferior del rango de referencia |
| **`PERMITIDO`** | Entre `1.00 %` y `2.00 %` | Dentro del rango permitido de operación |
| **`EXCEDE`** | Superior a `2.00 %` | Supera el límite máximo permitido; requiere revisión/acción correctiva |

### 4.3. Cálculos Clave y Métricas del Piloto (20 al 25 de noviembre de 2026)

- **Consumo y Merma totales:** En el piloto completo (**18 boletas**, **76 eventos**), el consumo asciende a **24,526.99 kg** (**≈ 24.53 t**) y la merma total a **261.44 kg** (**≈ 1.07 %** de merma global).
- **Pareto por motivo:** Los **5 motivos** con mayor impacto concentran **≈ 85.28 %** (`222.95 kg`) de la merma total, encabezados por *Descuadre de impresión* (**71.39 kg**), *Láminas sucias, polvo, mojadas* (**52.74 kg**) y *Calibración* (**38.61 kg**).
- **Exceso y boletas sobre el máximo:** Cuantifican los kilogramos que rebasan el `2.00 %` del consumo y las boletas fuera de límite. Por ejemplo, el `21/11/2026` la **`OV 70025`** (`261121-70025-T90000064-CLIE-TR1`) alcanzó **2.86 %** (`106.72 kg` sobre `3,729.43 kg`).

---

## 5. Control de Calidad de Datos, Supuestos y Evolución Futura

- **Control de calidad de datos (QA):** En Excel se verifica que las boletas tengan dimensiones y parámetros completos (`Ancho_cm`, `Largo_cm`, `Test_Proveedor`, `Planchas_Totales_Corrida`) para calcular consumo sin vacíos, y que las filas de `01_REGISTRO_MERMAS` cuenten con un `ID_Boleta` válido enlazado a `00_PRODUCCION_OV`.
- **Alcance del piloto:** Al corresponder a un piloto inicial de 5 días con datos anonimizados, no se reportan porcentajes de reducción frente a una línea base histórica previa.
- **Evolución posterior (Fase 2):** Replicar el cálculo del `% de merma` y el análisis de Pareto mediante consultas **SQL (PostgreSQL)** o scripts en **Python (`pandas`)** sobre el archivo anonimizado.