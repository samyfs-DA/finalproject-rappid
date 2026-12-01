# **Diagnóstico estratégico integral para RappiPlus**

RappiPlus es un servicio de suscripción dentro del ecosistema de Rappi diseñado para aumentar la frecuencia de compra y el valor generado por usuario.

Sin embargo, el equipo de negocio no tiene claro si el servicio está cumpliendo su objetivo.

## **RappiPlus: de datos a decisiones de negocio**

<img width="48" height="48" src="https://img.icons8.com/clouds/100/python.png" alt="python" title="Python"/> <img width="42" height="42" src="https://img.icons8.com/color/48/pandas.png" alt="pandas" title="Pandas"/> <img width="42" height="42" src="https://img.icons8.com/color/48/numpy.png" alt="numpy" title="Numpy"/> <img width="42" height="42" src="https://img.icons8.com/color/48/matplotlib.png" alt="matplotlib" title="Matplotlib"/> <img width="42" height="42" src="https://raw.githubusercontent.com/gilbarbara/logos/refs/heads/main/logos/seaborn-icon.svg" alt="seaborn" title="Seaborn"/> <img width="48" height="48" src="https://img.icons8.com/fluency/48/sql.png" alt="sql" title="SQL"/> <img width="42" height="42" src="https://dashboardicons.com/api/icons/external/simpleicons/scipy/brand.png" alt="scipy" title="Scipy"/> <img width="42" height="42" src="https://github.com/user-attachments/assets/6f840c17-9a9a-421b-850b-f53faa91d69f" alt="statsmodels" title="Statsmodels" /> <img width="48" height="48" alt="powerbi" title="Power BI" src="https://github.com/user-attachments/assets/74d90ceb-dba4-44ab-a5b4-4d687216252b" />


## **Objetivo**

Evaluar el desempeño del servicio **RappiPlus** para apoyar **decisiones de negocio basadas en datos**.


## **📂 Descripción de los Datasets**
Se trabajan con múltiples datasets del negocio:

- **rappiplus_orders_raw.csv** → información de pedidos, precios, descuentos y revenue  
- **rappiplus_catalog.csv** → costos de productos, categorías y proveedores  
- **rappiplus_marketing_spend.csv** → inversión en marketing por canal y país  
- **events / users / user_activity (SQL)** → comportamiento del usuario dentro de la plataforma  
- **experiment_checkout_ui.csv** → resultados de un experimento A/B en el checkout

## **🔄 Flujo general del proyecto**

| Pasos |	Pregunta clave |	Resultado |
| :---: | -------------- | ---------- |
| 1. |	¿Podemos confiar en los datos? |	Dataset limpio |
| 2. |	¿El negocio es rentable? |	KPIS(Revenue, cost, profit) |
| 3. |	¿Dónde se pierden usuarios? |	Funnel |
| 4. |	¿Los usuarios regresan? |	Cohortes |
| 5. |	¿Los cambios funcionan? |	Test estadístico |
| 6. | 	¿Cómo comunicamos? |	Dashboard |


## **🔹 1: Cargar y validar la calidad de los datos**

### **Carga de datos y vista rápida**

**🎯 Objetivo:** Familiarizarte con la estructura de los datasets del negocio antes de analizarlos.

**Instrucciones:**

- Importa las librerías necesarias
- Carga los archivos:
  - `raw/rappiplus_orders_raw.csv`
  - `raw/rappiplus_catalog.csv`
  - `raw/rappiplus_marketing_spend.csv`
- Guarda los DataFrames en:
  - `orders`, `catalog`, `marketing`
- Explora cada dataset.


### **Revisión y calidad de datos**

**🎯 Objetivo:** Detectar y corregir problemas en los datos que puedan afectar el análisis de revenue, costos y rentabilidad.

Se revisan los 3 datasets
- Validar y convertir fechas al formato correcto  
- Revisar variables numéricas (sin negativos o ceros inválidos)  
- Verificar consistencia de montos  
- Eliminar duplicados  
- Revisar variables categóricas


## **🔹 2. Analizar si el negocio es rentable**

### **Cálculo de KPIs principales**

**🎯 Objetivo:** Calcular los indicadores clave del negocio para evaluar ingresos, costos y rentabilidad.

Se usan los 3 datasets limpios (`orders`, `catalog`, `marketing_spend`):

