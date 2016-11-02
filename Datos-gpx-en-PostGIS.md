He estado realizando algunas pruebas con los mapas osm y los datos gpx.
* He conseguido cargar los mapas osm en postgis mediante la herramienta osm2pgsql. Esto parece haber funcionado bien.
* He incluido datos gpx de una ruta (la de León-Formigal) con la herramienta gdal (ogr2ogr) y también parece que funciona bien.
* El problema que encuentro hasta ahora es que no ha incluido el nombre de usuario, por tanto, no se podrían hacer consultas sobre usuarios
* He instalado QGIS que permite seleccionar la Base de Datos donde se almacena todo lo anterior y permite visualizar los puntos, calles, etc.

* El problema que se sigue teniendo es la falta de un usuario en algún campo dentro de la Base de Datos para poder consultarlo posteriormente.
* Desde este programa también se puede consultar la ruta gpx introducida pero si las capas que te muestro arriba se han cargado en el cuadro inferior izquierdo, la traza gpx no se visualiza. Entiendo que porque sale de las coordenadas que se muestran en este momento o por algún error del programa. Eliminando estas capas y añadiendo las restantes (pertenecientes a los datos gpx).Es decir, la ruta que he cargado con gdal.
