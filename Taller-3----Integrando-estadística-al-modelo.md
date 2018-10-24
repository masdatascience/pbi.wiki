# TALLER 3

*CASO DE NEGOCIO:* Mejorar la estrategia comercial con base en el análisis estadístico de la demografía de los clientes

Modelamiento en __R__ para evaluar el comportamiento de las ventas

*Nota:* Es importante validar que R  funcione correctamente, y que este debidamente configurado en su entorno Power BI.

***

## 1.MODELO DE CORRELACION

![](https://github.com/masdatascience/R/blob/master/Imagenes/PBI/Correlacion_Taller_3.PNG?raw=true)
*Nota:* Antes de iniciar este punto es necesario que instale en la consola de R  , la librería __corrplot__ . En el siguiente tutorial se realizará la instalación por RStudio ya que estan mas familiarizados con esta herramienta

__1.1. Instalación de librerías desde RStudio__
El modelamiento de Correlacion requiere principalmente de una libreria, la cual se instala desde __R__, allí se ubica una ventana en la parte inferior derecha, donde se da clic en __Packages__ luego clic en __Install__, en la ventana flotante se digita la librería __corrplot__, posteriormente clic en __install__ y se visualiza el proceso de instalación en la ventana de __console__ del costado izquierdo

__1.2. Fuente de datos__
Asi como se realizó en el taller uno, se exporta un archivo .csv desde una tabla creada en power bi, esta tabla requiere la siguiente información parametrizada en el siguiente orden:  Values=(clientes[name full]), (clientes[gender]), (clientes[maritalstatus]), (clientes[totalchildren]), (clientes[yearlyincome]), (ventas[unitprice]), (ventas:sum[discounts]), (profit:[sales]-[cost])

__1.3. Importacion de datos__
En power bi, clic en la opcion de __obtener datos__, clic en __text/CSV__, se ubica el archivo en la ruta donde se haya guardado y clic en __cargar__; de esta forma ya se tiene en formato tabla los datos requeridos y que se pueden visualizar al costado derecho de la herramienta

__1.4. Diseño del Reporte__
Se arrastra al lienzo el visualizador llamado __R Script Visual__, se parametriza de la siguiente forma: Values=(Profit,unitPrice,Discounts), en este orden respectivamente, inmediatamente se visualizan las tres metricas en el Editor de R, posteriomente se plasma la receta predefinida del codigo requerido para visualizar ploteada la informacion para su respectivo análisis

*Código R*

* _library(corrplot,lib.loc="ubicacion completa de instalacion ")_
* _library(corrgram,lib.loc="C:/..../R/win-library/3.5")_
* _dataset[is.na(dataset)] <- 0_
* _num_columnas <- sapply ( dataset , is.numeric )_
* _correlaciones <- cor ( dataset [, num_columnas ])_
* _corrplot ( correlaciones, method = 'color' )_

__1.5. Analisis del Reporte__
De acuerdo al resultado obtenido de forma visual, se procede a evaluar el comportamiento y la ubicacion gráfica de las tres metricas, donde se pretende definir que tan rentable es aplicar o no, descuentos a las ventas




***

## 2.MODELO DE ARBOLES DE DECISIÓN 

![](https://github.com/masdatascience/R/blob/master/Imagenes/PBI/Arboles_decision_Taller_3.PNG?raw=true)

*Nota:* Antes de iniciar este punto es necesario que instale en la consola de R  , la librería __rpart, rpart.plot y ColorBrewer__ . En el siguiente tutorial se realizará la instalación por RStudio ya que estan mas familiarizados con esta herramienta

__2.1. Instalación de librerías__
El modelamiento de Correlación requiere principalmente de una librería, la cual se instala desde __RStudio__, allí se ubica una ventana en la parte inferior derecha, donde se da clic en __Packages__ luego clic en __Install__, en la ventana flotante se digita la librería __rpart__, posteriormente clic en __install__ y se visualiza el proceso de instalación en la ventana de __console__ del costado izquierdo.
Este proceso se repite para las librerias: __rpart.plot__ y __RColorBrewer__

__2.2. Fuente de datos__
Aquí se usarán las tablas previamente cargadas, básicamente se tomaran los siguientes campos: (clientes[gender]), (clientes[maritalstatus]), (clientes[yearlyincome]), (ventas[salesamount])

__2.3. Diseño del Reporte__
Se arrastra al lienzo el visualizador llamado __R Script Visual__, se define de la siguiente forma: Values=(clientes[gender]), (clientes[maritalstatus]), (clientes[yearlyincome]), (ventas[salesamount]), en este orden respectivamente, inmediatamente se visualizan las cuatro métricas en el Editor de R, posteriormente se plasma la receta predefinida del código requerido para visualizar  la información para su respectivo análisis

* _library(rpart,lib.loc="C:/Users/jgrijalba/Documents/R/win-library/3.5")_
* _library(rattle,lib.loc="C:/Users/jgrijalba/Documents/R/win-library/3.5")_
* _dataset[is.na(dataset)] <- 0_
* _arbol  = rpart(MaritalStatus~SalesAmount + YearlyIncome+Gender,data=dataset,method = 'class')_
* _fancyRpartPlot(arbol  , main="Análisis de árbol")_

__2.4. Análisis del Reporte__
De acuerdo al resultado obtenido de forma visual, se procede a evaluar el comportamiento y la distribución gráfica de las cuatro métricas, donde se pretende definir la agrupación de los mejores clientes principalmente, por sus ingresos anuales y su estado civil, data que se puede tomar a nivel porcentual


***

## 3.MODELO DE CLUSTER KMEANS 

![](https://github.com/masdatascience/R/blob/master/Imagenes/PBI/Kluster_Taller_3.PNG?raw=true)

*Nota:* Antes de iniciar este punto es necesario que instale en la consola de R  , la librería __nloptr, seriation, NbClust, cluster, car, fpc, mclust, apcluster y vegan . En el siguiente tutorial se realizará la instalación por RStudio ya que están mas familiarizados con esta herramienta

__3.1. Instalación de librerías__
El modelo de Correlación requiere principalmente de una librería, la cual se instala desde __RStudio__, allí se ubica una ventana en la parte inferior derecha, donde se da clic en __Packages__ luego clic en __Install__, en la ventana flotante se digita la libreria __nloptr__, posteriormente clic en __install__ y se visualiza el proceso de instalación en la ventana de __console__ del costado izquierdo.
Este proceso se repite para las librerías: __seriation__, __NbClust__, __cluster__, __car__, __scales__, __fpc__, __mclust__, __apcluster__, __vegan__

__3.2. Fuente de datos__
Así como se realizó en el taller uno, se exporta un archivo .csv desde una tabla creada en power bi, esta tabla requiere la siguiente información parametrizada en el siguiente orden:  Values=(clientes[educationocupation]), (clientes[gender]), (clientes[maritalstatus]), (clientes[spanisheducation]), (clientes[yearlyincome]), (ventas[orderquantity])

__3.3. Importar los datos__
En power bi, clic en la opción de __obtener datos__, clic en __text/CSV__, se ubica el archivo en la ruta donde se haya guardado y clic en __cargar__; de esta forma ya se tiene en formato tabla los datos requeridos y que se pueden visualizar al costado derecho de la herramienta

__3.4. Diseño del Reporte__
Se arrastra al lienzo el visualizador llamado __R Script Visual__, se parametriza de la siguiente forma: Values=(education,ocupation,yearlyincome,orderquantity), en este orden respectivamente, inmediatamente se visualizan las tres métricas en el Editor de R, posteriormente se plasma la receta predefinida del código requerido para visualizar  la información para su respectivo análisis

* _library(cluster,lib.loc="C:/Users/jgrijalba/Documents/R/win-library/3.5")_
* _datos = dataset[2:3]_
* _kmeans = kmeans(x = datos , centers = 5)_
* _y_kmeans = kmeans$cluster_
* _clusplot(dataset,_
          _y_kmeans,_
          _lines = 0,_
          _shade = TRUE,_
          _color = TRUE,_
          _labels = 2,_
          _plotchar = FALSE,_
`          _span = TRUE,_`
          `_main = paste('Agrupaciones de flores'),_`
          `_xlab = 'YearlyIncome',_`
          `_ylab = 'OrderQuantity')_`

__3.5. Análisis del Reporte__
De acuerdo al resultado obtenido de forma visual, se procede a evaluar el comportamiento y la distribución gráfica de las cuatro métricas, donde se pretende definir la agrupación de los mejores clientes principalmente, por sus ingresos anuales, su ocupación y nivel educativo, data que se puede tomar a nivel porcentual

*Nota: Cada visualizador permite configurar sus fuentes, sus formatos y sus colores, en la pestaña __Formato__*

