## 1. Conectese a la fuente de datos indicada

### Seleccione la pase de datos OLTP

Person.Person
Ventas. SalesOrderHeader
Sales.SalesTerritory


Trabajar con datos de SQL Server en Power BI Desktop
¿Cuál es la mejor manera de proporcionar inteligencia empresarial (BI) de autoservicio a los datos que se guardan en SQL Server en las instalaciones? No, al parecer, Power BI 2.0 es el servicio alojado en la nube, pero Power BI 2.0 Desktop. Si mover su base de datos a Azure no es una opción, el escritorio de Power BI 2.0 aún podría traer sonrisas a las caras de sus puntos de acceso de BI.

En julio, Microsoft anunció la disponibilidad general de Power BI 2.0, el reemplazo oficial de Power BI para Office 365 (Power BI 1.0). Desde entonces, se han hecho muchas cosas para mejorar el servicio y su extensa línea de informes y capacidades analíticas.

Power BI ofrece inteligencia de negocios de autoservicio (BI) a los trabajadores del conocimiento, analistas de negocios y cualquier otra persona que necesite obtener una visión rápida de los datos. Con Power BI, puede crear informes que contengan una variedad de visualizaciones completas, publicar esas visualizaciones en su tablero, compartir la información con otros usuarios y acceder al panel de control y a los informes desde sus dispositivos móviles.

Sus visualizaciones de Power BI pueden basarse en datos de una amplia gama de fuentes. Por ejemplo, puede recuperar datos de servicios como Google Analytics, GitHub, Zendesk o Visual Studio en línea, o puede extraer datos de archivos locales o OneDrive. Power BI también admite varias opciones de bases de datos, incluida Azure SQL Database, Azure SQL Data Warehouse, una instancia tabular de SQL Server Analysis Services (SSAS) y Spark on Azure HDInsight, como puede ver en la siguiente figura.

2266-576877e6-b9e6-4858-b6b1-eedd1f15a78

La figura muestra la página de Power BI a la que navega para conectarse a uno de los tipos de fuente de la base de datos. Comienza haciendo clic en el tipo de fuente que desea usar y luego siguiendo las indicaciones en línea para proporcionar la información y las credenciales necesarias.

Sin embargo, lo interesante de todo esto no es qué tipos de fuente de base de datos están incluidos o cómo los configura, sino qué tipo de fuente falta: SQL Server. Power BI no proporciona un conector para una instancia en premisa de SQL Server. Para eso, debe dirigirse a Power BI Desktop.

Presentamos Power BI Desktop
Power BI Desktop proporciona un entorno integrado para recuperar y transformar datos con el fin de definir conjuntos de datos que puede usar para crear informes que contengan diferentes tipos de visualizaciones. Después de haber creado sus conjuntos de datos e informes, puede publicarlos en el sitio web de Power BI, donde puede trabajar con ellos o compartirlos como lo haría con los creados a través de las herramientas web.

Aunque es similar al servicio Power BI de muchas maneras, Power BI Desktop proporciona un entorno más sólido para la transformación de datos, además de poder recuperar datos de una gama más amplia de orígenes, incluido SQL Server.

Para comenzar con Power BI Desktop, primero solo necesita descargar el programa desde el Centro de descarga de Microsoft e instalarlo como lo haría con cualquier otra aplicación de escritorio. Cuando lo inicia, se le presenta la interfaz de usuario (UI) que se muestra en la siguiente figura.

2266-ff7787d0-8ba1-4983-9445-87572fe521d

Obtendremos más en muchos de los detalles de la interfaz de usuario mientras trabajamos en el artículo. Por ahora, la característica importante a tener en cuenta es la barra de herramientas izquierda, que contiene tres opciones para acceder a las vistas que definen el flujo de trabajo de creación de informes.

Vista de informe : cree informes que contengan visualizaciones basadas en los conjuntos de datos transformados. Esta es la vista predeterminada cuando abre Power BI Desktop.
Vista de datos: administre los conjuntos de datos que creó a partir de los datos que obtuvo de las fuentes de destino. Puede crear conjuntos de datos sin que esta vista esté activa.
Vista de relaciones : define las relaciones entre los conjuntos de datos.
Otro componente importante del flujo de trabajo de creación de informes es Query Editor, que se abre en una ventana separada de la interfaz de usuario principal. Aquí es donde transformas tus conjuntos de datos.

