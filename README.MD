# RetailPro 📊

## Descripción del Proyecto

RetailPro es un proyecto de análisis de datos orientado a identificar patrones de ventas, evaluar el rendimiento de productos, categorías, regiones y canales comerciales, y generar información útil para la toma de decisiones estratégicas.

El proyecto contempla el diseño de una base de datos relacional en SQL Server, la creación de consultas analíticas para responder preguntas de negocio y el desarrollo de dashboards interactivos en Power BI.

Las principales herramientas utilizadas son:

- SQL Server para almacenamiento y gestión de datos.
- Power BI para transformación, modelado y visualización.
- Power Query para procesos de limpieza y transformación de datos.
- DAX para el desarrollo de métricas e indicadores de negocio.
- GitHub para control de versiones y documentación.

---

## Tecnologías Utilizadas

- SQL Server
- SQL Server Management Studio (SSMS)
- Power BI Desktop
- Power Query
- DAX
- GitHub

---

## Estructura del Proyecto

```text
RetailPro/
│
├── ventas_tech_db.sql
│   └── Script de creación de la base de datos y carga inicial.
│
├── m4_consultas_negocio.sql
│   └── Consultas orientadas al análisis comercial.
│
├── m5_consultas_joins.sql
│   └── Consultas utilizando JOINs para integrar información.
│
├── PowerBI/
│   └── Archivos PBIX para modelado y visualización.
│
└── README.md
```

---

## Consultas Incluidas

### Módulo 4 – Consultas de Negocio

El archivo `m4_consultas_negocio.sql` contiene consultas enfocadas en responder preguntas clave del negocio:

- Resumen ejecutivo mensual.
- Total facturado por período.
- Cantidad de pedidos.
- Ticket promedio.
- Top 5 productos por facturación.
- Identificación de clientes recurrentes.
- Comparación del desempeño mensual respecto al promedio.

Estas consultas permiten obtener indicadores comerciales relevantes para la toma de decisiones.

---

### Módulo 5 – Consultas con JOINs

El archivo `m5_consultas_joins.sql` incorpora consultas que relacionan las distintas entidades del modelo:

- Ventas + Clientes.
- Ventas + Productos.
- Productos + Categorías.
- Vista consolidada para análisis en Power BI.
- Identificación de clientes sin ventas.
- Identificación de productos sin ventas.
- Uso de INNER JOIN, LEFT JOIN y UNION ALL.

Estas consultas enriquecen la información y permiten construir una vista analítica más completa.

---

## Modelo de Datos

La base de datos está compuesta por las siguientes tablas:

### Categorías
Contiene las categorías de los productos comercializados.

### Productos
Almacena la información de los productos disponibles para la venta.

### Clientes
Contiene los datos de los clientes registrados.

### Ventas
Registra las transacciones realizadas por los clientes.

### Relaciones Principales

```text
categorias (1) ──── (N) productos
productos  (1) ──── (N) ventas
clientes   (1) ──── (N) ventas
```

---

## Cómo Ejecutar los Scripts SQL

### Paso 1: Crear la Base de Datos

1. Abrir SQL Server Management Studio.
2. Conectarse a la instancia de SQL Server.
3. Abrir el archivo `ventas_tech_db.sql`.
4. Ejecutar el script.

Este script realiza las siguientes acciones:

- Crea la base de datos.
- Genera las tablas del modelo.
- Define claves primarias y foráneas.
- Inserta los datos iniciales.

---

### Paso 2: Ejecutar las Consultas de Negocio

Una vez creada la base de datos:

1. Abrir el archivo `m4_consultas_negocio.sql`.
2. Ejecutar todas las consultas.

Como resultado se obtendrán indicadores comerciales y métricas de ventas.

---

### Paso 3: Ejecutar las Consultas con JOINs

1. Abrir el archivo `m5_consultas_joins.sql`.
2. Ejecutar todas las consultas.

Estas consultas generan vistas enriquecidas que facilitan el análisis y la integración con Power BI.

---

## Integración con Power BI

La información obtenida desde SQL Server se utiliza para construir un modelo analítico en Power BI.

El dashboard desarrollado permite:

- Analizar ventas por región.
- Evaluar el rendimiento por canal de venta.
- Comparar categorías y productos.
- Identificar tendencias temporales.
- Segmentar clientes.
- Monitorear indicadores clave de negocio.

Durante el desarrollo se utilizaron Power Query para la transformación de datos y DAX para la creación de medidas analíticas.

---

## Principales Indicadores Analizados

- Ventas Totales.
- Cantidad de Pedidos.
- Ticket Promedio.
- Ventas por Canal.
- Ventas por Región.
- Top Productos por Facturación.
- Crecimiento de Ventas (%).
- Clientes Recurrentes.
- Productos sin Ventas.
- Clientes sin Compras.

---

## Control de Versiones

El proyecto utiliza GitHub para:

- Versionado del código.
- Seguimiento de cambios.
- Gestión de documentación.
- Publicación y colaboración.

---

## Autor

