# Clases
AutoRaster esta compuesto por 4 clases las cuales hacen posible su funcionamiento

###  `rasterFile()` 
Esta clase representa todo lo que una imagen landsat podría tener, ya sea su nombre, banda
metadata etc. Cabe destacar que esta clase posee un atributo de tipo metadata que da acceso a los valores descritos en esta. Sus métodos son:

* `__init__(filepath)` Este método es el constructor de la clase, cuando se hace una referencia es necesario entregarle a la clase la dirección (filepath) en la que el archivo raster se encuentra para poder trabajar con el. 
Ejemplo: `a = rasterFile("D:\imagenraster.tif")`

* `getDriver()` Este método retorna el formato de la imagen raster. Ejemplo `a.getDriver()` retorna GTIFF por que la imagen en el ejemplo anterior era de extensión tif.

* `getSize(infoType)` Este método retorna el tamaño de pixeles en el eje x, eje y o bien el numero de capas por el que esta compuesta la imagen raster. Para esto es necesario entregarle el parámetro que queremos conocer Ejemplo: `a.getSize("cont")` devuelve en este caso 1 ya que solo esta compuesto por 1 capa la imagen raster. `a.getSize("x")` devuelve el tamaño en el eje X y finalmente `a.getSize("y")` devuelve el tamaño en el eje y.

* `getProjection()` Este método retorna la proyección de la imagen raster.

* `get.GeoTransform()` Este método retorna la transformación geográfica de la imagen raster.

* `getDataType()` Este método retorna el tipo de valor numérico empleado en la matriz de la imagen raster. Ejemplo:`a.getDataType()` retornaría valores de punto flotante de 32 bits.

###  `metaData()` 
Esta clase tiene como objetivo facilitarle a la clase rasterFile el almacenamiento de la información contenida en el fichero de metadata de una imagen raster. Esto lo hace guardando en una lista cada linea del archivo metadata. Sus métodos son:

* `__init__(filepath, band)` Este método es el constructor de la clase, cuando se hace una referencia es necesario entregarle a la clase la dirección (filepath) en la que el archivo de metadata se encuentra para poder trabajar con el y ademas la banda en cuestión de la imagen raster. 
Ejemplo: `a = metaData("D:\imagenraster_MTL.txt", "B3")` 

* `getFilePath()` Este método retorna la dirección del archivo metadata.

* `getMetaData()` Este método retorna la lista de python con toda la metadata en esta.

* `getValue(indexOf)` Este método retorna el valor numérico del parámetro que se desee obtener dentro de la lista con la metadata. Ejemplo `a.getValue(1)` retornara el valor numérico de lo que se encuentre en la linea 2 del fichero de metadata (recordar que las listas parten de 0 por lo que si queremos algo de la linea 2 debemos restar 1).

* `getMinReflectance()` Este método retorna la mínima reflectancia contenida en la metadata.

* `getMaxReflectance()` Este método retorna la máxima reflectancia contenida en la metadata.

* `getMinRadiance()` Este método retorna la mínima radiancia contenida en la metadata.

* `getMaxRadiance()` Este método retorna la máxima radiancia contenida en la metadata.

* `getMinQuantizeCal()` Este método retorna la mínima quantizeCal contenida en la metadata.

* `getmaxQuantizeCal()` Este método retorna la máxima quantizeCal contenida en la metadata.

* `getRadianceMult()` Este método retorna el valor de la radiancia mult.

* `getRadianceAdd()` Este método retorna el valor de la radiancia add.

* `getReflectanceMult()` Este método retorna el valor de la reflectancia mult.

* `getReflectanceAdd()` Este método retorna el valor de la reflectancia add.

* `getSunAzimuth()` Este método retorna el azimuth del sol.

* `getSunElevation()` Este método retorna la elevación del sol.

* `getEarthDistance` Este método retorna la distancia del sol en dias julianos.

* `getCloudCover()` Este método retorna el porcentaje de cobertura nubosa de la imagen. 

###  `rasterCalculator()` 
Esta clase representa todo lo que es posible calcular a partir de imágenes raster, sus métodos son:

* `createRaster(type, sizeX, sizeY, bandNumber, projection, geoTransform, filepath)` Este método facilita la creación de una imagen raster temporalmente vacía (hasta que se escriba en ella). Para esto es necesario entregarle el tipo de datos del que estará compuesta, el numero de pixeles en el eje x, numero de pixeles en el eje y, numero de bandas por las que estará compuesta, su proyección, transformación geográfica y por ultimo la dirección en la que se desee guardar.

* `checkMetadata(type)` Este método verifica la compatibilidad del programa con el tipo de archivo que se trabaja. 

* `ndvi(redBand, nearRedBand, outFile)` Este método realiza el calculo del indice NDVI, para lo cual es necesario entregarle la banda roja, la banda infrarroja cercana y el archivo de salida. Cabe destacar que las bandas que necesita recibir deben ser de tipo rasterFile.

* `ndii(nirBand, swir1Band, outFile)` Este método realiza el calculo del indice NDII, para lo cual es necesario entregarle la banda infrarrojo cercano, y la banda de infrarrojo lejano 1. Cabe destacar que las bandas que necesita recibir deben ser de tipo rasterFile.