El resto del artículo demuestra cómo puede usar Power BI Desktop para recuperar y transformar datos de SQL Server. Creé los ejemplos basados ​​en datos de la base de datos AdventureWorks2014 , que en mi caso, está en una instancia local de SQL Server 2014.

Recuperando datos de SQL Server
El lugar para comenzar, por supuesto, es obtener los datos que necesitamos. Para iniciar una conexión a SQL Server, haga clic en el botón Obtener datos en la cinta Inicio y luego haga clic en SQL Server . Si desea ver todas las fuentes de datos disponibles, puede hacer clic en Más para abrir el cuadro de diálogo Obtener datos (que se muestra en la siguiente figura). A partir de ahí, puede navegar a la opción de SQL Server .

2266-f3e06ebc-3f07-4498-9f52-f93e1c02713

Independientemente del enfoque que tome, se le pedirá que brinde información de conexión, incluida la instancia de SQL Server y, opcionalmente, el nombre de la base de datos. También puede especificar una consulta T-SQL en este momento, si desea ser más preciso al definir los datos que inicialmente devuelve.

Después de conectarse a la instancia de SQL Server, aparece el cuadro de diálogo Navegador , donde puede seleccionar las tablas y vistas que desea importar a Power BI Desktop, como se muestra en la figura siguiente.

2266-5f7ca96b-fade-4248-9e1a-a400de83511

Para nuestra demostración, implementaremos las siguientes tres tablas en Power BI Desktop:

Person.Person
Ventas. SalesOrderHeader
Sales.SalesTerritory
Observe en la parte inferior del cuadro de diálogo del navegador que tiene opciones para cargar los datos o editar los datos. Si hace clic en Cargar , cargará los datos como están, y las tablas se agregarán como conjuntos de datos, que puede ver en la vista de datos. Desde allí, puede iniciar Query Editor para transformar los datos o comenzar a usar los datos para crear visualizaciones. O puede hacer clic en el botón Editar para abrirlo directamente en el Editor de consultas, que es lo que haremos aquí.

Transformando datos en Query Editor
La transformación de los datos es donde comienza toda la diversión. En el Editor de consultas, aplica una serie de pasos a cada conjunto de datos para transformar los datos. El Editor de consultas registra cada transformación en el cuadro Pasos aplicados en la parte inferior del panel Configuración de la consulta . La siguiente figura muestra el conjunto de datos Persona , con dos pasos aplicados.

2266-69abda2b-1af1-457f-9cab-9533bb5601a

De forma predeterminada, un conjunto de datos comienza con los pasos  Fuente y Navegación , que definen la conexión inicial y la recuperación de datos. En este punto, los datos son tal como los importamos de la base de datos de origen.

Nuestro objetivo para la tabla Person.Person es crear un conjunto de datos que incluya solo los nombres y las identificaciones de los representantes de ventas de Adventure Works. Para definir el conjunto de datos, podemos comenzar utilizando la columna PersonType para filtrar todas las filas, excepto aquellas con un valor de SP . Para aplicar el filtro, haga clic en la flecha en la parte superior de la columna y, en el cuadro de diálogo emergente, borre todas las casillas excepto la opción SP , como se muestra en la siguiente figura.

2266-1e644677-c8e4-4b89-a79f-62f143f82ce

Después de hacer clic en Aceptar , el Editor de consultas elimina todas las filas del representante de ventas y agrega un paso denominado Filas filtradas al cuadro Pasos aplicados .

Ahora puede continuar con el siguiente paso, que consiste en eliminar todos menos los BusinessEntityID , FirstName y Apellidos columnas. Para eliminar las otras columnas, haga clic en el encabezado de la primera columna, mantenga presionada la tecla Control y haga clic en los otros encabezados de columna. Después de seleccionar todas las columnas que se eliminarán, haga clic con el botón derecho en el encabezado de una de las columnas seleccionadas y luego haga clic en Eliminar columnas . Query Editor eliminará las columnas y agregará el paso Columnas eliminadas al cuadro Pasos aplicados .

