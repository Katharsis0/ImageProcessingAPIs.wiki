# Image Processing API: Proyecto 1 de Algoritmos y Estructuras de Datos 2

## Descripción del Problema:
Se plantea la creación de un programa que está compuesto por un cliente y un servidor, desarrollados en el lenguaje de programación C++, en el cual se lleve a cabo el procesamiento de imágenes que son introducidas por el usuario a través del cliente. El programa deberá lidiar con limitaciones como disponer de un ancho de banda limitado por lo que se deberá enviar por partes la imagen del cliente al servidor. La comunicación entre el cliente y servidor se realizará por medio de un API(Application Programming Interface, por sus siglas en inglés). 
Posteriormente, el procesamiento de imágenes por parte del servidor consta de la aplicación de filtros seleccionados por el usuario a través del cliente, los cuales serán:
* **Gaussian Blur**: un filtro suavizador que reduce el ruido en una imagen
* **Escala de Grises**
* **Control de Brillo**: se podrá aumentar o disminuir el brillo en una imagen
* **Corrección de gamma**: Asigna más bits a sombras que a las luces para poder percibir mejor todos los colores en la imagen

## Diagrama de Clases
<img width="2171" alt="DiagramUml" src="https://user-images.githubusercontent.com/51306347/193316515-ea2e789c-955b-4041-916d-ee229fb3f4da.png">


## Algoritmo de Paginación
El algoritmo de paginación consiste en una fragmentación del mensaje a enviar del cliente al servidor y viceversa, considerando que existiera una limitación de ancho de banda. Se fragmentaran los mensajes en pedazos de 10kb que se enviarán uno tras otro desde el cliente o el servidor hasta el otro que sea el que esté recibiendo el mensaje. El que lo reciba guardará en una variable cada pedazo que reciba del mensaje hasta que se reciba un identificador que indique que ya se terminó de recibir el mensaje y este ya sea utilizable por el cliente o el servidor que recibió el mensaje.

## Comunicación Cliente Servidor
El cliente consiste en un socket que envía un mensaje que sea recibido como un referencia de una dirección de memoria donde se encuentra el string del mensaje, el cual será enviado de forma continua dividendo el mensaje en x partes de 10kb cada una, dependiendo del tamaño del string del mensaje a enviar. De igual forma el server recibirá la instrucción completa, el mensaje que constará de la imagen y lo que se desea hacer con esta y este recibirá cada parte de 10kb hasta que reciba un identificador que indique el final del mensaje y entonces proceda a ejecutar la instrucción. 
Seguidamente el Servidor ejecutará la instrucción y enviará nuevamente la imagen modificada desde el servidor de la misma forma que hace el cliente para enviar el mensaje, con los datos de la imagen modificada y un identificador de cuando termina. De esta forma estaría construida la comunicación desde el cliente al servidor y viceversa.

## Historias de Usuario
* Yo como: Usuario
Quiero: Comunicar una aplicación como cliente con una aplicación como servidor
Para: Enviar instrucciones de un cliente a un servidor para obtener un resultado de parte de este

* Yo como: Usuario
Quiero: Aplicar filtros a una imagen
Para: Modificar la apariencia de una imagen a través del manejo de los bits de esta

* Yo como: Usuario
Quiero: Enviar datos a través de un ancho de banda limitado
Para: Manejar el envió de datos eficientemente a través de anchos de banda que no permitan el transito de gran cantidad de datos a la vez y así poder enviar hasta archivos pesados sin limitaciones

## Enlace a Azure
El enlace al azure del proyecto se encuentra [aquí](https://dev.azure.com/hvsebas/Proyecto%20I%20-%20Image%20Processing%20APIs)