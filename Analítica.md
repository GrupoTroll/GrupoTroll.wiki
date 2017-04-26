**Instalación de paquetes**
Para la construcción de las gráficas a partir de la data extraída en R utilizaremos el paquete de ggplot2, ya que admite objetos de clase Data.Frame y nos permitirá dibujar gráficas más dinámicas y gestión de leyendas visualmente más atractivas.
En nuestro desarrollo, hemos utilizado otras librerías para dar formato a los objetos de clase Data.Frame como reshape2 y sqldf. La librería reshape2 permite modificar su formato y preparar la data para ser tratada con la librería ggplot2. La librería sqldf permite modificar de forma sencilla Data.Frames dentro de R introduciendo sentencias SELECT optimizando el código.

**Gráficas **

Las gráficas realizadas son:

Comentarios, shares y likes totales de la página:
* Gráfica de líneas a lo largo del tiempo.
* Gráfica de barras a lo largo del tiempo.    
* Gráfica de barras dinámica por día de la semana.

* Gráfica de barras por día de la semana.   
* Gráfica de barras por franja horaria. 
* Gráfica de barras dinámica por tipo de publicación.
* Gráfica de pastel dinámica por tipo de publicación.

Reacciones totales de la página:
* Gráfica de líneas a lo largo del tiempo.
* Gráfica de barras a lo largo del tiempo     	 
* Gráfica de barras con la posibilidad de elegir entre las variables a representar (love,wow,sad,angry,haha)
* Gráfica de barras por día de la semana.
* Gráfica de barras por franja horaria.     

Tipo de publicación (video, link, photo, status):
* Gráfica de barras del número de publicaciones por tipo a lo largo del tiempo.
* Gráfica de barras con el tipo de publicación por franja horaria.	