La única transformación que queda es ordenar las filas, según el valor LastName . Para hacerlo, una vez más, haga clic en la flecha en la parte superior de la columna y haga clic en Ordenar ascendente . Esto ordena las filas y agrega el paso Filas ordenadas al  cuadro Pasos aplicados . Debería quedar con un conjunto de datos similar a lo que se muestra en la siguiente figura.

2266-2f2e6d65-13b2-435a-b74d-c6ddec23a18

Hay un par de artículos que vale la pena mencionar en la figura. En primer lugar, tiene un conjunto de columnas en su conjunto de datos que contienen valores extrañamente coloreados llamados Tabla y Valor . Query Editor proporciona esta información para señalar los datos relacionados en otras tablas en los datos de origen. Sin embargo, esta información no aparece en su conjunto de datos final.

También podría haber notado que cambié el nombre del conjunto de datos a SalesReps , para que sea más adecuado para el tipo de datos. Además, ahora tenemos seis pasos en el cuadro Pasos Aplicados . Power BI Desktop retiene estos pasos para que podamos regresar a la consulta en cualquier momento para ver cómo se transformaron los datos y modificar esas transformaciones si es necesario. Incluso podemos mover los pasos hacia arriba o hacia abajo o eliminarlos por completo. Tenga cuidado, sin embargo, cuando comience a cambiar o mover pasos porque puede haber dependencias entre los pasos y podría terminar con resultados inesperados.

No te guiaré en cada paso para transformar los otros dos conjuntos de datos, pero te proporcionaré una descripción general para que puedas hacerlo por tu cuenta. Para la tabla SalesOrderHeader , cambie el nombre a Ventas y aplique las siguientes transformaciones:

Elimine todas las columnas excepto SalesOrderID , OrderDate , SalesPersonID , TerritoryID y Subtotal .
Filtra todas las filas con un valor SalesPersonID de NULL .
Cambie el tipo de datos de la columna OrderDate a Date . Para cambiar el tipo, seleccione la columna y luego, en la cinta Transformar , haga clic en Tipo de datos y luego haga clic en Fecha .
Después de aplicar estas transformaciones, debe terminar con un conjunto de datos similar al que se muestra en la siguiente figura.

2266-1c1f7037-4746-4b97-b57b-59397fe79c0

Para la tabla SalesTerritory , acorte el nombre para excluir el esquema y aplique las siguientes transformaciones:

Elimine todas las columnas excepto TerritoryID , Name , Country Region Code y Group .
Cambie el nombre de la columna CountryRegionCode a la columna CountryCode .
Su mesa final debe parecerse a lo que se ve en la siguiente figura.

2266-08ce9e07-d9f1-48ab-b6de-5eff5fe321a

Eso es todo lo que hay para aplicar transformaciones básicas a un conjunto de datos. En general, Power BI Desktop lo convierte en un proceso intuitivo e indoloro. Estas pueden no ser transformaciones particularmente complejas, pero para algunos usuarios, serán suficientes.

Query Editor incluye muchos otros tipos de transformaciones para realizar tareas como eliminar duplicados, dividir columnas, fusionar consultas, reemplazar valores, pivotar datos o aplicar expresiones matemáticas. Incluso puede acceder al código DAX subyacente al conjunto de datos, como se muestra en la siguiente figura, así como acceder a las expresiones DAX utilizadas para transformar los datos.

2266-29fb76c9-0a38-4d48-9bc9-2b567ae7e27

Por ahora, trabajar con estas expresiones, al igual que otras funciones avanzadas, está fuera del alcance de este artículo (pero tal vez se cubra en uno o dos artículos posteriores). Por ahora, te animo a jugar con las transformaciones y tener una idea de lo que puedes hacer en Query Editor. Mientras tanto, veamos otros dos pasos que podemos tomar en este momento.

