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