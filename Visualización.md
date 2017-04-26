Shiny es un paquete de R que permite crear aplicaciones web sin conocimientos de  HTML o JavaScript. Con Shiny es posible convertir aplicaciones clásicas de R (scripts) en aplicaciones web interactivas. 
Para ejecutar Shiny se necesita un fichero ui.r, encargado de construir la parte visible de la aplicación web, y un fichero server.r, donde definimos la función server. Además se puede incluir un fichero global.r para cargar variables globales y funciones, que será llamado desde el archivo server.r al cargar la aplicación.
La estructura de la interfaz de usuario puede ser de varios tipos. En nuestro desarrollo, la herramienta de consulta es de tipo fluidPage, que incluye dos secciones:

**sidebarPanel:** barra lateral de contenido. En esta sección tendremos recuadros para introducir texto, botones interactivos, paneles desplegables de selección múltiple,... En nuestra  herramienta de consulta, esta sección incluye dos cajas: en una de ellas se introducirá la URL de la página a buscar, mientras que la otra procederá al borrado de datos de la página de Facebook deseada introduciendo su URL; un desplegable para elegir el intervalo de tiempo de representación (60, 30 o 15 días), y una serie de controles para modificar los parámetros de las gráficas. 

**mainPanel:** panel principal de contenido. En esta sección veremos el resultado de la consulta: gráficas, texto,...etc.