Agrupar datos en el Editor de consultas
Power BI Desktop nos permite agrupar datos como podemos en SQL Server. Por ejemplo, supongamos que queremos incluir una visualización en nuestro informe que agregue datos de ventas a lo largo de los años. Un enfoque que podemos tomar es duplicar el conjunto de datos de ventas y usar la copia para crear un conjunto de datos agregado y separado.

Para duplicar el conjunto de datos de ventas en el Editor de consultas, haga clic con el botón derecho en el conjunto de datos en el panel izquierdo y luego haga clic en Duplicar . Cambie el nombre del nuevo conjunto de datos a AnnualSales y luego elimine todas las columnas salvo las columnas OrderDate y SubTotal .

El siguiente paso es extraer los años de los valores en la columna OrderDate . Para hacerlo, seleccione la columna y luego, en la cinta Transformar , haga clic en Fecha , señale Año y luego haga clic en Año .

Lo siguiente que debemos hacer es cambiar el tipo de datos de la columna OrderDate por texto para que nuestras visualizaciones no los trate como números y trate de agregarlos. Para cambiar el tipo, seleccione la columna y luego, en la cinta Transformar , haga clic en Tipo de datos y luego haga clic en Texto .

Ahora estamos listos para agrupar los datos. Para hacerlo, haga clic en el botón Agrupar por en la cinta Transformar . Esto inicia el cuadro de diálogo Agrupar por , que se muestra en la siguiente figura.

2266-e4181d8d-8c70-474c-918a-23b4cbb6389

La figura muestra cómo debe configurar las configuraciones para agregar los valores SubTotal en función de la columna OrderDate . Terminaremos con una columna llamada YearlySales que muestra la cantidad total de ventas para cada año.

A continuación, cambiar el nombre de la OrderDate columna para AñoPedido , haga clic en el nombre de la columna actual y al hacer clic en Cambiar nombre . Debería terminar con un conjunto de datos que se parece al de la siguiente figura.

2266-39dd4f48-b9ac-431c-b70f-16b01e7c54a

Eso es todo lo que hay para agrupar datos. Es posible que haya notado que el cuadro Pasos aplicados incluye todas las transformaciones originales del conjunto de datos de ventas . Puede jugar con ellos si lo desea, o dejar las cosas tal como están. También podría haber vuelto a importar la tabla y agrupado los datos de esa manera.

Recuperando datos de la Web
Antes de terminar con Query Editor, agreguemos un conjunto de datos más. Supongamos que queremos crear una o dos visualizaciones basadas en los valores CountryCode en el dataset SalesTerritory , pero queremos mostrar el nombre real del país. Un enfoque que podemos tomar es extraer esos nombres de algún lugar de la web y agregarlos a nuestros conjuntos de datos.

Resulta que la Wikipedia tiene exactamente lo que necesitamos. Comience haciendo clic en el botón Nueva fuente en la cinta Inicio y luego navegando hacia el tipo de conector web . (Es parte de la categoría Otros ). Al hacer clic en Web , aparece el cuadro de diálogo De la Web , donde ingresa la siguiente URL: https://en.wikipedia.org/wiki/ISO_3166-1.

Cuando aparece el cuadro de diálogo Navegador , se le presenta una lista de tablas disponibles en esa página web, como se muestra en la siguiente figura. Seleccione Elementos de código asignados oficialmente y luego haga clic en Aceptar .

2266-c7ea901a-ad1c-46a7-b82c-8e3fadc7899

El nuevo conjunto de datos se abre en el Editor de consultas. Primero, cambie el nombre del conjunto de datos a CountryCodes y luego aplique las siguientes transformaciones:

Quite todas las columnas excepto el nombre abreviado en inglés (mayúscula / minúscula) y la columna de código Alfa-2 .
Cambie el nombre de la columna de nombre abreviado en inglés (mayúscula / minúscula) a CountryName . También puede cambiar el nombre de la columna de código Alpha-2 si lo desea, pero decidí dejarlo como está por ahora.
Debería terminar con un conjunto de datos similar al que se muestra en la siguiente figura:

2266-a07604f2-16f5-41e9-a3d9-a459c549e42

