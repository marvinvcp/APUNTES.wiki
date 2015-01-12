#[Diferencia entre IP publica y Privada](http://windowsespanol.about.com/od/RedesYDispositivos/f/IP-Fija-IP-Dinamica-DHCP.htm)
![GOOGLE](http://grabilla.com/0510c-713357c1-1b9e-4d9f-8917-a4c7624ecc1e.png)

IP Pública

Es la que tiene asignada cualquier equipo o dispositivo conectado de forma directa a Internet. Algunos ejemplos son: los servidores que alojan sitios web como Google, los router o modems que dan a acceso a Internet, otros elementos de hardware que forman parte de su infraestructura, etc.

Las IP públicas son siempre únicas. No se pueden repetir. Dos equipos con IP de ese tipo pueden conectarse directamente entre sí. Por ejemplo, tu router con un servidor web. O dos servidores web entre sí.

Cuál es mi IP púbica

IP Privada

Se utiliza para identificar equipos o dispositivos dentro de una red doméstica o privada. En general, en redes que no sean la propia Internet y utilicen su mismo protocolo (el mismo "idioma" de comunicación).

Las IP privadas están en cierto modo aisladas de las públicas. Se reservan para ellas determinados rangos de direcciones. Son estos:

Para IPv4

De 10.0.0.0 a 10.255.255.255

172.16.0.0 a 172.31.255.255

192.168.0.0 a 192.168.255.255

169.254.0.0 a 169.254.255.255


NOTA:
Este último rango se destina al "direccionamiento automático de IPs privadas" (APIPA). Se activa cuando falla el mecanismo normal para asignarlas.

Saber tu IP privada
Para IPv6
El equivalente en el IPv6 a las IP privadas es lo que se llama "Dirección Local Única" (ULA, por Unique Local Address).

Simplificando, las ULAs son las IP que empiezan por FD en el formato IPv6. Como FD03:2880:2110:CF01:0ACE:0000:0000:0009.
¿Cómo se usan en la práctica las IP privadas?

Para que tengan sentido antes tienes que configurar una red en tu casa u oficina. Imagina que esa red la componen un PC fijo, un laptop portátil, una impresora y un router de acceso a Internet.

Cada elemento de la red tendrá su propia IP dentro de los rangos que has visto antes. Por ejemplo, 192.168.1.1 (el router), 192.168.1.2 (el PC fijo), 192.168.1.3 (el laptop) y 192.168.1.50 (la impresora en red).

Si quieres ampliar tu red, no tienes más que asignar otra IP al nuevo PC, la nueva impresora o los adaptadores de red adicionales que puedas instalar. Siempre en los rangos admitidos.

Estas IP deben ser únicas dentro de una misma red. Cada equipo o dispositivo ha de tener la suya, distinta de la de los demás. De lo contrario habría problemas. Sería como si dos vecinos tuvieran el mismo nombre y la misma dirección física. El cartero nunca sabría a quién corresponde la carta que les envíen.

Las IP privadas sí pueden repetirse en redes distintas (como en la tuya y la de una empresa). Los equipos o dispositivos con esas IP pueden conectarse entre sí SÓLO dentro de la red a que pertenecen. No hay conflictos porque las redes están separadas. Igual que no los hay entre dos direcciones físicas iguales de ciudades distintas.

Para conectar una red privada con Internet (u otra red) hace falta una especie de traductor. Es una función del router llamada NAT, por las siglas de Network Address Translation (Traducción de Dirección de Red).

El NAT sirve de puente o intermediario. Permite cosas como poder entrar desde tu PC (que tiene una IP privada) en el servidor donde está un sitio web (que tiene una IP pública).
###¿Que es FQDN?
Un FQDN (sigla en inglés de fully qualified domain name) es un nombre que incluye el nombre de la computadora y el nombre de dominio asociado a ese equipo. Por ejemplo, dada la computadora llamada «serv1» y el nombre de dominio «bar.com.», el FQDN será «serv1.bar.com.»; a su vez, un FQDN asociado a serv1 podría ser «post.serv1.bar.com.». En los sistemas de nombre de dominio de zonas, y más especialmente en los FQDN, los nombres de domino se especificarán con un punto al final del nombre.
###¿Enumera Servicios de Servidores.Ejemplo de WEB ?
####Servidor de Correo:
Es el servidor que almacena, envía, recibe y realiza todas las operaciones relacionadas con el e-mail de sus clientes.
####Servidor Proxy:
Es el servidor que actúa de intermediario de forma que el servidor que recibe una petición no conoce quién es el cliente que verdaderamente está detrás de esa petición.
####Servidor Web:
Almacena principalmente documentos HTML (son documentos a modo de archivos con un formato especial para la visualización de páginas web en los navegadores de los clientes), imágenes, videos, texto, presentaciones, y en general todo tipo de información. Además se encarga de enviar estas informaciones a los clientes.
####Servidor de Base de Datos:
Da servicios de almacenamiento y gestión de bases de datos a sus clientes. Una base de datos es un sistema que nos permite almacenar grandes cantidades de información. Por ejemplo, todos los datos de los clientes de un banco y sus movimientos en las cuentas.
####Servidores Clúster:
Son servidores especializados en el almacenamiento de la información teniendo grandes capacidades de almacenamiento y permitiendo evitar la pérdida de la información por problemas en otros servidores.
####Servidores Dedicados:
Como ya expresamos anteriormente, hay servidores compartidos si hay varias personas o empresas usando un mismo servidor, o dedicados que son exclusivos para una sola persona o empresa.
####Servidores  de imágenes:
Recientemente también se han popularizado servidores especializados en imágenes, permitiendo alojar gran cantidad de imágenes sin consumir recursos de nuestro servidor web en almacenamiento o para almacenar fotografías personales, profesionales, etc. Algunos gratuitos pueden ser: www.imgur.com, www.photobucket.com, www.flickr.com de Yahoo, o picasaweb.google.com de Google.

###¿Que es un servidor y un cliente?
un servidor es una computadora en donde se almacenan las paginas web con todos sus datos a la cual se puede acceder desde cualquier parte a esos archivos o paginas 

y un cliente FTP es un progrma por el cual administras la conexion y datos a un servidor atravez del puerto FTP que en ingles significa FILE TRANSFER PROTOCOL o protocolo de transferencia de archivos
