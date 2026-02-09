# Geolocalizacion
Uso de API de Geolocalización

<img width="1918" height="1033" alt="image" src="https://github.com/user-attachments/assets/0636f7b6-6f10-4fef-931e-ae71c1235c6b" />
<img width="1919" height="1028" alt="image" src="https://github.com/user-attachments/assets/893c3ec7-f2a5-41d7-806f-a8d220f55fad" />

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
#Explicación general del código del proyecto

El presente proyecto consiste en el desarrollo de una aplicación web utilizando el framework Flask, la cual hace uso de una API de geolocalización proporcionada por OpenStreetMap (Nominatim) para obtener coordenadas geográficas a partir de un texto ingresado por el usuario y mostrar dicha ubicación en un mapa interactivo.

El archivo principal del proyecto es app.py, el cual contiene la lógica del servidor. En este archivo se importa la línea:

from flask import Flask, render_template, request

Esta instrucción importa clases y funciones específicas del paquete Flask. La clase Flask es el núcleo de la aplicación web y se utiliza para crear la instancia principal del sistema. La función render_template permite generar dinámicamente páginas HTML a partir de archivos ubicados en la carpeta templates, haciendo uso del motor de plantillas Jinja2. Por su parte, request es un objeto que permite acceder a los datos enviados por el usuario en las peticiones HTTP, como los valores de formularios o parámetros enviados por la URL.

Posteriormente, se utiliza la instrucción:

import requests

Esta línea importa la librería externa requests, la cual se emplea para realizar peticiones HTTP salientes desde Python hacia servicios externos. En este proyecto, dicha librería se utiliza para comunicarse con la API de Nominatim de OpenStreetMap, a diferencia del objeto request de Flask, que se encarga únicamente de manejar las peticiones entrantes del usuario.

La línea:

app = Flask(__name__)

crea la instancia de la aplicación Flask. El objeto app es el encargado de definir las rutas, manejar las solicitudes y ejecutar el servidor web. El parámetro __name__ es una variable especial de Python que indica el nombre del módulo actual y permite a Flask localizar correctamente las carpetas templates y static.

A continuación, se define la ruta principal de la aplicación mediante @app.route('/'). Esta ruta renderiza el archivo index.html, el cual contiene un formulario donde el usuario puede ingresar el nombre de un lugar. Dicho archivo HTML pertenece a la carpeta templates y representa la página inicial del sistema.

Cuando el usuario envía el formulario, se accede a la ruta /map. En esta ruta se utiliza request.args.get('lugar') para obtener el texto ingresado por el usuario. Este valor es utilizado para realizar una consulta a la API de Nominatim, utilizando el endpoint https://nominatim.openstreetmap.org/search. Se envían parámetros como el texto del lugar (q), el formato de respuesta (json) y un límite de resultados. Además, se incluye un encabezado User-Agent, el cual es obligatorio para el uso correcto de la API.

La respuesta obtenida de la API es convertida a formato JSON, y a partir de ella se extraen la latitud, la longitud y el nombre normalizado del lugar. Estos datos son enviados al archivo map.html mediante la función render_template.

El archivo map.html se encarga de mostrar el mapa interactivo utilizando la librería Leaflet, la cual se integra mediante CDN. En este archivo se crea un contenedor para el mapa y, mediante JavaScript, se inicializa el mapa centrado en las coordenadas obtenidas. También se añade una capa de OpenStreetMap y un marcador que muestra el nombre del lugar consultado. Las variables de latitud, longitud y nombre son insertadas dinámicamente gracias al motor de plantillas Jinja2.

Por último, el archivo styles.css, ubicado en la carpeta static, se utiliza para definir los estilos visuales de la aplicación, como colores, tipografía, diseño del contenedor y tamaño del mapa. Flask reconoce automáticamente esta carpeta para servir archivos estáticos como hojas de estilo.

En conjunto, el proyecto integra Flask para el manejo del servidor y las rutas, la librería requests para el consumo de la API de geolocalización, OpenStreetMap para la obtención de coordenadas y Leaflet para la visualización del mapa, logrando así una aplicación web funcional que permite buscar y mostrar ubicaciones geográficas de manera interactiva.

<img width="949" height="735" alt="image" src="https://github.com/user-attachments/assets/93398c3f-630c-4d2a-a463-28af1867ebf8" />

<img width="940" height="473" alt="image" src="https://github.com/user-attachments/assets/dc44bc9b-7502-47e2-bac0-9157eb440956" />

<img width="950" height="668" alt="image" src="https://github.com/user-attachments/assets/e17f814c-6d07-430e-a02a-278fcb516c90" />

<img width="774" height="644" alt="image" src="https://github.com/user-attachments/assets/4665708a-eaa3-4a5e-9e88-a8bc8257a352" />