Observe que se ha agregado una transformación de Tipo modificado al cuadro Pasos aplicados . Cuando Power BI Desktop importó los datos de Wikipedia, actualizó los tipos de columna para ajustarse al entorno de escritorio de Power BI.

Eso es todo lo que tenemos que hacer en el Editor de consultas por ahora. Cierre Query Editor y regrese a la ventana principal de Power BI Desktop. Para salir del Editor de consultas, haga clic en el botón Cerrar y cargar en la cinta Inicio . Los conjuntos de datos ahora estarán disponibles para su visualización en la vista de Datos.

Agregar una columna calculada a una tabla
En la vista de datos, puede revisar sus conjuntos de datos, utilizando el panel Campos a la derecha para navegar a través de los conjuntos de datos y sus columnas. También puede realizar algunas transformaciones, como agregar columnas o medidas calculadas. Tenga en cuenta, sin embargo, que los elementos que cambia en la vista de datos no se reflejan en las consultas guardadas a las que accede a través del Editor de consultas.

Dicho esto, veamos cómo agregar una columna calculada en la vista de datos. Supongamos que queremos agregar una columna al conjunto de datos SalesReps que concatena los nombres y apellidos, con el apellido primero. Llamaremos a la columna Nombre completo . Comience haciendo clic en el botón Nueva columna en la cinta Inicio o Modelado . Esto agregará una columna en blanco llamada Columna y abrirá una barra de fórmula DAX en la parte superior de la ventana principal. Para concatenar los dos valores, ingrese la siguiente expresión en la barra de fórmulas, reemplazando los valores actuales:

Nombre completo = SalesReps [LastName] & "," & SalesReps [FirstName]

Luego, haga clic en la marca de verificación a la izquierda de la fórmula. Esto verificará la expresión de DAX, actualizará la nueva columna y la rellenará con los datos correctos, como se muestra en la figura siguiente.

2266-d513ea08-c5d9-44fd-b61f-e96cccad8ab

Eso es todo lo que necesita hacer para agregar una columna calculada. Por supuesto, puede definir expresiones DAX mucho más complejas que las que hicimos aquí, pero esto debería darle una idea de lo que debe hacer y lo fácil que es en realidad.

Agregar medidas a una mesa
Es tan fácil agregar una medida a un conjunto de datos. Una medida le permite agregar datos a diferentes dimensiones cambiantes. La agregación puede basarse en una o más columnas y aplicarse a sus visualizaciones para proporcionar vistas resumidas de los datos.

Para nuestro ejemplo, vamos a agregar tres medidas al conjunto de datos de ventas . Para crear una medida, haga clic en el botón Nueva medida en la cinta Inicio o Modelado y luego defina la fórmula DAX. La primera medida calcula la suma de los valores SubTotal . Denomine la medida Ventas totales y agregue la siguiente expresión DAX a la barra de fórmulas:

Total Sales = SUM(Sales[SubTotal])
La siguiente medida, denominada Promedio , usa la siguiente expresión para determinar el número promedio de ventas:

Average = AVERAGE(Sales[SubTotal])
Finalmente, agregaremos una medida que cuente el número de ventas, que llamaremos Count . Use la siguiente expresión para esta medida:

Count = COUNT(Sales[SalesOrderID])
Después de haber agregado las tres medidas, su conjunto de datos de Ventas ahora debería verse similar a la siguiente figura.

2266-72b519dc-0e95-4c3a-b6e9-61f9864ffbc

Al igual que las columnas calculadas, las expresiones DAX que utiliza para crear medidas pueden ser mucho más complejas que las que hemos agregado aquí. Cuanto más familiarizado estés con DAX, más variadas serán las medidas que puedas crear.

Gestionar las relaciones entre los datos
Antes de comenzar a crear sus visualizaciones, debe dar un paso más: definir las relaciones entre nuestros conjuntos de datos. Cuando configura por primera vez sus conjuntos de datos, Power BI Desktop intenta identificar relaciones que ya son evidentes. Por ejemplo, si va a la vista de Relaciones, debería ver todos sus conjuntos de datos, con una relación definida entre los datasets Sales y SalesTerritory , en función de la columna TerritoryID en cada conjunto de datos, como se muestra en la figura siguiente.

