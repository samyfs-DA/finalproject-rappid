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


## **🔹 1. Cargar y validar la calidad de los datos**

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
- ¿Cuál es el ingreso total (revenue)? <br>  
  Ingreso Total (revenue) = **9,643,910.37**
- ¿Cuál es el costo total?<br>
  Costo Total = **3,841,260.86**
- ¿Cuánto se ha invertido en marketing?<br>
  Inversion en Marketing = **2,871,843.53**
- ¿El negocio es rentable? (calcular profit) <br>
  Para poder determinar si el negocio es rentable, tenemos que contar la utilidad bruta (gross profit) y el margen de utilidad (profit margin):
  * Utilidad Bruta (gross profit) = **5,802,649.51**
  * Utilidad Neta (net_profit) = **2,930,805.98**
  * Margen de utilidad (profit margin) = 0.3039 o **30.39%**, lo que nos indica un **margen alto** y *que se cuenta con una buena eficiencia durante el periodo evaluado*.

**📈 Parte 2: Comportamiento de ventas**
* ¿Cuál es el ticket promedio por orden? <br>
  El ticket promedio más alto es *vacuum-pro-black* con un total de venta: **388.75**
* ¿Cuál es la cantidad promedio de productos por orden? <br>
  La cantidad promedio de productos por orden es *vacuum-pro-black* con un total: **1.51**
* ¿Cuál es el producto más vendido? <br>
  El producto más vendido es *vacuum-pro-black* con un total de ventas: **1,625,374.42**
* ¿Cuánto se ha gastado en marketing por canal? <br>
  El canal con mayor gasto es social y se concentra en México con un total de: 332,113.79


## **🔹 3. Entender dónde se pierden los usuarios (funnel de conversión)**

**🎯 Objetivo:** Analizar el comportamiento de los usuarios para identificar en qué etapa del proceso se pierden.


⚙️**Conexión a la base de datos**:  
Se ejecuta la línea de configuración para conectar con la base de datos y aplicar consultas SQL en la tabla **events**.


**📊 Parte 1: Construcción del funnel**
- ¿Cuántos usuarios llegan a cada etapa del funnel?
- Se calcula el número de usuarios únicos por `nombre_evento`
- Se ordenan los eventos según el flujo del usuario
<img width="251" height="179" alt="image" src="https://github.com/user-attachments/assets/4438c048-4c96-4d35-a9a0-21905ef8294d" />


**📉 Parte 2: Análisis de conversión**
- Se calcula la tasa de conversión entre cada paso del funnel  
- Se identifica en qué etapa se pierde la mayor cantidad de usuarios  
- ¿Cuál es la tasa de conversión final?

<img width="431" height="180" alt="image" src="https://github.com/user-attachments/assets/ef909eb3-d91d-47fc-b2ab-59fa476faf08" />

#### **✍🏻 Comentarios**

#### **Revisión de la calidad de los datos**

Las observaciones que se encontraron al revisar la calidad de los datos son las siguientes:
- Hay usuarios que tienen más de un evento asociado, si se analiza de manera superficial, es decir, solo considerando `nombre_evento` y `timestamp_evento`, se puede concluir de manera apresurada que existen duplicados, sin embargo, dentro del dataset también se cuenta con la columna `id_sesion` y nos arroja eventos únicos.
- Se detectaron usuarios que no pasaron por un paso previo, es decir, entraron directamente a alguna etapa del funnel. Se enlistan a continuación los hallazgos.
   - 189 usuarios en `select_item` sin pasar por `first_visit`.
   - 195 usuarios en `add_to_cart` sin pasar por `first_visit`.
   - 177 usuarios en `begin_checkout` sin pasar por `first_visit`.
   - 162 usuarios en `add_payment_info` sin pasar por `fist_visit`.
   - 172 usuarios en `purchase` sin pasar por `first_visit`.
   - 401 usuarios en `add_to_cart` sin pasar por `select_item`.
   - 384 usuarios en `begin_checkout` sin pasar por `select_item`.
   - 318 usuarios en `add_payment_info`sin pasar por `select_item`.
   - 320 usuarios en `purchase` sin pasar por `select_item`.
   - 321 usuarios en `begin_checkout` sin pasar por `add_to_cart`.
   - 295 usuarios en `add_payment_info` sin pasar por `add_to_cart`.
   - 284 usuarios en `purchase` sin pasar por `add_to_cart`.
   - 612 usuarios en `add_payment_info` sin pasar por `begin_checkout`.
   - 624 usuarios en `purchase` sin pasar por `begin_checkout`.
   - 1,382 usuarios en `purchase` sin pasar por `add_payment_info`
     <br>Esto puede deberse *Falta de datos o eventos mal registrados, El usuario llegó por otro camino o Sincronización o errores de timestamp*, lo cual debe revisarse con el cliente directamente, el objetivo del análisis es: **Calcular la tasa de conversión entre cada paso del funnel e identificar en qué etapa se pierde la mayor cantidad de usuarios**.
