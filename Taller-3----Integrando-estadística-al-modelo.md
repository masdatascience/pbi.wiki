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


###.MODELO DE CLUSTER KMEANS (libraryRequireInstall("nloptr"),("seriation"),("NbClust"),("cluster"),("car"),("scales"),("fpc"),("mclust"),("apcluster"),("vegan"))

__3.1.Se facilita archivo cluster_kmeans.csv, el cual es un subconjunto seleccionado de nuestra base de datos; este archivo  se debe exportar a la herramienta de diseño de reportes (power bi), para que se pueda visualizar como un objeto sobre el cual se creará el modelo con 'R'__

__3.2.Este análisis se fundamenta en la concentración de los clientes por su nivel educativo, su ocupacion, sus ingresos anuales y la cantidad de accesorios que adquieren__

__3.3.Se seleccionan las variables sobre el visualizador de 'R', se crea el código para visualizar ploteado el modelo__

__3.4.Se colocan las conclusiones que permita evaluar el modelo__

*Taller finalizado*