2266-ffeb9e1e-ade7-49d9-8dab-f56019112ff

Puede ver detalles sobre la relación haciendo clic en el botón Administrar relaciones en la cinta Inicio . Cuando aparezca el cuadro de diálogo Administrar relaciones , seleccione la relación si no está seleccionada y luego haga clic en Editar . El Editar Relación Aparece el cuadro, los detalles acerca de la relación, como se muestra en la siguiente figura.

2266-19de53ac-ba90-4653-ba3b-85e7518dc4d

Como puede ver, la columna TerritoryID en SalesTerritory está relacionada con la columna TerritoryID en Ventas , definida como una relación uno a muchos entre las dos. Si es necesario, puede editar la relación, aunque para uno tan sencillo como este, probablemente no sea necesario.

Si vuelve al cuadro de diálogo Administrar relaciones , también encontrará el botón Detectar automáticamente , que le permite buscar otras relaciones potenciales. Esta característica a veces detectará relaciones que no se detectaron inicialmente o buscará relaciones una vez que los conjuntos de datos hayan cambiado o se hayan agregado nuevos.

Si aún existen todas estas relaciones no detectadas, puede definirlas manualmente haciendo clic en Agregar en el cuadro de diálogo Administrar relaciones . Cuando aparece el cuadro de diálogo Crear relación , puede seleccionar las tablas y columnas en las que basar la relación. Por ejemplo, podemos definir una relación entre la columna BusinessEntityID en el conjunto de datos de SalesReps y la columna SalesPersonID en el conjunto de datos de ventas , como se muestra en la siguiente figura.

2266-020396f3-e824-4394-9861-6d86e1005cd

En este caso, estamos definiendo una relación de uno a muchos, desde SalesReps hasta Ventas . También debe existir una relación entre la columna TerritoryID en el dataset SalesTerritory y la columna de código Alpha-2 en el dataset CountryCodes (uno a muchos desde CountryCodes hasta SalesTerritory ). La siguiente figura muestra la vista de relaciones con todas las relaciones necesarias definidas.

2266-413c501a-2643-4c30-9e5f-a35322e87db

Tener relaciones claramente definidas le permite usar datos de diferentes conjuntos de datos en una sola visualización. Una vez que haya definido sus relaciones, estará listo para comenzar a construir sus informes. Tenga en cuenta que no es necesario que todos sus conjuntos de datos y relaciones estén completamente definidos antes de comenzar a agregar visualizaciones. Siempre puedes regresar y modificar cosas. Sin embargo, hacer cambios después del hecho a veces puede afectar sus visualizaciones de maneras extrañas. Pero como verá, crear visualizaciones tan fáciles que tener que rehacer un poco el trabajo no es gran cosa.

Elaboración de informes
Las capacidades de creación de informes en Power BI son bastante extensas y podrían justificar fácilmente uno o dos artículos propios, pero al menos podemos ver algunos de ellos para ayudarlo a comenzar.

La primera vez que va a la vista Informe, se le proporciona una pizarra vacía (el diseñador del informe), como se muestra en la siguiente figura. Aquí puede agregar visualizaciones, utilizando los conjuntos de datos que definió anteriormente, que se muestran en el panel Campos a la derecha. Justo a la izquierda de ese panel está el panel Visualizaciones , que le brinda las herramientas que necesita para agregar y configurar sus visualizaciones.

2266-d226344b-bbf8-4435-80bb-1489211850a

Comencemos agregando una tabla simple a nuestro informe que muestre el nombre completo de cada representante de ventas, junto con sus cifras de ventas (totales, promedios y número de ventas). Primero, en el panel Campos , haga clic en la columna Nombre completo en el conjunto de datos SalesReps . Esto agregará la tabla inicial al informe, con una columna que muestra los nombres completos. (La visualización de tabla es el tipo de visualización predeterminado).

A continuación, agregamos las medidas que creamos en el conjunto de datos de ventas , comenzando con Total Sales , luego Average y finalmente Count . Una vez más, solo necesita seleccionar las casillas de verificación asociadas con las tres medidas. Solo asegúrate de marcarlos en el orden especificado o en el orden que quieras que se muestren en la visualización.

