## Construcción de la API de Facebook

Para la construcción de la API de Facebook se crea previamente una cuenta de desarrollador de Facebook, obteniendo así permisos para proceder a la creación de la API. 

**¿Cómo me hago cuenta de desarrollador de Facebook?**
Si no tenemos cuenta previa, procederemos a crear una cuenta de Facebook y una cuenta de desarrollador en Facebook Developer, respectivamente, para poder registrar una nueva aplicación. Desde Facebook Developer haremos clic en el apartado Mis Aplicaciones > Añadir una nueva aplicación. Necesitaremos anotar nuestro App Id (Identificador de la aplicación) y App Secret para poder utilizar la cuenta a posteriori, y proceder a la creación de la API.

**¿Para qué necesitamos la API?**
La API de Facebook es una plataforma para la creación de aplicaciones que están disponibles para miembros de la red social de Facebook.  A través de la aplicación, podremos obtener información del perfil, preferencias de usuarios, y utilizar las interacciones sociales, reacciones y otros datos relevantes, para su posterior explotación. 

La API de Facebook permite, entre otras funcionalidades, agregar contexto social a las aplicaciones utilizando datos de perfil, amigos, páginas, grupos, fotos y eventos. La API utiliza el protocolo RESTful y las respuestas están en formato JSON.

**Autentificación de las páginas**
Las consultas API requieren el uso de un token de acceso (Access Token). Este tipo de token es necesario cada vez que la aplicación llama al API para obtener información. El token es válido de forma temporal. Inicialmente, su duración es de 2 horas pero es posible obtener un token de duración extendida válido durante 2 meses. 
Para ello accedemos a https://developers.facebook.com/tools/accesstoken/ .

Si hacemos click en el botón Debug nos dirige a otra página donde podremos solicitar nuestro token de acceso extendido (Extended Access Token), tras introducir nuestra contraseña de Facebook. 

Cabe destacar que esta herramienta está basada en la versión 2.9 , por lo que muchas de las funciones tienen múltiples restricciones y solo permiten el uso del paquete de un modo muy limitado. 

**Recopilación de ID de las páginas y Extracción de datos de Facebook**

Comenzaremos extrayendo las URL de las páginas de Facebook y obteniendo el ID de cada página para su posterior recopilación de datos (Scraping). Para ello usaremos la página https://findmyfbid.com/ que permite obtener el número identificativo de la página introduciendo su URL. En nuestra herramienta de consulta hemos implementado con éxito la mejora de admitir cualquier URL de cualquier página de Facebook, por lo que no sería necesario obtener un ID de la página, evitando el paso antes mencionado.
También hemos implementado con éxito la posibilidad de usar un archivo Excel en formato .csv con los números identificativos o las URL de las páginas de interés, para cargarlas en la base de datos mongoDB de manera automatizada y realizar consultas posteriormente.

**Extracción de los datos con el paquete Rfacebook. **

El paquete Rfacebook proporciona una interfaz y funciones que permiten acceder a la API de Facebook para obtener información sobre publicaciones, comentarios, preferencias, páginas o grupos que mencionan palabras clave y mucho más.
Procederemos a instalar los paquetes Rfacebook (permite el acceso a Facebook App via R) y RCurl. 

`install. packages("Rfacebook")
install. packages("RCurl")
Cargaremos los paquetes:
Library (Rfacebook)
Library(Rcurl)
`

**¿Qué datos podemos sacar con el paquete Rfacebook?**

Para realizar las consultas necesitaremos extraer la data de las páginas de Facebook mediante scraping y aplicaremos una serie de funciones contenidas en nuestro paquete de Rfacebook que nos permitirá obtener todos los datos necesarios para la consulta.
GetPage (información sobre una página de Facebook pública). Esta función nos permitirá sacar el número de likes, comentarios, compartidos y reacciones de los posts de dicha página. También facilita información como link o texto de la publicación.
Get Post (información sobre un post de una página de Facebook pública) Esta función nos permitirá sacar el número de likes del post, y los comentarios y número de likes y respuestas a cada comentario del post.
Get Reactions (total de reacciones a un post de una página de Facebook pública).
Get Shares (lista de usuarios de Facebook que comparten de forma pública un post de una página de Facebook pública).
Search Group (busca el ID de una página o grupo de Facebook).
Search Pages (busca páginas de Facebook que mencionen o contengan una serie de caracteres)
Existen otro tipo de funcionalidades que permiten sacar más información con dicho paquete, pero debido a la limitación del token utilizado no podremos extraerla. Para dicha extracción sería necesaria la construcción de otro token que admita permisos de administrador o que pueda acceder a páginas privadas.
 
**¿Qué datos obtenemos?**

Como consecuencia de la limitación del token y los problemas de autorización que conlleva, nos limitaremos al uso de la función getPage() para páginas públicas de Facebook.
`getPage(page, token, n , since = NULL, until = NULL, feed = FALSE, reactions = TRUE, verbose=TRUE)`

Argumentos:

* page: ID o nombre de página de Facebook
* token: Código de acceso temporal para acceder a la API de Facebook.
* n:  número máximo de publicaciones de la página que devuelve.
* since: fecha de inicio de la búsqueda.
* until: fecha de fin de la búsqueda.
* feed:  Si toma el valor TRUE, la función también devolverá los comentarios de otros usuarios y no solo los del administrador de la página.
* reactions: Si toma el valor TRUE, incluirá el número total de reacciones de tipo: love, haha, wow, sad, angry.
* verbose: por defecto TRUE, mostrará información adicional por la consola.

El resultado de la consulta es un conjunto de n publicaciones hechas por la página en el periodo de tiempo especificado con los siguientes campos:

* id: Identificador de la publicación.
* likes_count: contador de likes de la publicación.
* from_name: nombre de la página que hace la publicación.
* type: tipo de publicación (video, link, photo, status).
* comments_count: contador de comentarios de la publicación.
* shares_count: contador de las veces que ha sido compartida la publicación.
* love_count, haha_count, wow_count, sad_count, angry_count : contadores de cada uno de los tipos de reacciones que ha tenido la publicación.
* created_time : fecha de creación de la publicación. Este campo lo usaremos para obtener una serie de columnas de fecha que utilizaremos en las gráficas de resultados.

Una vez obtenido el dataframe de los datos, crearemos un documento .json usando el paquete RJSONIO para transformar el dataframe. Este documento será el que almacenaremos en nuestra base de datos de MongoDB.


