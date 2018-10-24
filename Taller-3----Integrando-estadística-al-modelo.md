#TALLER 3: 

CASO DE NEGOCIO: MEJORAMIENTO DE LA ESTRATEGIA COMERCIAL DE ADVENTURE WORKS, FUNDAMENTADO EN LA DEMOGRAFIA DE LOS CLIENTES

Modelamiento en __R__ para evaluar el comportamiento de las ventas

*Nota: Es importante validar que R Studio funcione correctamente, para esto se debe abrir la aplicación, en el recuadro llamado __console__ se puede hacer una operacion matematica sencilla, luego __enter__, si se observa el resultado, tenemos la aplicacion funcional al 100%*

##1.MODELO DE CORRELACION (libraryRequireInstall("corrplot"))

__1.1.Instalación de librerias__
El modelamiento de Correlacion requiere principalmente de una libreria, la cual se instala desde __RStudio__, alli se ubica una ventana en la parte inferior derecha, donde se da clic en __Packages__ luego clic en __Install__, en la ventana flotante se digita la libreria __corrplot__, posteriormente clic en __install__ y se visualiza el proceso de instalación en la ventana de __console__ del costado izquierdo

__1.2.Fuente de datos__
Asi como se realizó en el taller uno, se exporta un archivo .csv desde una tabla creada en power bi, esta tabla requiere la siguiente información parametrizada en el siguiente orden:  Values=(clientes[name full]), (clientes[gender]), (clientes[maritalstatus]), (clientes[totalchildren]), (clientes[yearlyincome]), (ventas[unitprice]), (ventas:sum[discounts]), (profit:[sales]-[cost])

__1.3.Importacion de datos__
En power bi, clic en la opcion de __obtener datos__, clic en __text/CSV__, se ubica el archivo en la ruta donde se haya guardado y clic en __cargar__; de esta forma ya se tiene en formato tabla los datos requeridos y que se pueden visualizar al costado derecho de la herramienta

__1.4.Diseño del Reporte__
Se arrastra al lienzo el visualizador llamado __R Script Visual__, se parametriza de la siguiente forma: Values=(Profit,unitPrice,Discounts), en este orden respectivamente, inmediatamente se visualizan las tres metricas en el Editor de R, posteriomente se plasma la receta predefinida del codigo requerido para visualizar ploteada la informacion para su respectivo análisis

# Input load. Please do not change #
`dataset` = read.csv('C:/Users/jgrijalba/REditorWrapper_86fde6a6-72ba-4030-b99f-d1f6297067d9/input_df_a46cb7ed-8b48-4283-91d6-f9d3c53e055d.csv', check.names = FALSE, encoding = "UTF-8", blank.lines.skip = FALSE);
# Original Script. Please update your script content here and once completed copy below section back to the original editing window #
if(!exists("dataset"))
{
  require("datasets")
  dataset=data.frame(mtcars) #mpg,cyl,disp,hp,drat,wt,qsec,vs,am,gear,carb
}

############ User Parameters #########
showWarnings = TRUE
method = 'circle' 
type = 'full' 
order='original' 
addrect= NaN 

###############Library Declarations###############

libraryRequireInstall = function(packageName, ...)
{
  if(!require(packageName, character.only = TRUE)) 
    warning(paste("*** The package: '", packageName, "' was not installed ***",sep=""))
}

libraryRequireInstall("corrplot") 

###############Internal parameters definitions#################
tl.col = "red"
tl.cex = 0.95
addCoef.col = NULL
number.cex = 0.6
number.digits = 1
defMar = c(0.5, 0.25, 0.25, 0.1) + 0.5
###############Internal functions definitions#################
autoDetectAddrect <- function(dataset) { ceiling(log(ncol(dataset))) }

#verify if the column is numeric and non-constant
correctColumn <- function(someColumn) { is.numeric(someColumn) && length(unique(someColumn)) > 1 }


###############Upfront input correctness validations (where possible)#################
pbiWarning <- NULL      

useColumns <- sapply(dataset,correctColumn)
if(showWarnings && sum(useColumns) < ncol(dataset))
  pbiWarning <- "Some columns are not numeric, or constant"

dataset <- as.data.frame(dataset[,useColumns])
nc <- ncol(dataset)
nr <- nrow(dataset)

if(!is.null(addrect))
{
  if((is.na(addrect)||!is.numeric(addrect)||addrect < 0) && !is.null(nc))
    addrect=autoDetectAddrect(dataset)

  addrect <- max(1, min(round(addrect), nc))
  if(order == 'hclust' && addrect > 1) #enable adding rectangle by type=full
    type <- 'full'
}

