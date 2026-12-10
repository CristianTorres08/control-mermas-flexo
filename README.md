# Control de Mermas en Línea Flexográfica — Excel y Power BI

[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=flat-square&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Excel](https://img.shields.io/badge/Microsoft%20Excel-Data%20Model%20%26%20QA-217346?style=flat-square&logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/excel)
[![Datos](https://img.shields.io/badge/Dataset-Piloto%20Anonimizado%20(5%20d%C3%ADas)-0F172A?style=flat-square)](#alcance-y-privacidad-de-datos)

Sistema integral de registro, control de calidad y análisis de mermas de producción para una línea de impresión flexográfica y conversión. El proyecto abarca desde la normalización de datos en **Excel** mediante un modelo relacional cabecera/detalle hasta la construcción de un dashboard ejecutivo y de auditoría en **Power BI**.

> **Alcance y privacidad de datos:** Este repositorio utiliza un **dataset anonimizado de un piloto operativo de 5 días** (del 20 al 25 de noviembre de 2026). Los nombres de clientes (`CLIENTE_255`, `CLIENTE_297`, etc.), operadores (`Operador A`, `Operador B`), supervisores (`Supervisor A`, etc.) y proveedores (`PROVEEDOR_A`, `PROVEEDOR_D`, etc.) han sido anonimizados para proteger información confidencial, conservando intactas la lógica de cálculo y las métricas operativas. Al tratarse de un piloto inicial sin línea base histórica consolidada previa, no se reportan porcentajes de reducción antes/después.

---

## Tabla de Contenidos

- [Problemática de Negocio y Reglas de Control](#problemática-de-negocio-y-reglas-de-control)
- [Arquitectura del Repositorio](#arquitectura-del-repositorio)
- [Solución en Excel: Modelo Cabecera/Detalle y Calidad de Datos](#solución-en-excel-modelo-cabeceradetalle-y-calidad-de-datos)
- [Dashboard Ejecutivo y de Auditoría en Power BI](#dashboard-ejecutivo-y-de-auditoría-en-power-bi)
- [Hallazgos Clave del Piloto](#hallazgos-clave-del-piloto)
- [Cómo Utilizar el Proyecto](#cómo-utilizar-el-proyecto)
- [Próximos Pasos](#próximos-pasos)

---

## Problemática de Negocio y Reglas de Control

En plantas de impresión flexográfica y conversión, registrar las mermas en planillas planas sin estructura impide auditar con precisión por orden de venta (`OV`) o boleta y genera confusión operativa sobre el origen del desperdicio: no permite distinguir qué parte ocurre dentro de la máquina y qué parte viene arrastrada desde etapas previas del proceso.

### Reglas y Umbrales Operativos Implementados

| Concepto | Regla / Definición | Criterio de Evaluación |
| :--- | :--- | :--- |
| **Límite mínimo objetivo** | `1.00 %` sobre el consumo | Referencia inferior del rango esperado de merma |
| **Límite máximo permitido** | `2.00 %` sobre el consumo | Techo operativo antes de activar alerta de exceso |
| **Estado de boleta (`Estado Boleta`)** | Clasificación por boleta / OV | `BAJO` (< 1 %), `PERMITIDO` (1 % – 2 %), `EXCEDE` (> 2 %) |
| **Flujo: Ingreso** | Merma previa a la flexográfica | Desperdicio originado en traslado, almacenamiento, corrugadora o laminadora |
| **Flujo: Salida** | Merma en la flexográfica | Desperdicio generado durante la operación de impresión/conversión |

---

## Arquitectura del Repositorio

```text
control-mermas-flexo/
├── README.md
├── excel/
│   └── Control_Mermas_Flexo_anonimizado.xlsx
├── powerbi/
│   └── powerbiControlMermas.pbix
├── images/
│   └── dashboard.png
└── docs/
    └── modelo-de-datos.md