- Los eventos se encuentran entre 2025-01-01 y 2025-06-30.

#### **Funnel**

Durante la construcción del funnel se considera únicamente a los usuarios que hicieron todo el proceso, es decir, **solo aquellos que iniciaron en `first_visit` hasta `purchase`**, por lo que se ve una diferencia entre la primera vista solicitada en el punto 1 y la construcción del funnel; en el punto anterior se obserca como hay usuarios que se integran al funnel en diferentes etapas y no son considerados la evualuación.
<br>

#### **Conversión entre etapas.**

Una vez obtenido el funnel, se observa la conversión entre las etapas, siendo la más alta en `select_item`, con un 94.83%.
<br>

#### **Drop-off entre etapas.**

La etapa con mayor porcentaje de personas que se quedan atrás es de `add_payment_info` a `purchase` con un 22.35%, se debe revisar este punto de fricción.

### **💬 Reporte C -> F -> I**

**C:**    Analizamos el funnel de compras de Rappid Plus, un e-commerce, para entender en qué punto del proceso se pierden más usuarios. <br>
**F:**    El **22.35%** de los usuarios abandonan el proceso entre *agregar la información de pago y terminar la compra*. <br>
**I:**    Esto sugiere que los usuarios consideran largo o complejo el proceso de agregar la información para el pago de los artículos y la realización de la compra.

Se recomienda revisar los métodos de pago y los datos que se solicitan para terminar la compra así como si existen algún tipo de cupón que hace que abandonen la compra.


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
   - `semana_1 (w1)`: porcentaje de usuarios retenidos en la semana 1  
   - `semana_2 (w2)`: porcentaje de usuarios retenidos en la semana 2  
   - `semana_3 (w3)`: porcentaje de usuarios retenidos en la semana 3  