##############Main Visualization script###########
if(nc > 1 && nr > 1){

  M <- cor(dataset, use="pairwise.complete.obs")
  corrplot(M, method=method, order=order, type=type, addrect=addrect,
           mar = defMar, tl.col = tl.col, tl.cex=tl.cex,
           number.digits=number.digits, number.cex=number.cex, addCoef.col=addCoef.col)
}else{ #empty correlation plot
  plot.new()
  pbiWarning<-paste(pbiWarning, "Not enough input dimensions", sep="\n")
}

if(showWarnings)
  title(main = NULL, sub = pbiWarning, outer = FALSE, col.sub = "gray60", cex.sub = 0.75)


Si tienen errores con la libreria es necesario que identifiquen donde se instalo y se utilice 
__1.5.Analisis del Reporte__
De acuerdo al resultado obtenido de forma visual, se procede a evaluar el comportamiento y la ubicacion gráfica de las tres metricas, donde se pretende definir que tan rentable es aplicar o no, descuentos a las ventas


##2.MODELO DE ARBOLES DE DECISION (libraryRequireInstall("rpart"),("rpart.plot"),("RColorBrewer"))

__2.1.Instalación de librerias__
El modelamiento de Correlacion requiere principalmente de una libreria, la cual se instala desde __RStudio__, alli se ubica una ventana en la parte inferior derecha, donde se da clic en __Packages__ luego clic en __Install__, en la ventana flotante se digita la libreria __rpart__, posteriormente clic en __install__ y se visualiza el proceso de instalación en la ventana de __console__ del costado izquierdo.
Este proceso se repite para las librerias: __rpart.plot__ y __RColorBrewer__

__2.2.Fuente de datos__
Aqui se usarán las tablas previamente cargadas, basicamente se tomaran los siguientes campos: (clientes[gender]), (clientes[maritalstatus]), (clientes[yearlyincome]), (ventas[salesamount])

__2.3.Diseño del Reporte__
Se arrastra al lienzo el visualizador llamado __R Script Visual__, se parametriza de la siguiente forma: Values=(clientes[gender]), (clientes[maritalstatus]), (clientes[yearlyincome]), (ventas[salesamount]), en este orden respectivamente, inmediatamente se visualizan las cuatro metricas en el Editor de R, posteriomente se plasma la receta predefinida del codigo requerido para visualizar ploteada la informacion para su respectivo análisis

__2.4.Analisis del Reporte__
De acuerdo al resultado obtenido de forma visual, se procede a evaluar el comportamiento y la distribución gráfica de las cuatro metricas, donde se pretende definir la agrupacion de los mejores clientes principalmente, por sus ingresos anuales y su estado civil, data que se puede tomar a nivel porcentual


##3.MODELO DE CLUSTER KMEANS (libraryRequireInstall("nloptr"),("seriation"),("NbClust"),("cluster"),("car"),("scales"),("fpc"),("mclust"),("apcluster"),("vegan"))

__3.1.Instalación de librerias__
El modelamiento de Correlacion requiere principalmente de una libreria, la cual se instala desde __RStudio__, alli se ubica una ventana en la parte inferior derecha, donde se da clic en __Packages__ luego clic en __Install__, en la ventana flotante se digita la libreria __nloptr__, posteriormente clic en __install__ y se visualiza el proceso de instalación en la ventana de __console__ del costado izquierdo.
Este proceso se repite para las librerias: __seriation__, __NbClust__, __cluster__, __car__, __scales__, __fpc__, __mclust__, __apcluster__, __vegan__

__3.2.Fuente de datos__
Asi como se realizó en el taller uno, se exporta un archivo .csv desde una tabla creada en power bi, esta tabla requiere la siguiente información parametrizada en el siguiente orden:  Values=(clientes[educationocupation]), (clientes[gender]), (clientes[maritalstatus]), (clientes[spanisheducation]), (clientes[yearlyincome]), (ventas[orderquantity])

__3.3.Importacion de datos__
En power bi, clic en la opcion de __obtener datos__, clic en __text/CSV__, se ubica el archivo en la ruta donde se haya guardado y clic en __cargar__; de esta forma ya se tiene en formato tabla los datos requeridos y que se pueden visualizar al costado derecho de la herramienta

__3.4.Diseño del Reporte__
Se arrastra al lienzo el visualizador llamado __R Script Visual__, se parametriza de la siguiente forma: Values=(education,ocupation,yearlyincome,orderquantity), en este orden respectivamente, inmediatamente se visualizan las tres metricas en el Editor de R, posteriomente se plasma la receta predefinida del codigo requerido para visualizar ploteada la informacion para su respectivo análisis

__3.5.Analisis del Reporte__
De acuerdo al resultado obtenido de forma visual, se procede a evaluar el comportamiento y la distribución gráfica de las cuatro metricas, donde se pretende definir la agrupacion de los mejores clientes principalmente, por sus ingresos anuales, su ocupacion y nivel educativo, data que se puede tomar a nivel porcentual

*Nota: Cada visualizador permite configurar sus fuentes, sus formatos y sus colores, en la pestaña de parametrizacion llamada __Formato__*

