# Rotación de personal (HR Attrition): tablero en Excel

Tablero interactivo en Excel para entender qué factores se asocian con que los empleados dejen la empresa.

![Dashboard](images/dashboard.png)

## Pregunta de negocio
¿Qué grupos de empleados tienen mayor rotación y qué factores la acompañan?

## Datos
- **Fuente:** IBM HR Analytics Employee Attrition & Performance (Kaggle). Es un conjunto de datos ficticio creado por científicos de datos de IBM.
- **Tamaño:** 1,470 empleados, de los cuales 237 se dieron de baja.

## Herramientas
Excel: fórmulas dinámicas (`COUNTIFS`, `AVERAGEIFS`), tablas cruzadas, 8 gráficos y una hoja de validación de calidad de datos. Todo el tablero se recalcula si cambian los datos.

## Estructura del libro
| Hoja | Contenido |
|---|---|
| Dashboard | KPIs y 8 gráficos |
| Datos | Los 1,470 registros |
| Limpieza | Validación de calidad de datos |
| Metricas | Cálculos de cada indicador |
| Cruces | Tablas cruzadas por departamento, horas extra y más |

## Hallazgos principales
- Tasa de rotación general: **16.1%** (237 de 1,470).
- La rotación de quienes hacen horas extra es **30.5%**, contra **10.4%** de quienes no las hacen: casi el triple.
- Por departamento, Ventas tiene la mayor rotación (**20.6%**), seguido de Recursos Humanos (19.0%) y Investigación y Desarrollo (13.8%).
- Perfil promedio: 36.9 años de edad y 7.0 años de antigüedad. El 28.3% hace horas extra.

## Limitaciones
Las relaciones son asociaciones, no causas, y los datos son ficticios. Un análisis real requeriría datos de la propia empresa y pruebas estadísticas adicionales.

## Siguientes pasos
- Revisar la carga de horas extra, empezando por Ventas.
- Replicar el análisis en Python o Power BI.

## Contenido del repositorio
```
hr-attrition-dashboard-excel/
├── README.md
├── HR_Attrition_Analisis.xlsx
└── images/dashboard.png
```

## Autor
**Héctor David Medina Ruiz**, analista de datos junior
[LinkedIn](https://www.linkedin.com/in/h%C3%A9ctor-david-medina-ruiz-784467406/) · hectordavidmedinaruiz@gmail.com
