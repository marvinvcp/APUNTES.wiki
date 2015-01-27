#1) Pasos de Instalacion de Progrmas en Ubuntu.

1.creamos un servidor, para crearlo ponemos el siguiente comando: 
 sudo apt-get update
2. actualizar paquete ponemos el siguiente comando:
 sudo apt-get upgrade
3. Instalamos apache 2  escribimos los siguiente comando:
 sudo apt-get install apache2. 
 
Nota:Debes tener puesto en redes del virtual Box, en vez de NAT tienes que tener puesto "Adaptador puente" para que te pueda dar una direcciòn IP.

4. pasamos a la instalacion Mysql ponesmos los suigientes comandos:
 sudo apt-get install mysql-server

 Nos pedirá la contraseña de usuario y comenzará a instalar mysql en nuestro servidor.
Durante la instalación no hará una pregunta que responderemos SI y nos pedirá que creemos una contraseña para el usuario root .Introducimos, aceptamos y en la siguiente pantalla nos volverá a pedir que creemos la contraseña para root. pwd root.Y con esto, dejaremos que termine la instalación.