* `toa(raster, outFile)` Este método realiza el calculo para convertir los valores digitales (DN) a valores de reflectancia de una imagen raster. Para esto es necesario entregarle la banda que se desea transformar, y la dirección en la que se desea guardar el fichero. Cabe destacar que la imagen que necesita recibir debe ser de tipo rasterFile.

###  `listDirMaker()` 
Esta clase facilita el recorrer un árbol de directorios a partir de un directorio tope o inicial, con el fin de encontrar todas las imágenes con extensión ".tif" o la extensión que se desee (se debe modificar el código fuente). Para finalmente guardar todas las direcciones encontradas en una lista de python. Sus métodos son:

* `__init__(path)` Este método es el constructor de la clase, cuando se hace una referencia es necesario entregarle a la clase la dirección inicial o tope (path) desde la cual se realizara la recursividad del árbol de directorios.
Ejemplo: `a = listDirMaker("D:\)` Buscara desde el disco D: hacia adentro.

* `walktree(top, callback)` Este método realiza la recursividad y reporta mediante los ficheros encontrados según los parámetros descritos anteriormente (si son imágenes tif, entonces reportara cada vez que encuentre una). Necesita el directorio inicial o tope, y un método que le permita realizar los reportes.

* `visitfile(fullname,file,path)` Este método se encarga de realizar el reporte cuando se encuentra un archivo que cumpla con los parámetros descritos anteriormente. Para ello es necesario entregarle el nombre completo el archivo y la dirección encontrada. Este método ademas guarda en la lista de manera iterativa los ficheros que va encontrando.

* `getdirList()` Este método retorna la lista con todas las direcciones que cumplan con los parámetros definidos anteriormente.

* `getIndexOf()` Este método retorna el total de coincidencias que se encontraron, a modo de ejemplo si en total en el disco D: habían 500 imágenes en distintos directorios dentro del disco D:, entonces este método retornara 500.

# Aplicacion

A modo de ejemplo, gracias a las clases descritas anteriormente fue posible construir un script el cual procesa automáticamente todas las imágenes encontradas en un directorio dado por el programador. Para posteriormente también de manera automática realizar el calculo TOA, NDVI y NDII. A cada una de estas imágenes respectivamente siguiendo una serie de patrones definidos por el programador.

`try:
		totalArchivos = listDirMaker("D:\IMAGENES LANDSAT\Imagenes").getdirList()
		print "Se encontraron ",totalArchivos.__len__(),"imagenes raster."
		lastRaster = ""
		currentRaster = ""
		calculadora = rasterCalculator()
		
		for indice in range(len(totalArchivos)):
			currentRaster = rasterFile(totalArchivos[indice])
			#En el indice cero el primero es igual al ultimo, y se crea el directorio respectivo 
			if(indice == 0):
				newDir = "C:\Users\Public\imagenes"+"\\"+currentRaster.name
				try:
					lastRaster = currentRaster
					os.makedirs(newDir)
					print "Los resultados para las imagenes "+currentRaster.name+" se guardaran en "+newDir 
				except OSError:
					pass
			#Despues se rigue esta norma para la creacion de directorios, si el raster actual tiene distinto nombre que el anterior
			#Entonces hay que crear un nuevo directorio para el actual raster trabajado
			if(currentRaster.name != lastRaster.name):
					newDir = "C:\Users\Public\imagenes"+"\\"+currentRaster.name
					try:
						os.makedirs(newDir)
						print "Los resultados para las imagenes "+currentRaster.name+" se guardaran en "+newDir
					except OSError:
						pass
			print "Se ha cargado "+currentRaster.name+", en la banda "+currentRaster.band
			
			if(currentRaster.band == "B61" or currentRaster.band == "B62"):
				print "Esta es la banda B61 o la banda B62, no se procesaran"
			else:
				print "Calculando TOA para la banda "+currentRaster.band+" de la imagen "+currentRaster.name
				calculadora.toa(currentRaster, newDir+"\\"+currentRaster.name+"_"+currentRaster.band+"_TOA.TIF")
				currentRaster = rasterFile(newDir+"\\"+currentRaster.name+"_"+currentRaster.band+"_TOA.TIF")
				if(indice == 0):
					lastRaster = currentRaster
				
			if(lastRaster.band == "B3" and currentRaster.band == "B4" and lastRaster.name == currentRaster.name):
				print "Calculando NDVI para el archivo "+currentRaster.name
				calculadora.ndvi(lastRaster, currentRaster, newDir+"\\"+currentRaster.name+"_NDVI.TIF")
			else:
				if(lastRaster.band == "B4" and currentRaster.band == "B5" and lastRaster.name == currentRaster.name):
					print "Calculando NDII para el archivo "+currentRaster.name
					calculadora.ndii(lastRaster, currentRaster, newDir+"\\"+currentRaster.name+"_NDII.TIF")
				
			print indice," de ",totalArchivos.__len__()," completados"	
			lastRaster = currentRaster
			#print totalArchivos[indice]
		
		
	except OSError:`