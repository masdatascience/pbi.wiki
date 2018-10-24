#CASO DE NEGOCIO: MEJORAMIENTO DE LA ESTRATEGIA COMERCIAL DE ADVENTURE WORKS, FUNDAMENTADO EN LA DEMOGRAFIA DE LOS CLIENTES

##TALLER 1: MODELAMIENTO BASICO DE LAS VENTAS POR CLIENTE, ARTICULO Y SU UBICACION GEOGRAFICA

###1.IDENTIFICACION DE LAS TABLAS

__1.0.Ejecutar Sql Server Management Studio, la conexión es a: masdatascience.database.windows.net el usuario de la bd: lectura  la contraseña es: Uuxwp7Mcxo7Khy?    la base de datos es: dwh2014bac  base de datos de Adventure Works__

__1.1.Ingreso al entorno de base de datos, para hacer consulta y sensibilización de los datos a requerirse__

###2.DISEÑO DE REPORTES

__2.1.Desde el servicio de análisis, se obtienen las tablas requeridas, teniendo en cuenta que la fuente es SQL Server__

__2.2.Las tablas quedan visibles al costado derecho del diseñador; para validar la relación que genera Power BI, se da clic en el botón "RelationShip"  estas tablas son: DimCustomer, DimProduct, DimPromotion, DimSalesTerritory, FacInternetSales__

__2.3.Los visualizadores son el apoyo técnico y funcional para la elaboración de los reportes__

__2.4.Crear una Matriz que permita visualizar la cantidad de venta (FacInternetSales[SalesAmount]) de los clientes (Dimcustomer[Firstname]) en sus respectivos paises (DimSalesTerritory[SalesTerritoryCountry])__

__2.5.Crear un diagrama de columnas con titulo, donde se puedan visualizar las ventas en cantidades (FacInternetSales[SalesAmount]) por género de los clientes (DimCustomer[Gender]) y ubicación geográfica (DimSalesTerritory[SalesTerritoryCountry])__

__2.6.Crear una Tabla donde se visualicen las cantidades vendidas (FacInternetSales[OrderQuantity]), la valorización de las mismas (FacInternetSales[SalesAmount]) y los costos (FacInternetSales[TotalProductCost]) de cada articulos (DimProduct[EnglishProductName])__

__2.7.Crearle a la consulta anterior un filtro por los tipos de promociones existentes (Dimpromotion[EnglishPromotionName])__

__2.8.Crear una tabla con todas las caracteristicas demograficas del cliente, incluido su nombre y el monto de la venta (DimCustomer[Names Full],[Gender],[MaritalStatus],[YearlyIncome],[TotalChildren],[SpanishEducation],[SpanishOcupation],[ModelName],[SalesAmount])__

__2.9.Importar la tabla anterior como un archivo separado por comas; visualizarlo externamente en la hoja de cálculo__

__2.10.Crear filtro de Paises  (DimSalesTerritory[SalesTerritoryCountry])__

*Recomendación: el archivo exportado se usará como insumo para análisis a nivel de mineria, este archivo desde un pbix nuevo se importa y quedará visible como una tabla de consulta*  

##TALLER 2: MODELAMIENTO AVANZADO DE LAS VENTAS POR CLIENTE, ARTICULO Y SU UBICACION GEOGRAFICA

###1.AGRUPACION DE CAMPOS EN TABLA DE CLIENTES

__1.1.Crear una columna donde se integre el nombre y apellido del cliente, separandolo con un espacio y el nombre de la columna es "Name Full", se realiza por la opcion de union de columnas__

###2.DISEÑO DE REPORTES Y METRICAS

__2.1.Para organizar las formulaciones a parametrizar, se debe crear una tabla llamada "Indicadores"__

__2.2.Crear las formulas correspondientes a la sumatoria de las cantidades vendidas (sum[OrderQuantity]), la sumatoria de las ventas (sum[salesamount]), la sumatoria del costo de ventas (sum[totalproductcost]); en formato de numero entero__

__2.3.Calcular el margen estandar ((ventas-costo)/ventas), condicionando la formula para que no genere error; en formato de porcentajes con un decimal__

__2.4.Crear el filtro nuevamente de las promociones, pero aquí se deben resaltar a nivel de filtro los unicos conceptos que aplican en la venta__

__2.5.Crear un nuevo filtro para los años (facinternetsales[orderdate])__

__2.6.Crear un tacometro para evaluar el margen porcentual total de acuerdo a los filtros que se apliquen__

__2.7.Crear un gráfico de lineas donde se evalúe por género [Gender], que color de bicicleta (dimproduct[color]) tiene mayor demanda__

