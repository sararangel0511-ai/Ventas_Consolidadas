# 📊 Consolidador de Ventas y Análisis de Ingresos Mensuales (2020 - 2024)

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)

## 📌 Descripción del Proyecto

Este proyecto consiste en la extracción, descompresión, consolidación y análisis temporal de bases de datos relacionales de ventas fragmentadas (`.db` / `.zip`). Mediante el uso de **Python**, **SQL** y **Pandas**, se procesan los datos de productos, precios históricos y transacciones para calcular los ingresos mensuales y evaluar la evolución histórica del negocio entre los años 2020 y 2024.

---

## 🛠️ Flujo de Trabajo Técnico

1. **Gestión de Archivos y Extracción de Datos:**
   * Descompresión automatizada de archivos `.zip` con la librería `zipfile`.
   * Conexión a múltiples bases de datos SQLite (`sqlite3`) y auditoría del esquema de tablas (`PRODUCTOS`, `PRECIO`, `STOCK`, `FACTURA`, `FACT_PAGO`).
2. **Consolidación y Limpieza de Datos (Data Cleaning):**
   * Lectura iterativa de tablas desde múltiples fuentes SQLite a DataFrames independientes.
   * Concatenación y deduplicación inteligente (`drop_duplicates`) basada en identificadores clave (`id`).
3. **Modelado y Transformación Temporal:**
   * Cruce avanzado de tablas (`pd.merge_asof`) para mapear precios históricos variables con las fechas exactas de cada venta.
   * Cálculo de ingresos totales ($Ingreso = Cantidad \times Precio$) y agrupación por período (`Period['M']`).
4. **Visualización de Tendencias:**
   * Generación de gráfico de líneas dinámico con `matplotlib` para la identificación de picos estacionales y comportamiento del mercado.

---

## 📈 Hallazgos e Insights Clave

* **Punto de Inflexión y Crecimiento a Escala:** El negocio mantuvo una facturación promedio estable de entre **$1.7M** y **$2.4M** mensuales entre 2020 y 2022. A partir de 2023/2024 se observa un salto estructural superando la barrera de los **$4.0M** mensuales, lo que evidencia el éxito en estrategias comerciales o expansión de catálogo.
* **Mes Récord Histórico:** El pico más alto de ingresos registrado se logró en **mayo de 2024**, alcanzando la cifra de **$5,147,145.73 USD**, impulsado por campañas comerciales estacionales.
* **Comportamiento al Cierre de Año:** Históricamente, el último trimestre (especialmente noviembre y diciembre) presenta fuertes repuntes de volumen, cerrando diciembre de 2024 con **$4,607,792.61 USD**.

---

## 📂 Estructura del Repositorio

```text
├── datos_ventas/            # Archivos de base de datos SQLite (.db)
├── notebook_ventas.ipynb    # Código en Google Colab con el proceso de ETL y gráficos
└── README.md                # Documentación del proyecto
