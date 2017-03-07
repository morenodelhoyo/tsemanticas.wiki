+ Data cleaning: Eliminación de información que se pueda considerar erronea

+ Semantic Enrichment: Se incluye información adicional a la simplemente geométrica y temporal
	- Traject. Segmentation: Se dividen las trayectorias en trozos. La más evidente es Stops y Motions
	- Para ello necesitariamos la información del tiempo (Segun el tiempo pasado en una misma localización se ditinguen las paradas)
	- Si no la tenemos, podemos basarnos en algorimos clásicos de clústering (kNN o alguna parecida). Ver como lo he hecho yo en Matlab.
	
+ Anotation of the Trajectory: Al tener los stops y motions, podemos buscar en el SIG y deducir en que localización ha realizado las paradas. La ruta se transforma en el tipo de localizaciones que se visitan. 
	- Aquí entran en juego los POI.
	
+ Query by anotation: Ya podemos pedir al sistema consultas como "que tipo de establecimientos se visitan un viernes a las 12:00"

+ Knowledge Discovery: Observar si se pueden extraer patrones generalistas de esas consultas.
	- Árboles de Rutas