__2.8.Crear un gráfico de dispersión donde se evaúe por pais (DimSalesTerritory[SalesTerritoryCountry]), la venta (indicator[sales]) y el costo (indicators[cost]) por su margen (indicators[margin]) generado__

__2.9.Crear un gráfico donde se muestren Jerarquias de datos condensados, donde se pueda navegar entre el nivel educativo (dimcustomer[englisheducation]) y la ocupación (dimcustomer[englishoccupation]) del cliente por su venta__

__2.10.Crear gráfica de barras donde se pueda evaluar la tendencia del margen (indicators[margin]) generado en el rango de un año (facinternetsales[orderdate])__

__2.11.Crear una Matriz que permita hacer drill down con el siguiente orden: Pais (DimSalesTerritory[SalesTerritoryCountry]), Clientes (Dimcustomer[Firstname]), Articulos (DimProduct[EnglishProductName]); los valores a visualizar son los creados en la tabla de Indicadores: cantidades, ventas, costos y margen. Cambiar los nonbres que se visualizan__

*Nota: Usar nombre claros a nivel de visualización*

##TALLER 3: MODELAMIENTO EN R

###1.MODELO DE CORRELACION (libraryRequireInstall("corrplot"))

__1.1.Se facilita archivo correlation.csv, el cual es un subconjunto seleccionado de nuestra base de datos; este archivo  se debe exportar a la herramienta de diseño de reportes (power bi), para que se pueda visualizar como un objeto sobre el cual se creará el modelo con 'R'__

__1.2.Este análisis se fundamenta en la aplicación de los descuentos comerciales, para evaluar que tan rentable es aplicar descuentos o no a las ventas__

__1.3.Se seleccionan las variables sobre el visualizador de 'R', se crea el código para visualizar ploteado el modelo__

__1.4.Se colocan las conclusiones que permita evaluar el modelo__

__1.5.La codificación por practicidad se puede crear en RStudio, donde se pueden ir instalando por demanda los paquetes__

library(corrplot,lib.loc="ubicacion completa de instalacion ") 

library(corrgram,lib.loc="C:/..../R/win-library/3.5") 

dataset[is.na(dataset)] <- 0 

num_columnas <- sapply ( dataset , is.numeric ) 

correlaciones <- cor ( dataset [, num_columnas ]) 

corrplot ( correlaciones, method = 'color' )





###2.MODELO DE ARBOLES DE DECISION (libraryRequireInstall("rpart"),("rpart.plot"),("RColorBrewer"))

__2.1.Se facilita archivo decision_tree.csv, el cual es un subconjunto seleccionado de nuestra base de datos; este archivo  se debe exportar a la herramienta de diseño de reportes (power bi), para que se pueda visualizar como un objeto sobre el cual se creará el modelo con 'R'__

__2.2.Este análisis se fundamenta en la rentabilidad aplicada de acuerdo al estado civil de los clientes y sus preferencias por articulos__

__2.3.Se seleccionan las variables sobre el visualizador de 'R', se crea el código para visualizar ploteado el modelo__

__2.4.Se colocan las conclusiones que permita evaluar el modelo__


library("rpart")
library("rpart.plot")
library("RColorBrewer")


#format numbers to fixed number of digits after the floating point
d2form  =  function(x, p  =  2) {if(is.numeric(x)) format(round(x, p), nsmall  =  p)}

#automatically convert columns with few unique values to factors
convertCol2factors<-function(data, minCount  =  3)
{
  for (c in 1:ncol(data))
    if(is.logical(data[, c])){
      data[, c]  =  as.factor(data[, c])
    }else{
      uc<-unique(data[, c])
      if(length(uc) <=  minCount)
        data[, c]  =  as.factor(data[, c])
    }
  return(data)
}

#compute root node error 
rootNodeError<-function(labels)
{
  ul<-unique(labels)
  g<-NULL
  for (u in ul) g  =  c(g, sum(labels == u))
  return(1-max(g)/length(labels))
}