**📊 Parte 1: Rentabilidad del negocio**
- ¿Cuál es el ingreso total (revenue)? 
- ¿Cuál es el costo total? 
- ¿Cuánto se ha invertido en marketing? 
- ¿El negocio es rentable? (calcular profit)  


**📈 Parte 2: Comportamiento de ventas**
- ¿Cuál es el ticket promedio por orden? 
- ¿Cuál es la cantidad promedio de productos por orden? 
- ¿Cuál es el producto más vendido?
- ¿Cuánto se ha gastado en marketing por canal?

## **🔹 3. Entender dónde se pierden los usuarios (funnel de conversión)**

**🎯 Objetivo:** Analizar el comportamiento de los usuarios para identificar en qué etapa del proceso se pierden.


⚙️**Conexión a la base de datos**:  
Se ejecuta la línea de configuración para conectar con la base de datos y aplicar consultas SQL en la tabla **events**.


**📊 Parte 1: Construcción del funnel**
- ¿Cuántos usuarios llegan a cada etapa del funnel?  
- Se calcula el número de usuarios únicos por `nombre_evento`  
- Se ordenan los eventos según el flujo del usuario  


**📉 Parte 2: Análisis de conversión**
- Se calcula la tasa de conversión entre cada paso del funnel  
- Se identifica en qué etapa se pierde la mayor cantidad de usuarios  
- ¿Cuál es la tasa de conversión final?


## **🔹 4. Evaluar si los usuarios regresan (retención por cohortes)**

**🎯 Objetivo:** Analizar la retención de usuarios para entender si regresan después de registrarse.

**Tablas**

- `users` 
- `user_activity` 


1. Se identifica la cohorte de cada usuario según el **mes de registro**.


2. Se calcula la retención semanal: cuántos usuarios **se mantienen activos** en cada semana desde su registro.
   - `retenido_w1`: usuarios activos en la semana 1  
   - `retenido_w2`: usuarios activos en la semana 2  
   - `retenido_w3`: usuarios activos en la semana 3  


3. Se calcula el porcentaje de retención para cada semana, dividiendo los usuarios retenidos entre los clientes iniciales de la cohorte:  
   - `semana_1`: porcentaje de usuarios retenidos en la semana 1  
   - `semana_2`: porcentaje de usuarios retenidos en la semana 2  
   - `semana_3`: porcentaje de usuarios retenidos en la semana 3  