Eso es todo lo que necesita hacer para crear una visualización de tabla. La siguiente figura muestra cómo se ve la tabla y los campos seleccionados para crearla. Puede cambiar el tamaño o mover la tabla, agregar o eliminar columnas, o crear filtros en las columnas individuales.

2266-2118f628-cf30-48a4-a1c4-eace26df013

Si desea visualizar los datos en una visualización diferente, simplemente haga clic en uno de los botones de visualización en la sección superior del panel de Visualizaciones . De hecho, pruebe algunas de las visualizaciones. Esta puede ser una buena manera de tener una idea de cómo funcionan las diferentes visualizaciones y qué tipo de datos funcionan bien en diferentes situaciones.

Ahora agreguemos una visualización de Gráfico de Donut al informe (el botón de visualización de la esquina inferior derecha). Para agregar la visualización, primero asegúrese de que la tabla no esté seleccionada y luego haga clic en el botón Doughnut Chart . Se agrega una versión gris del gráfico al informe. Luego, seleccione la columna CountryName en el conjunto de datos CountryCodes y luego seleccione la medida Promedio en el conjunto de datos de Ventas . Ahora debería tener una visualización que se parece a la de la siguiente figura.2266-2effb36c-7dc7-4340-acee-278669d5180

2266-f87bea66-8e13-4b7a-b641-6ade5daa6ca

Al igual que con la tabla (o cualquier visualización), puede cambiar el tamaño y moverlo según sea necesario. La parte divertida de este tipo de visualizaciones, cuando se usa junto con una tabla, es que puede seleccionar una sección del gráfico, como Francia , y los datos en la tabla se actualizarán para mostrar los montos de ventas específicos de ese país.

También puede modificar la apariencia de las visualizaciones. El grado en que puede realizar cambios depende del tipo de visualización. Para modificar la configuración de formato, vaya a la pestaña Formato en el panel Visualizaciones haciendo clic en el botón Formato justo debajo de la lista de botones de visualización. (Parece un pincel.) En la pestaña Formato para la visualización del Gráfico de Donut, puede cambiar la configuración relacionada con elementos como etiquetas de datos y categorías o colores de datos, como se muestra en la figura de la derecha.

Para este ejemplo, cambié el título para que diga "Promedio de ventas por condado", establecí el color de fuente en negro y centré la etiqueta, pero puede cambiar el formato como desee. Experimenta con las opciones disponibles para las diversas visualizaciones para ver lo que te gusta. Cada vez que realice un cambio aquí, se refleja inmediatamente en la visualización.

Ahora agreguemos una visualización de mapa al informe. Una vez más, asegúrese de que no se haya seleccionado ninguna visualización, y luego haga clic en el botón Mapa en el panel Visualizaciones . Para la visualización de Mapa, seleccione la columna CountryCode del dataset SalesTerritory , la medida Total Sales del dataset Sales y la columna CountryName del dataset CountryCodes . A continuación, puede configurar el título o aplicar cualquier otro formato que esté disponible para la visualización. Cuando hayas terminado, tu visualización debería verse similar a la que se muestra en la siguiente figura.

2266-2187c831-0a95-4a62-a58c-95f688602a7

Finalmente, agreguemos una visualización de Line and Column Column Chart. Para esto, debe incluir solo la columna OrderYear y Year ly Sales measure del conjunto de datos AnnualSales , que le ofrece una visualización similar a la que se muestra en la siguiente figura. De nuevo, puede formatear la visualización como prefiera, en función de las opciones de formato disponibles para esa visualización.

2266-f6102ea8-34c7-4796-afbd-c53ae3f349a

Cuando haya terminado, debe tener un informe que contenga los mismos elementos que se muestran en la siguiente figura. Asegúrese de guardar su archivo de Power BI Desktop con frecuencia para conservar todo su excelente trabajo. Al nombrar el archivo, tenga en cuenta que este será el nombre utilizado si publica el informe y los conjuntos de datos en el sitio de Power BI.

