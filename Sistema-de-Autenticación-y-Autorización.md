# Sistema de Autenticación y Autorización

***

## Introducción

En este apartado se documentará todo el sistema de autenticación, identificando los miembros que intervienen a lo largo del proceso, así como detallando cada uno de los pasos que tiene lugar a la hora de llevar a cabo la autenticación

## Miembros que Intervienen

Antes de presentar el diagrama, debemos conocer quiénes son los miembros que participarán en este sistema:

* **Cliente**: Será el navegador web que utilice el usuario (Ejemplos: Chrome, Firefox, Edge, Opera).
* **Servidor**: Será la API (desplegada en la nube) a la que llegarán las peticiones del cliente.
* **Realtime Database**: Base de datos NO-SQL en la que se almacenan todos los datos de los usuarios, acompañados de sus roles.
* **Firebase\* Resource Server**: Servicio ofrecido por la nube de Google, será la entidad que firme los tokens JWT para proporcionar una mayor seguridad.

> Aunque es cierto que Firebase ofrece soluciones que ya vienen hechas para facilitar todo el proceso de autenticación, en este proyecto no se hace uso de absolutamente ninguna de estas soluciones, ya que no sería posible evaluar la codificación de este apartado. Por este motivo, se ha configurado Firebase como un "Resource Server", cuya única función es firmar los tokens JWT, así aportando una mayor seguridad que si los firmara en mi API. 

> _(La firma de un token JWT sería la parte conocida como _Signature_, identificada por el carácter "z" en este ejemplo: `xxxxx.yyyyy.zzzzz`_ 
 

## Proceso detallado

En este apartado, se explicará todo el proceso que tiene lugar desde que el usuario rellena el formulario de "Iniciar Sesión" (vamos a asumir que se ha registrado previamente) hasta que se le autentica y autoriza en Exilum:

![Diagrama_Auth](https://i.ibb.co/7V36bXh/Captura-de-pantalla-2024-05-20-153307.png)

1. Los datos del formulario de login que ha rellenado el cliente se envían al servidor  

2. El servidor comprueba que estos datos corresponden con aquellos de la Realtime Database, en la que se almacenan tanto los usuarios como sus roles.
3. Si los datos corresponden, la base de datos devuelve un "OK" acompañado de los roles del mismo usuario. Esta respuesta se envía al servidor.
3.5. El servidor se prepara para crear un token JWT que será devuelto al usuario posteriormente. Este JWT incluye los roles del usuario (obviamente encriptados).
4. Se manda la petición al Firebase Resource Server para que esté firme el token.
5. El Firebase Resource Server devuelve el token preparado al servidor
6. El token es devuelto al cliente, acompañado de un _refreshToken_ que se utilizará para que el mismo usuario obtenga nuevos tokens sin tener que pasar por el formulario de nuevo (los tokens originales solo duran una hora, por motivos de seguridad).
6.5. El cliente guarda el token y el refreshToken en la IndexedDB del navegador.
7. Al mismo tiempo que ocurre el paso 6, El servidor decodifica el token para obtener los roles del usuario y los envia al cliente
8. Por último, el cliente almacena el rol correspondiente dentro de su Session Storage.
> Es importante darse cuenta de que el cliente podría modificar los valores de su Session Storage en cualquier momento, asignándose a sí mismo el rol de `ADMIN`. Esto es completamente inútil y solo servirá para ver la barra de navegación del administrador (sin datos importantes), ya que todas las solicitudes se validan en el lado del servidor