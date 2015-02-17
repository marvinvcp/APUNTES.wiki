##Crear pagina en github o wikipedia con las siguientes cuestiones.##


1.Diferencia entre SMTP Y POP,POP3, IMAP caracteristicas de cada uno, ventajas y desventajas, enlaces a paginas o vídeos de interés.

**Diferencias:**

Existen tres estándares que utilizan actualmente la mayoría de servicios de correo electrónico (email). Estos son el SMTP, el POP3 y el IMAP. El estándar SMTP son las siglas de Simple Mail Transfer Protocol (Protocolo Simple de Transferencia de Correo). POP es el acrónimo de Post Office Protocol (Protocolo de Oficina Postal). Aunque pueda sonar algo confuso, POP es el protocolo de almacenamiento de email mientras que SMTP es el protocolo de envío y recepción. POP3 es la tercera versión desarrollada del estándar POP. IMAP (Internet Message Access Protocol) es otro protocolo de almacenamiento más moderno que POP3 y con más posibilidades.

Si hacemos una analogía con el correo postal, el protocolo SMTP sería el análogo al cartero o a los servicios de transporte de cartas. El o ella entrega y recoge el correo para transferirlo a otra localización. El protocolo POP3 y el protocolo IMAP serían como el buzón de correos de tu casa o un apartado postal. Es el sitio dónde el correo es enviado y dónde permanece hasta que el receptor está listo para leerlo. El correo saliente también puede ser puesto en el buzón de correo, es decir, los protocolos POP3 e IMAP también se utilizan para almacenar el correo enviado.

**SMTP :** El Protocolo simple de transferencia de correo controla la forma en que el correo electrónico se transporta a través de Internet y se entrega en el servidor de destino. SMTP recibe y envía correo electrónico entre servidores. El servicio SMTP se instala de forma predeterminada con el servicio POP3 con el fin de proporcionar servicios de correo electrónico completos.

El servicio SMTP se instala automáticamente en el equipo donde está instalado el servicio POP3 para permitir que los usuarios envíen correo electrónico saliente. Cuando se crea un dominio mediante el servicio POP3, también se agrega al servicio SMTP, lo que permite a los buzones del dominio enviar correo electrónico saliente. El servicio SMTP del servidor de correo recibe el correo entrante y lo transfiere al almacén de correo.

**Ventajas de usar SMTP**

·Ofrece una comunicación bidireccional entre tu servidor de correo web y tu cliente de correo electrónico
Los correos están en todo momento en el servidor, por lo que se puede acceder a ellos desde cualquier lugar, teniendo un dispositivo con acceso a internet.

·Si la computadora se daña, se extravía o la roban los correos están seguros en el servidor
Acceso y gestión fácil y rápida desde un dispositivo móvil, y al tener sincronización bidireccional lo que se haga en el móvil se refleja en el servidor, si eliminas un correo desde el móvil se elimina del servidor

**Desventajas de usar SMTP**
Si no tienes acceso a internet no podrás acceder a tu correo.

Si la cantidad de correos que envias y recibes es mucha es necesario que tu proveedor de servicio de correo te proporcione una gran cantidad de espacio de almacenamiento.


**POP:** El protocolo POP (Protocolo de oficina de correos), Permite recoger el correo electrónico en un servidor remoto. Posibilita consultar correos electrónicos recibidos sin estar conectados permanentemente a Internet. Puertos que utiliza según su versión: POP2 → TCP:109 POP3 → TCP:110 El protocolo POP2 ya no es usado.

**Ventajas:**

Poder utilizar un programa especializado en la gestión de correos para descargarlos a la computadora y poder leerlos posteriormente, aún sin tener conexión a internet.

No es necesario tener un gran espacio de almacenamiento en nuestro servidor de correo, ya que todo se descarga a la computadora.

**Desventajas:**

Si la computadora donde están almacenados los correos descargados se daña, es extraviada o robada también se pierden los correos.

**POP3:**Es un protocolo estándar para recuperar correo electrónico. El protocolo POP3 controla la conexión entre un cliente de correo electrónico POP3 y un servidor donde se almacena el correo electrónico. El servicio POP3 emplea el protocolo POP3 para recuperar el correo electrónico desde un servidor de correo a un cliente de correo electrónico POP3.El protocolo POP3 tiene tres estados de proceso para controlar la conexión entre el servidor de correo y el cliente de correo electrónico POP3: el estado de autenticación, el estado de transacción y el estado de actualización.

**Ventajas de usar POP3 para recuperar correo:**

*Simple*

*Cualquier ISP puede soportarlo*

*No necesita una dirección IP fija.*

**Desventajas:**

Los mensajes con copia oculta no son enrutados con su organización.

Si usa un buzón POP3 para cada usuario, tiene que crear sus buzones de correo dos veces – una vez en el ISP y otra vez en Exchange server.

**IMAP:**  El protocolo IMAP (Protocolo de acceso a mensajes de Internet) es un protocolo alternativo al de POP3, pero que ofrece más posibilidades. Ventajas sobre POP Al utilizar POP3, los clientes se conectan breve mente al servidor de correo, solamente el tiempo que les tome descargar los nuevos mensajes. Al utilizar IMAP, los clientes permanecen conectados el tiempo que su interfaz permanezca activa y descargan los mensajes bajo demanda (tiempos de respuesta más rápido).

**VENTAJAS_**

Comunicación bidireccional entre el servidor de correo y el cliente de correo electrónico, lo que permite que varios dispositivos trabajen con una misma cuenta viendo los cambios realizados por todos
Los correos están en todo momento en el servidor, por lo que se puede acceder a ellos desde cualquier lugar, teniendo un dispositivo con acceso a internet
En caso de una avería en el ordenador en el que esté configurado el buzón, o si por cualquier razón se elimina la cuenta, siempre es posible recuperar los correos
Al no descargarse los correos directamente en el dispositivo que accede al servidor de correo no consume espacio local
Es posible gestionar carpetas locales y archivos desde el servidor
Permite la búsqueda de mensajes por medio de palabras claves

**DESVENTAJAS:**

No es posible acceder a los correos sin acceso a internet
En caso de hacer un uso intensivo del servicio de correo, es necesaria una gran cantidad de espacio de almacenamiento en el servidor
Las carpetas que se hayan creado con IMAP no podrán ser leídas usando POP (la única excepción es la carpeta de la Bandeja de entrada)



2.Definir las características principales de los servidores de correo microsotf Exchange, Exim, postfix, qmail y sendamil. teniendo en cuenta los siguientes  aspectos:

**Seguridad.**

**Rendimiento.**

**Sencillez configuración.** 

**Interacción con smtp.**

**Documentación disponible.**

**tamaño comunidad.**

3.¿que sin los webmail? Enumera los mas conocidos.

4.Formar 4 grupos,cada uno dará las razones a un cliente para elegir un servidor web y no otro.