2266-742a21b0-f889-4025-8843-37b67c038af

Como puede ver, agregar visualizaciones a un informe es relativamente sencillo, una vez que tenga sus conjuntos de datos en su lugar. Y puede cambiar las visualizaciones, cambiar el tamaño y moverlas, o agregar más páginas para visualizaciones adicionales. También puede agregar cuadros de texto o imágenes.

Publicar informes en Power Bi
Una vez que haya configurado sus informes y conjuntos de datos de la forma que desee, puede publicarlos en el sitio de Power BI. Para hacerlo, haga clic en el botón Publicar en la cinta Inicio . Si ya ha iniciado sesión en Power BI, eso es todo lo que necesita hacer. De lo contrario, también deberá proporcionar sus credenciales de Power BI.

En el sitio de Power BI, su informe se agregará a la sección Informes en el panel izquierdo y su conjunto de datos aparecerá en la sección Conjuntos de datos . A cada uno se le asignará el nombre que usted denominó su archivo de Power BI Desktop. A partir de ahí, puede trabajar con los informes y conjuntos de datos al igual que con los creados en el sitio de Power BI.

Otra tarea que puede realizar en el sitio de BI es fijar las visualizaciones de su informe a un tablero. Por ejemplo, supongamos que ha creado un panel llamado Ventas de Adventure Works y desea agregar nuestras cuatro visualizaciones al informe. Para hacerlo, simplemente haga clic en el icono de Pin Visual en la parte superior derecha de la visualización y se agregará al tablero, como se muestra en la siguiente figura.

2266-a3723fac-9e01-4b3f-813e-3e0cff4dab6

Al trabajar con visualizaciones en un tablero, está limitado a contenedores que tienen un tamaño fijo, pero puede mover las visualizaciones y ajustarlas para que quepan en los contenedores. Como puede ver en la figura, he usado tres contenedores de diferentes tamaños. Observe también que agregué un par de visualizaciones de otro informe (una muestra disponible para Power BI).

Puede hacer más en Power BI, por supuesto, pero tendrá que esperar un artículo diferente. Mientras tanto, otra característica divertida en Power BI es la capacidad de acceder a sus informes y paneles de Power BI desde un dispositivo móvil. Por ejemplo, la siguiente figura muestra el tablero como se ve en un iPad.

2266-29fdedf8-bffc-4910-b3cb-dc343765eb8

Al igual que los informes en Power BI Desktop, puede interactuar con las visualizaciones. Por ejemplo, si toca la visualización de Gráfico de buñuelos, aparece y le permite girar el círculo para que pueda ver los datos sobre un país específico, como se muestra en la siguiente figura.2266-a8011bbb-7d97-4f64-867c-adc3aceb13f

También puede realizar varias otras tareas, como ver los informes o especificar ciertas visualizaciones como favoritos. Microsoft proporciona aplicaciones para dispositivos móviles iOS, Android y Windows. La mejor parte de la plataforma Power BI, que incluye las aplicaciones móviles, Power BI Desktop y el sitio de Power BI, es que una cuenta básica es gratuita y usted tiene acceso completo a todo lo que hemos cubierto aquí. Y si opta por una cuenta de Power BI Pro a $ 9.99 por mes, tiene más opciones para consumir datos e integrar sus informes.

Mucho más de donde vinieron
Solo hemos examinado superficialmente las muchas cosas que puede hacer con Power BI y Power BI Desktop, especialmente cuando se trata de transformar datos. Pero lo que cubrimos debería darle una idea del flujo de trabajo básico y qué tan fácil es comenzar.

La capacidad de utilizar Power BI Desktop para conectarse a una instancia en premisa de SQL Server hace que la plataforma sea aún más atractiva. Puede crear conjuntos de datos e informes de SQL Server localmente, publicarlos en el sitio de Power BI y compartir el sitio con otros usuarios, quienes luego pueden crear informes propios basados ​​en los datos. Power BI y Power BI Desktop también brindan otras opciones para compartir. De hecho, como una herramienta para proporcionar a los usuarios con BI de autoservicio, la plataforma de Power BI tiene mucho que ofrecer.