Se revisa que la columna de fecha esté en formato correcto (`DATE`).  
Se realiza la conversión usando: `CAST(fecha_registro AS DATE)

<img width="606" height="162" alt="image" src="https://github.com/user-attachments/assets/b2bef716-2fab-448c-b44a-be1f9346a57c" />

### **✍🏻 Comentarios**

Como parte de la actividad solicitada, se pide que revisemos el tipo de dato que tienen las columnas `fecha_registro` y `fecha_actividad`.
 - En el dataset **users**, la columna `fecha_registro` está almacenada como tipo *texto*.
 - En el dataset **user_activity**, la columna `fecha_actividad` está almacenada como tipo *texto*.
   <br>Para ambos casos se debe cambiar el formato de *texto* a tipo ***DATE***.
 - En el dataset **user_activity**, la columna `activo` está almacenada como tipo *bigint*, lo que significa que guarda números muy grandes.

Para obtener las cohortes, se realizará un JOIN. Se documentan los hallazgos.
 - Se cambia el tipo de dato de `fecha_registro` y `fecha_actividad` a ***DATE*** y se verifica que el cambio se haya aplicado.
 - No se puede cambiar el tipo de dato de `activo` a ***BOOLEAN*** dado que en SQL no permite realizarlo de manera directa, por lo que para el siguiente paso en lugar de colocar el *TRUE* se utilizará **"1"**.
 - Las fechas que abarcan el análisis son del 2025-01-01 al 2025-05-31.
 - No se cuentan con nulos al momento de hacer el JOIN.
 - Se obtienen los registros de primera visita.
 - Se identifican las cohortes de cada usuario según el **mes de registro**.

### **🔍 HALLAZGOS**

Se evalúa el periodo del **2025-01-01 al 2025-05-31** durante el cual se encontró lo siguiente:

#### **Clientes iniciales**
  - ***2025-05 (mayo)*** fue el mes con más clientes iniciales, con un total de **<u>6,758</u>**.

#### **Retención**
  - La primera semana con **mayor retención** se encuentra en el mes de ***mayo (2025-05)*** con un total de **<u>2,756</u>**.
  - La segunda semana con **mayor retención** se encuentra en el mes de ***marzo (2025-03)*** con un total de **<u>2.068</u>**.
  - La tercera semana con **mayor retención** se encuentra en el mes de ***mayo (2025-05)*** con un total de **<u>1,385</u>**.

#### **Porcentaje de Retención**
  - La primera semana con **mayor porcentaje de retención** se encuentra en el mes de ***febrero (2025-02)*** con un total de **<u>42.07%</u>**.
  - La segunda semana con **mayor porcentaje de retención** se encuentra en el mes de ***marzo (2025-03)*** con un total de **<u>31.60%</u>**.
  - La tercera semana con **mayor porcentaje de retención** se encuentra en el mes de ***febrero (2025-02)*** con un total de **<u>20.95%</u>**.

### **Recomendaciones**

Se recomienda revisar las promociones que se habilitaron durante los meses de marzo a mayo, en los que se observó que hay mayor retención y, aun cuando se ha indicado que la retención en estos meses fue alta, los porcentajes de retención fueron de febrero o marzo, dado que fue proporcionales a los clientes iniciales.



## **🔹 5. Validar si los cambios generan impacto (test estadístico)**

🎯 **Objetivo:** Evaluar si la modificación en la UI del checkout impacta la **tasa de conversión de compra**.


1. **Analizar el dataset** `/experiment/experiment_checkout_ui.csv` para identificar la métrica principal **conversion**.
   - La métrica **conversion** es 1 si el usuario completó la compra, 0 si no.    
2. **Plantear la hipótesis estadística**     
3. **Aplicar el test estadístico adecuado** 
4. **Interpretar el resultado**

### **✍🏻 Comentarios**

#### **Integridad de los datos en el dataset** ***`abtesting`***

Durante la revisión del dataset nombrado *abtesting*, se documenta lo que se revisó:
 - Se revisó la calidad de los datos compartidos y se brindó un dataset de 10,000 muestras:
   - No se encontraron outliers numéricos.
   - No se encontraron datos categóricos duplicados ni mal escritos.
   <br> No fue necesario realizar limpieza del dataset.

#### **Distribución de los datos**
- Se encontró una distribución casi proporcional, es decir, se cuenta con la misma cantidad de elementos en cada una de las variables categóricas del dataset:
  - variante:
    - tratamiento     5035
    - control         4965   
  - dispositivo:
    - desktop     5042
    - mobile      4958
  - pais:
    - Mexico     3405
    - Argentina  3317
    - Colombia   3278
- La distribución de la variable numérica `convirtio` a primera vista nos muestra que el 84% de los usuarios no convirtieron; esto se aclarará más adelante con el desarrollo de las pruebas correspondientes para verificar los resultados
  - 0 (No convirtio)  8401
  - 1 (Convirtio)     1599

### **Test Z de proporciones**

#### Hipótesis estadística

   + **H₀ (Hipótesis nula):** ***<u> No hay impacto en la tasa de conversión. </u>***
   + **H₁ (Hipótesis alternativa):** ***<u> Hay impacto en la tasa de conversión. </u>***

### **🧾 PRUEBA** **Test Z de proporciones**

Al realizar la prueba Z de proporciones, se documentan los hallazgos:
- Con base en un z-test de proporciones, encontramos evidencia estadística de que la tasa de conversión **difiere** entre la *variante Control* y la *variante Tratamiento*.
- *La variante Tratamiento* tiene una tasa de **<u>conversión más alta (0.60%)</u>**.
  - Tasa Control: 15.69%
  - Tasa Tratamiento: 16.29%
- ***<ins>El resultado se basa en una muestra de usuarios y no evalúa si la magnitud de la diferencia es suficiente para justificar una decisión de negocio</ins>***.


### **Test Chi2 para revisar el comportamiento es igual o similar entre los dispositivos "desktop" y "mobile"**

#### Hipótesis estadística

   + **H₀ (Hipótesis nula):** ***<ins> Hay evidencia de asociación entre las variables. </ins>***
   + **H₁ (Hipótesis alternativa):** ***<ins> No hay evidencia suficiente de asociación entre las variables. </ins>***

### **🧾 PRUEBA** **chi-cuadrada (Chi²/Chi2)**

Al realizar la chi-cuadrada (Chi²/Chi2), se documentan los hallazgos:
- Con base en la prueba chi-cuadrada (Chi²/Chi2) de independencia, encontramos evidencia estadística de que la conversión *esta asociada al dispositivo del usuario*.
- Los usuarios *`desktop`* presentan una mayor proporcion de conversión que los `mobile`.
  - `desktop`: <u>*18.28%*</u>.
  - `mobile`: 13.65%
- ***<ins>El resultado se basa en una muestra de usuarios y no implica causalidad directa ni evalúa si esta diferencia justifica decisiones diferenciadas desde una perspectiva de negocio.</ins>***.


## **Ejecutar el Notebook.**

Adjunto se encuentra el notebook: "Proyecto_Final_Rappid.ipynb" para que sea explorado en Google Colab, para ejecutar:

¿Cómo ejecutar el notebook?
1. Da click en el logo de Open in Colab <a href="https://colab.research.google.com/github/samyfs-DA/telecom-analysis/blob/main/Proyecto_Final_Rappid.ipynb">
<img width="151" height="29" alt="image" src="https://github.com/user-attachments/assets/929c4364-5fa9-46d3-82ac-37ccb6d6ba5b" /> </a>

Los datasets ya están en este repositorio y solo debes ejecutar las celdas en orden desde la primera hasta la última (Runtime > Run all).

<img width="646" height="112" alt="image" src="https://github.com/user-attachments/assets/d26ec9ec-7665-4574-ba04-9e0f9c2ba0c9" />

Ejecutará automáticamente todos los comandos hasta el último.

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


## **1️⃣ Preparación de los datos**
1. Cargar los CSVs en Power BI.
2. Revisar relaciones:
   - `orders.nombre_producto` → `catalog.nombre_producto`
   - `orders.fecha_pedido` → tabla de fechas                          
   - `orders.fecha_pedido` → `dim_fecha.date`
3. Se crearon dos columnas calculadas, las cuales fueron las siguientes:
```sql
Costo Unitario = RELATED(catalog_clean[costo_unitario])

