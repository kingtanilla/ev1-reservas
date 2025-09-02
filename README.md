# ev1-reservas
evaluacion 1 sistema de reservas con django

Ev 1: Sistema de reservas de Restaurante con Django

1.- Servidor web vs servidor de aplicaciones

Se encarga de entregar contenido estático y dinámico a través de internet, actuando como el punto de contacto inicial para las solicitudes del navegador del usuario. En cambio, un servidor de aplicaciones (como Gunicorn o uWSGI) es un software especializado en ejecutar el código de tu aplicación, procesando las solicitudes dinámicas que le llegan del servidor web y generando el contenido que finalmente se entrega al usuario.

•	Función del servidor web:

Entrega de contenido:
Su tarea principal es alojar y entregar los archivos de un sitio web (HTML, imágenes, CSS, etc.) a los navegadores de los usuarios. 
Gestión de solicitudes HTTP:
Manejan las solicitudes de los clientes y devuelven el contenido solicitado utilizando el protocolo HTTP. 
Servicio de contenido estático:
Son muy eficientes sirviendo archivos estáticos (como una imagen o un archivo CSS) porque suelen almacenarlos en caché. 
Reenvío a servidores de aplicaciones:
Para contenido dinámico (generado por el propio código de la aplicación), el servidor web puede reenviar esas peticiones a un procesador o servidor de aplicaciones más especializado.

•	Función del servidor de Aplicaciones:
Ejecución de código:
Traducen las solicitudes del servidor web a un formato que su aplicación pueda entender y ejecutar. 
Procesamiento de contenido dinámico:
Ejecutan el código de la aplicación (escrito en Python, por ejemplo) para generar el contenido web que se solicita. 
Interfaz con la aplicación:
Actúan como un puente entre el servidor web y tu aplicación, permitiendo que el código de la aplicación se ejecute de manera eficiente. 
Manejo de procesos:
Gestionan los procesos de la aplicación, asegurando que el código se ejecute cuando es necesario y que los resultados se envíen de vuelta al servidor web.


•	Diferencias Clave 
Nivel de responsabilidad:
El servidor web opera en un nivel más alto, recibiendo la solicitud inicial del cliente. El servidor de aplicaciones trabaja en un nivel más bajo, interactuando directamente con el código de la aplicación.
Contenido principal:
Los servidores web son ideales para servir contenido estático, mientras que los servidores de aplicaciones son para ejecutar la lógica y generar contenido dinámico.
Uso conjunto:
Lo más común es que funcionen juntos: un servidor web (Nginx o Apache) recibe todas las peticiones, sirve el contenido estático directamente, y reenvía las peticiones de contenido dinámico a un servidor de aplicaciones (como Gunicorn o uWSGI) para que este último ejecute el código de la aplicación.











2.- Protocolo DNS
El proceso de resolución de DNS para reservasrestaurante.com
1. El usuario escribe el nombre:
Cuando introduces reservasrestaurante.com en tu navegador, tu dispositivo inicia una búsqueda de DNS. 
2. Comprobación de la caché local:
El primer paso es buscar la dirección IP en la caché de DNS local del dispositivo para ver si ya tiene la información. Si es así, el proceso termina rápidamente. 
3. Consulta al resolver de DNS (ISP):
Si no se encuentra en la caché local, tu dispositivo envía la solicitud al resolver de DNS de tu proveedor de servicios de Internet (ISP). 
4. Consulta al servidor raíz:
El resolver de DNS contacta a un servidor raíz, que es el punto de partida de la jerarquía de DNS. 
5. Consulta al servidor de TLD:
El servidor raíz lo dirige a un servidor de dominio de nivel superior (TLD), en este caso, el servidor para .com. 
6. Consulta al servidor autoritativo:
El servidor de TLD lo envía al servidor de nombres autoritativo para reservasrestaurante.com, que es el servidor que tiene la información definitiva sobre ese dominio. 
7. Respuesta con la dirección IP:
El servidor autoritativo devuelve la dirección IP asociada a reservasrestaurante.com. 
8. Viaje de regreso:
La dirección IP viaja de regreso por la misma ruta hacia tu dispositivo. 
9. Conexión con el servidor:
Tu navegador usa esta dirección IP para conectarse directamente al servidor donde está alojado el sitio web de reservasrestaurante.com, permitiéndote ver la página.





3.- Modelo vs Vista en Django

El Modelo se encarga de la lógica y la estructura de los datos de la base de datos, siendo el puente para interactuar con ella usando el ORM. La Vista es la capa que contiene la lógica de negocio, procesando las solicitudes HTTP, interactuando con los Modelos para obtener o modificar datos, y finalmente, pasando esta información a la Plantilla para su presentación.  


4.- HTTPS vs HTTP

HTTPS es esencial para los sistemas que manejan datos sensibles porque cifra la comunicación, impidiendo que actores maliciosos intercepten y lean la información, autentifica la identidad del sitio web, protegiendo contra la suplantación y el phishing, y aumenta la confianza de los usuarios al ver el ícono de un candado seguro en el navegador.


Ventajas de usar HTTPS para datos sensibles
Cifrado de datos:
A diferencia de HTTP, que transmite información en texto plano, HTTPS utiliza protocolos SSL/TLS para cifrar los datos. Esto significa que, incluso si un atacante intercepta los datos durante la transferencia, no podrá entenderlos ni utilizarlos. Esta es la principal protección para información sensible como números de tarjetas de crédito o datos personales. 

Autenticación y confianza:
HTTPS también autentifica la identidad del servidor, verificando que la página web que el usuario está visitando es legítima y no una copia fraudulenta. Esto previene ataques de phishing y genera confianza en los usuarios, que pueden reconocer la seguridad de un sitio por el ícono de un candado en la barra del navegador. 

Prevención de ataques:
El cifrado y la autenticación que proporciona HTTPS ayudan a proteger a los usuarios de ataques "man-in-the-middle", donde un tercero se interpone en la comunicación para robar o modificar datos.