Se revisa que la columna de fecha esté en formato correcto (`DATE`).  
Se realiza la conversión usando: `CAST(fecha_registro AS DATE)


## **🔹 5. Validar si los cambios generan impacto (test estadístico)**

🎯 **Objetivo:** Evaluar si la modificación en la UI del checkout impacta la **tasa de conversión de compra**.


1. **Analizar el dataset** `/experiment/experiment_checkout_ui.csv` para identificar la métrica principal **conversion**.
   - La métrica **conversion** es 1 si el usuario completó la compra, 0 si no.    
2. **Plantear la hipótesis estadística**     
3. **Aplicar el test estadístico adecuado** 
4. **Interpretar el resultado**

Hasta el paso 5 la información se encuentra en el notebook adjunto.

### **Ejecutar el Notebook.**

Adjunto se encuentra el notebook: "Proyecto_Final_Rappid.ipynb" para que sea explorado en Google Colab, para ejecutar:

¿Cómo ejecutar el notebook?
1. Da click en el logo de Open in Colab <a href="https://colab.research.google.com/github/samyfs-DA/telecom-analysis/blob/main/Proyecto_Final_Rappid.ipynb">
<img width="151" height="29" alt="image" src="https://github.com/user-attachments/assets/929c4364-5fa9-46d3-82ac-37ccb6d6ba5b" /> </a>

Los datasets ya están en este repositorio y solo debes ejecutar las celdas en orden desde la primera hasta la última (Runtime > Run all).

<img width="646" height="112" alt="image" src="https://github.com/user-attachments/assets/d26ec9ec-7665-4574-ba04-9e0f9c2ba0c9" />

Automáticamente correrá todos los comandos hasta el último.

Los archivos crudos se encuentran en la siguiente ubicación:
- /raw/rappidplus_catalgo.csv
- /raw/rappidplus_marketing_spend.csv
- /raw/rappidplus_orders_raw.csv

## **🔹 Paso 6: Comunicar los resultados (Dashboard en BI)**

🎯 **Objetivo**:  
Crear un dashboard que muestre de manera clara y visual los resultados del análisis de ventas, costos, marketing y conversión. 

Se usarán los CSVs limpios del Paso 1:

- `orders_clean.csv`  
- `catalog_clean.csv`  
- `marketing_clean.csv`



1️⃣ Preparación de los datos
1. Cargar los CSVs en Power BI o Tableau.
2. Revisar relaciones:
   - `orders.nombre_producto` → `catalog.nombre_producto`
   - `orders.fecha_pedido` → tabla de fechas (crear calendario para análisis temporal)
   - `orders.fecha_pedido` → `dim_fecha.date`
3. Crear columnas calculadas necesarias
4. Crear tabla de fechas para poder calcular comparaciones YTD, YoY o períodos anteriores (`Previous Year`, `Previous Month`).



2️⃣ Dashboard 1: Overview Ejecutivo
**KPIs principales a mostrar:**
- Revenue total
- Profit total
- Gasto total en marketing
- Ticket promedio
- Cantidad promedio de productos por orden

**Visualizaciones sugeridas:**
- Tarjetas KPI para revenue, profit y gasto marketing
- Gráfico de líneas: evolución mensual de revenue o profit
- Gráfico de líneas YTD
- Gráfico de barras: revenue y profit por producto o categoría



 3️⃣ Dashboard 2: Detalle / Drill-through  
**Objetivo:** Permitir explorar los datos desde el KPI general hasta cada orden o producto.

**Visualizaciones sugeridas:**
- Tabla detallada de órdenes con:
  - producto, cantidad, revenue, cost, profit
  - color condicional (profit negativo en rojo, positivo en verde)
- Gráfico de barras por producto con medida `cantidad vendida`
- Drill-through: seleccionar un producto y ver todos los pedidos relacionados
- Filtros por fecha, categoría de producto, etc


Se adjuntan archivos en caso de que se desee replicar el escenario en su equipo de cómputo con Power BI:
 - Proyecto_RappidPlus.pbix
 - /clean/catalog_clean.csv
 - /clean/marketong_clean.csv
 - /clean/orders_clean.csv


# **📊 Reporte de Rendimiento Financiero y Comercial (Ene - Jun 2025)**

#### 📌 Hallazgos Clave
* **Desempeño General:** El **Revenue Total** alcanzó los **$9.64 Millones** con un **Ticket Promedio de $385.97**.
* **Liderazgo Geográfico:** **México** se consolidó como el país con mayores ingresos del periodo.
* **Categoría Estrella:** El segmento de **Hogar** registró el mayor volumen de ventas.



#### 📈 Métricas Principales
Resumen analítico de los indicadores financieros clave:

- **Revenue Total** : $9.64 Millones
- **Gross Profit** : $5.80 Millones
- **Profit Margin**: 39.39%
- **Gasto en Marketing**: $2.87 Millones
- **Crecimiento Mensual (MoM)**: +20.17%

#### 💡 Insights Accionables

* **Evolución de Ventas:** El flujo comercial mantiene una tendencia positiva sólida, registrando un crecimiento sostenido del **20.17% MoM**.
* **Productos Críticos (Menor Desempeño):** Se identificaron los tres artículos con el *Gross Profit* y *Gross Profit Margin* más bajos del catálogo:
  * **Laptop Gaming 16G:** Margen de **-8.55%** y una pérdida de **-$93,093.30**.
  * **Jacket Winter M:** Margen de **26.28%** y utilidad de **$433,700.49**.
  * **Blender XL Red:** Margen de **31.25%** y utilidad de **$505,400.68**.


#### 🎯 Recomendaciones Estratégicas

1. **Impulsar Productos con Mayor Margen:** Mantener e incrementar la fuerza comercial en **Vacuum Pro Black** y **Sneakers Urban 42**, ya que son los artículos que aportan el **Gross Profit Margin más alto**.
2. **Escalar Canales de Adquisición:** La distribución de las fuentes de referencia es altamente equitativa entre los canales considerados. Se recomienda mantener la estrategia operativa actual mientras se incrementa gradualmente la inversión.
3. **Calidad y Gobernanza de Datos:** Implementar validaciones inmediatas en los sistemas de registro para **eliminar los errores de captura manual detectados** en este periodo, garantizando la integridad de las futuras métricas.