Costo Total = orders_clean[cantidad]*orders_clean[Costo Unitario]
```
4. Se creó la tabla de fechas para poder calcular comparaciones con períodos anteriores (`Previous Month`).
```sql
Dim_Fecha = 
ADDCOLUMNS(
    CALENDAR( MIN(orders_clean[fecha_hora_pedido]), MAX(orders_clean[fecha_hora_pedido]) ),
    "Año", YEAR([Date]),
    "Mes", FORMAT([Date], "MMMM"),
    "Mes Numero", MONTH([Date]),
    "Año-Mes", FORMAT([Date], "YYYY-MM"))

Ventas Mes Anterior = CALCULATE([$Revenue Total], DATEADD(Dim_Fecha[Date], -1,MONTH))

Ventas MTD = TOTALMTD([$Revenue Total], Dim_Fecha[Date])

%MoM = DIVIDE([$Revenue Total] - [Ventas Mes Anterior], [Ventas Mes Anterior])
```   
Los diferentes archivos se unieron de la siguiente manera:

<img width="991" height="411" alt="image" src="https://github.com/user-attachments/assets/d1867d63-4d49-455f-b748-fcdcb3396d35" />



### **✍🏻 Comentarios**

Durante el desarrollo del dashboard se tomaron las siguientes consideraciones:
- Se filtraron los números con signos negativos.
- Se filtraron todos los valores atípicos que se obtuvieron después de la limpieza.
- Se eliminaron las columnas que no se iban a utilizar para trabajar en Power Bi.


### **2️⃣ Dashboard 1: Overview Ejecutivo**
**KPIs principales a mostrar:**
- Revenue total
```sql
$Revenue Total = SUM(orders_clean[monto_total])
```
- Profit total
```sql
$Gross Profit = [$Revenue Total] - [$Costo Total]

%Gross Profit Margin = DIVIDE([$Gross Profit] , [$Revenue Total], 0)

$Net Profit = [$Revenue Total] - [$Costo Total] - marketing_clean[Gasto Marketing] 

%Net Profit Margin = DIVIDE([$Net Profit], [$Revenue Total],0)
```
- Gasto total en marketing
```sql
Gasto Marketing = SUM(marketing_clean[gasto])
```
- Ticket promedio
```sql
$Ticket Promedio = AVERAGE(orders_clean[monto_total])
```

<img width="1253" height="703" alt="image" src="https://github.com/user-attachments/assets/3630b9de-21bd-4c40-95b0-505532f99a70" />

<img width="1248" height="702" alt="09_01_finalproject_overview" src="https://github.com/user-attachments/assets/fdce93bb-ee4f-4028-a216-39a3d2eb01ac" />


### **3️⃣ Dashboard 2: Detalle / Drill-through**

**Objetivo:** Permitir explorar los datos desde el KPI general hasta cada orden o producto.

<img width="1252" height="699" alt="image" src="https://github.com/user-attachments/assets/229be937-dbbc-49e4-aed2-22a4cadbf272" />

<img width="1248" height="702" alt="09_02_finalproject_details" src="https://github.com/user-attachments/assets/5c421738-e664-43c1-84ff-581bc5dc7242" />


- Drill-through: seleccionar un producto y ver todos los pedidos relacionados

<img width="1246" height="706" alt="image" src="https://github.com/user-attachments/assets/09e9d14c-ec43-493d-aee4-1aa62f320d6a" />

<img width="1248" height="702" alt="09_03_finalproject_drill" src="https://github.com/user-attachments/assets/bb0723c4-c33f-45ed-9681-3db714f8de4c" />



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
