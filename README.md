<div align="center">

# 🍏 Proyecto de Ingeniería de Datos: Azure Databricks & Unity Catalog
### Implementación de Arquitectura Medallón (Bronze-Silver-Gold)

[![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)](https://databricks.com/)
[![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)](https://azure.microsoft.com/)
[![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apache-spark&logoColor=white)](https://spark.apache.org/)
[![Unity Catalog](https://img.shields.io/badge/Unity_Catalog-00ADD8?style=for-the-badge&logo=databricks&logoColor=white)](https://www.databricks.com/product/unity-catalog)

</div>

*Pipeline de extremo a extremo para el procesamiento, gobierno y visualización de datos utilizando mejores prácticas de ingeniería moderna.*

---

## 🎯 Descripción General
Este proyecto implementa un job de ingeniería de datos robusto en **Azure Databricks**, aplicando la **Arquitectura Medallón** y principios de gobierno de datos mediante **Unity Catalog**. El objetivo es transformar datos crudos en información lista para análisis y visualización estratégica.


---

### ✨ Características Principales

- 🔄 **ETL Automatizado** - JOB completo con despliegue automático via GitHub Actions
- 🏗️ **Arquitectura Medallion** - Separación clara de capas Bronze → Silver → Gold
- 📊 **Modelo Dimensional** - Star Schema optimizado para análisis de negocio
- 🚀 **CI/CD Integrado** - Deploy automático en cada push a master
- 📈 **Databricks Dashboards** - Visualización
- ⚡ **Delta Lake** - ACID transactions y time travel capabilities

---


## 📁 Estructura del Repositorio e Índice de Código

A continuación, se presentan los accesos directos a los componentes. Los enlaces apuntan a las carpetas y scripts principales:

| Etapa / Capa | Descripción | Carpeta Git | Script Principal (`.py`) |
| :--- | :--- | :--- | :--- |
| **01 Raw** | Ingesta inicial de archivos CSV desde ADLS Gen2 | [📂 01_raw_ingestion](https://adb-7405606125108275.15.azuredatabricks.net/browse/folders/4248855040528023?o=7405606125108275) | [🐍 00_environment_preparation.py](https://adb-7405606125108275.15.azuredatabricks.net/editor/notebooks/4248855040528033?o=7405606125108275) |
| **02 Bronze** | Ingesta incremental con Auto Loader y tablas Delta | [📂 02_bronze](https://adb-7405606125108275.15.azuredatabricks.net/browse/folders/4248855040528027?o=7405606125108275) | [🐍 01_autoloader_orders_to_bronze.py](https://adb-7405606125108275.15.azuredatabricks.net/editor/notebooks/4248855040528030?o=7405606125108275) |
| **03 Silver** | Limpieza, normalización y modelo dimensional | [📂 03_silver](https://adb-7405606125108275.15.azuredatabricks.net/browse/folders/4248855040528028?o=7405606125108275) | [🐍 04_silver_dim_order.py](https://adb-7405606125108275.15.azuredatabricks.net/editor/notebooks/1268537311154396?o=7405606125108275) |
| **04 Gold** | Agregaciones de negocio y cálculo de KPIs | [📂 04_gold](https://adb-7405606125108275.15.azuredatabricks.net/browse/folders/4248855040528029?o=7405606125108275) | [🐍 02_gold_kpi_product_reorder.py](https://adb-7405606125108275.15.azuredatabricks.net/editor/notebooks/1268537311154401?o=7405606125108275) |
| **05 Security** | Configuración de Unity Catalog y permisos (RBAC) | [📂 05_security](https://adb-7405606125108275.15.azuredatabricks.net/browse/folders/2740772362243977?o=7405606125108275) | [🐍 01_grants_tables.py](https://adb-7405606125108275.15.azuredatabricks.net/editor/notebooks/2740772362243979?o=7405606125108275) |
| **06 Reversion** | Scripts de limpieza, revoke y rollback | [📂 06_reversion](https://adb-7405606125108275.15.azuredatabricks.net/browse/folders/2740772362243978?o=7405606125108275) | [🐍 01_drop_objects.py](https://adb-7405606125108275.15.azuredatabricks.net/editor/notebooks/2740772362243980?o=7405606125108275) |

---

## 📝 Descripción de los Scripts Principales

* **`raw_***.py`**: Maneja la conexión con el Data Lake y la validación de archivos crudos en formato CSV.
* **`bronze_***.py`**: Implementa **Auto Loader** para procesar nuevos datos de forma incremental, añadiendo metadatos técnicos como `processed_at`.
* **`silver_***.py`**: Realiza el filtrado de nulos, normalización de esquemas y crea las tablas de hechos y dimensiones bajo un modelo dimensional.
* **`gold_KPI_***.py`**: Ejecuta las agregaciones finales para obtener métricas clave como `kpi_product_reorder` y `kpi_user_behavior`.
* **`security.py`**: Define los privilegios de acceso y control mediante Unity Catalog.

---
## 🏛️ Arquitectura general del proyecto
### Flujo de los datos y modelo del la arquitectura
![Texto descriptivo](09_arquitectura/arquitectura_project.png)

---
## 🏛️ Detalle de las Capas (Medallion Architecture)

### 🥉 Bronze – Ingesta Incremental
* **Propósito**: Persistir los datos históricos tal como llegan desde el origen.
* **Características**: Uso de Delta Tables para garantizar transacciones ACID.
* **Tablas**: `aisles`, `departments`, `products`, `orders`, entre otras.

### 🥈 Silver – Modelo Analítico
* **Propósito**: Estructurar y limpiar los datos para análisis (Star Schema).
* **Dimensiones**: `dim_aisles`, `dim_departments`, `dim_products`, `dim_order`.
* **Hechos**: `fac_order_products`, `fac_user_orders`.

### 🥇 Gold – KPIs
* **Propósito**: Ofrecer información pre-agregada lista para visualización de negocio.
* **KPIs**: `kpi_department_performance`, `kpi_product_reorder`, `kpi_user_behavior`.

---

## 🛡️ Gobierno y Seguridad (Unity Catalog)
El proyecto utiliza **Unity Catalog** para garantizar el control total de los activos de datos:
* **Administración**: Gestión centralizada de catálogos y esquemas.
* **Trazabilidad**: Seguimiento del linaje de datos (lineage) desde la fuente hasta el KPI.
* **Seguridad**: Control de accesos por roles (RBAC) y separación lógica de capas.

---

## 📈 Evidencias y Resultados
* 📊 **Dashboards**: [Product_Department_Perfromance PDF](/Workspace/Users/melperso21@hotmail.com/iv-databricks-project/iv-databricks-project/10_dashboards/Dashboard_GOLD_Product_Department_Performance 2026-01-18 20_22.pdf) | [User_Product_insights PDF](/Workspace/Users/melperso21@hotmail.com/iv-databricks-project/iv-databricks-project/10_dashboards/Dashboard_GOLD_User_Product_Insights 2026-01-18 20_23.pdf) | [📂 10_dashboards](https://adb-7405606125108275.15.azuredatabricks.net/browse/folders/2961458290009116?o=7405606125108275).
* ⚙️ **Orquestación**: [📂 08_wf_etl_job](https://adb-7405606125108275.15.azuredatabricks.net/browse/folders/2961458290009110?o=7405606125108275) (Flujo automatizado con Databricks Jobs).
![Texto descriptivo](08_wf_etl_job/wf_etl_iv_project_graph.png)
* 📜 **Certificaciones**:
    * [Certificado Databricks Fundamentals Accreditations - Spanish](/Workspace/Users/melperso21@hotmail.com/iv-databricks-project/iv-databricks-project/07_certificaciones/3664_3_1369509_1768532195_Databricks - Generic.pdf)


---

<div align="center">

## 👤 Autor
**Ismael Vanegas**
*Proyecto académico de Ingeniería de Datos*
*Tecnologías: Azure Databricks · Delta Lake · Spark · Unity Catalog*

</div>