replaceFancyRpartPlot<-function (model, main  =  "", sub  =  "", palettes, ...) 
{

  num.classes <- length(attr(model, "ylevels"))
  
  default.palettes <- c("Greens", "Blues", "Oranges", "Purples", 
                        "Reds", "Greys")
  if (missing(palettes)) 
    palettes <- default.palettes
  
  missed <- setdiff(1:6, seq(length(palettes)))
  palettes <- c(palettes, default.palettes[missed])
  numpals <- 6
  palsize <- 5
  pals <- c(RColorBrewer::brewer.pal(9, palettes[1])[1:5], 
            RColorBrewer::brewer.pal(9, palettes[2])[1:5], RColorBrewer::brewer.pal(9, 
                                                                                    palettes[3])[1:5], RColorBrewer::brewer.pal(9, palettes[4])[1:5], 
            RColorBrewer::brewer.pal(9, palettes[5])[1:5], RColorBrewer::brewer.pal(9, 
                                                                                    palettes[6])[1:5])
  if (model$method  ==  "class") {
    yval2per <- -(1:num.classes) - 1
    per <- apply(model$frame$yval2[, yval2per], 1, function(x) x[1 + 
                                                                   x[1]])
  }
  else {
    per <- model$frame$yval/max(model$frame$yval)
  }
  per <- as.numeric(per)
  if (model$method  ==  "class") 
    col.index <- ((palsize * (model$frame$yval - 1) + trunc(pmin(1 + 
                                                                   (per * palsize), palsize)))%%(numpals * palsize))
  else col.index <- round(per * (palsize - 1)) + 1
  col.index <- abs(col.index)
  if (model$method  ==  "class") 
    extra <- 104
  else extra <- 101
  rpart.plot::prp(model, type  =  2, extra  =  extra, box.col  =  pals[col.index], 
                  nn  =  TRUE, varlen  =  0, faclen  =  0, shadow.col  =  "grey", 
                  fallen.leaves  =  TRUE, branch.lty  =  3, ...)
  title(main  =  main, sub  =  sub)
}




###############Upfront input correctness validations (where possible)#################

pbiWarning<-""
pbiInfo<-""

dataset <- dataset[complete.cases(dataset[, 1]), ] #remove rows with corrupted labels
dataset  =  convertCol2factors(dataset)
nr <- nrow( dataset )
nc <- ncol( dataset )
nl <- length( unique(dataset[, 1]))

goodDim <- (nr  >=minRows && nc  >= 2 && nl  >= 2)


##############Main Visualization script###########
set.seed(randSeed)
opt  =  NULL
dtree  =  NULL

if(autoXval)
  xval<-autoXvalFunc(nr)

dNames <- names(dataset)
X <- as.vector(dNames[-1])

form <- as.formula(paste('`', dNames[1], '`', "~ .", sep  =  ""))

# Run the model
if(goodDim)
{
  for(a in 1:maxNumAttempts)
  {
    dtree <- rpart(form, dataset, control  =  rpart.control(minbucket  =  minBucket, cp  =  complexity, maxdepth  =  maxDepth, xval  =  xval)) #large tree
    rooNodeErr <- rootNodeError(dataset[, 1])
    opt <- optimalCPbyXError(as.data.frame(dtree$cptable))
    
    dtree<-prune(dtree, cp  =  opt$CP)
    if(opt$ind > 1)
      break;
  }
}

#info for classifier
if( showInfo && !is.null(dtree) && dtree$method  ==  'class')
  pbiInfo <- paste("Rel error  =  ", d2form(opt$relErr * rooNodeErr), 
                 "; CVal error  =  ", d2form(opt$xerror * rooNodeErr), 
                 "; Root error  =  ", d2form(rooNodeErr), 
                 ";cp  =  ", d2form(opt$CP, 3), sep  =  "")

if(goodDim && opt$ind>1)
{
  #fancyRpartPlot(dtree, sub  =  pbiInfo)
  replaceFancyRpartPlot(dtree, sub  =  pbiInfo)
  
  
}else{
  if( showWarnings )
    pbiWarning <- ifelse(goodDim, paste("The tree depth is zero. Root error  =  ", d2form(rooNodeErr), sep  =  ""), 
                                     "Wrong data dimensionality" )
  
  plot.new()
  title( main  =  NULL, sub  =  pbiWarning, outer  =  FALSE, col.sub  =  "gray40" )
}
remove("dataset")



###.MODELO DE CLUSTER KMEANS (libraryRequireInstall("nloptr"),("seriation"),("NbClust"),("cluster"),("car"),("scales"),("fpc"),("mclust"),("apcluster"),("vegan"))

__3.1.Se facilita archivo cluster_kmeans.csv, el cual es un subconjunto seleccionado de nuestra base de datos; este archivo  se debe exportar a la herramienta de diseño de reportes (power bi), para que se pueda visualizar como un objeto sobre el cual se creará el modelo con 'R'__

__3.2.Este análisis se fundamenta en la concentración de los clientes por su nivel educativo, su ocupacion, sus ingresos anuales y la cantidad de accesorios que adquieren__

__3.3.Se seleccionan las variables sobre el visualizador de 'R', se crea el código para visualizar ploteado el modelo__

__3.4.Se colocan las conclusiones que permita evaluar el modelo__

*Taller finalizado*

