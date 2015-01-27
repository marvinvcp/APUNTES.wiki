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

Instalar MySql  

Una vez instalado _Apache_, instalaremos **MySql**, que es un sistema (gestor de bases de datos) que nos permite a través de una serie de sentencias, tener una información almacenada en una base de datos y recuperarla en el momento en el que la necesitemos de una forma eficiente y rápida.  
* Para instalarlo, iremos a nuestro servidor y le daremos la siguiente orden ![Install mysql](http://grabilla.com/05118-ac35443c-f54b-4fcd-9de9-1f2661bd71b8.png)   
nos pedirá la contraseña de usuario y comenzará a instalar mysql en nuestro servidor.  
Durante la instalación no hará una pregunta que responderemos SI y nos pedirá que creemos una contraseña para el usuario **root** ![contraseña root](http://grabilla.com/05118-9196e527-d893-4b1d-90df-906f6369e951.png)  la introducimos, aceptamos y en la siguiente pantalla nos volverá a pedir que creemos la contraseña para root.  
![pwd root](http://grabilla.com/05118-8bfedcd0-43ca-45d8-a4a8-8ee4698fc4ba.png)  
Y con esto, dejaremos que termine la instalación.  
* Acto seguido, instalaremos las bases de datos de MySql con el siguiente comando ![mysql db](http://grabilla.com/05118-b26f76cb-1a96-4aa6-9ef6-dbc3c29ddad9.png)  
* Aseguraremos nuestro mysql con ![Asegurar mysql](http://grabilla.com/05118-ee99a84d-6a7b-4ea8-9903-ad8c37a9ea03.png)  
nos pedirá la contraseña del usuario root que configuramos anteriormente. Después nos hará varias preguntas, donde tendremos que responder lo siguiente  
   * _Change the root password? [Y/n]= ¿Cambiar la contraseña root? [Y/n]_ **N** 
   * _Remove anonymous users? [Y/n]= ¿Quitar a los usuarios anónimos?_ **Y** 
   * _Disallow root login remotely? [Y/n]= ¿Prohibir el login remoto del root?_ **Y**
   * _Remove test database and access to it?[Y/n] ¿Quitar la base test y su acceso?_ **Y**  
   * _Reload privilege tables now? [Y/n]= ¿Re cargar los privilegios?_ **Y**
* Y finalmente haremos una comprobación con ![comprobacion](http://grabilla.com/05118-a7bb5e6c-0b3b-4d12-a313-44fd5a8be1ff.png). Nos pedirá la constraseña que dimos a mysql y si todo ha ido bien, aparecerá algo así:  
![mysql check](http://grabilla.com/05118-d440b028-0f7d-48b4-ad26-02c67cac43dc.png)  
Finalmente, para salir de MySql, tecleamos **quit** y volveremos al servidor.   

# Instalar vsftpd  

Vsftpd (Very Secure FTP Daemon) es un equipamiento lógico utilizado para implementar servidores de archivos a través del protocolo FTP. Para instalarlo y configurarlo en nuestro servidor, tendremos que hacer lo siguiente:  
* Instalar vsftpd usando el comando ![vsftpd](http://grabilla.com/05118-9aa7812a-cda3-4ac1-9a28-390d29b8916a.png)  
* Una vez instalado, lo configuraremos para que funcione correctamente, para ello, haremos  
   * Hacer una copia de seguridad del archivo _vsftpd.conf_ que se encuentra en el directorio  **etc**. ![copia seguridad](http://grabilla.com/05118-8af54c9b-90c8-48c2-b501-4b98db7c9498.png). Con esto haremos una copia del archivo que vamos a modificar, para tener el original en caso de que algo no funcione.  
   *  Una vez hemos hecho la copia, procederemos a modificar el archivo _vsftp.conf_ con el editor **nano** de ubuntu. ![configurar vsftpd](http://grabilla.com/05118-62e03e10-e9e4-44df-9b95-25c03432eba0.png).  
Una vez se abre el editor, debemos buscar y modificar o descomentar (quitar la almohadilla que hay al princípio de la línea) las siguientes líneas:  
      * anonimous_enable=NO          * Hay que decirle que NO para deshabilitar usuarios anónimos (intrusos)    
      * write_enable=YES            * Para que los usuarios puedan subir y descargar archivos 
      * local_umask=022             * Para que los usuarios vean solo su carpeta y no puedan navegar libremente por el sistema.  
      * chroot_local_user=NO        * Nos ayuda a que cada usuario acceda solo a su carpeta personal  
      * Finalmente, las líneas deberian quedar así  
![anonymous enable](http://grabilla.com/05118-96100f8f-0971-4849-9d2d-0428f74ae04b.png)  
![write enable](http://grabilla.com/05118-e77fd97b-c68f-48fb-a477-3c8fac777b7c.png)  
![umask](http://grabilla.com/05118-9846ccac-134e-4bd0-aa24-9213d2c7dbed.png)  
![chroot](http://grabilla.com/0511a-0acfd399-14bd-4890-995d-5ed9301302f5.png)  
  
   * Una vez modificado el archivo, lo guardamos y salimos (ctrl X, le decimos que SI y pulsamos enter para sobreescribir el nombre de archivo.  
* Finalmente, reiniciamos el programa para que active los cambios con el siguiente comando  
![reinicio vsftpd](http://grabilla.com/05118-11d48222-b78d-41be-9dc6-f865bbfb1e8e.png)  
Y con esto, hemos terminado de instalar y configurar vsftpd. 
[Volver](https://github.com/Dajicu/Ejercicios-del-tema-1/wiki/2.-Crear-un-Servidor-Web-con-Linux#6-instalar-phpmyadmin-1) 

# Instalar Openssh
Para instalar openssh en nuestro servidor, escribiremos el siguiente comando:  
![openssh](http://grabilla.com/05118-07702892-6f40-47b9-95b1-13fcc2587095.png)  

# Instalar PHP5  

Para instalar PHP en nuestro servidor haremos lo siguiente:  
![php5](http://grabilla.com/05118-e6029a36-4def-450c-a28a-3dba8d293a5c.png)  
Una vez instalado, vamos a configurarlo de la siguiente manera. Primero vamos a abrir el archivo _dir.conf_ que se encuentra en la ruta /etc/apache2/mods-enabled/ y lo modificaremos con el editor **nano** de la siguiente manera_:  
   * Abrimos el archivo en cuestión  
![dir.conf](http://grabilla.com/05118-9b4934fc-2286-43c2-aab2-2ebd1c47ab7a.png)  
y veremos esto  
![index](http://grabilla.com/05118-6982c3bc-4005-40c1-8cf1-455a8c4b0e74.png)  
Pues lo que tenemos que hacer es mover la parte que pone index.php al principio de la línea, dejándolo de la siguiente manera  
![index2](http://grabilla.com/05118-8f918e71-5570-4da9-8bc1-9d29f42d8fc1.png)  
Lo guardamos y salimos del editor (ctrl X)   

Ahora deberemos reiniciar apache mediante ![reinicio](http://grabilla.com/05118-8ac66c02-ba74-48e4-85c2-8499523fc6dc.png)  
Si deseamos comprobar si esta instalado y configurado correctamente vamos a crear un archivo llamado _info.php_ en el directorio html (var/www/html/) ![indexphp](http://grabilla.com/05118-3e158e7a-9286-4dca-892a-91c3e054741f.png)  y dentro de el escribiremos lo siguiente  
![info](http://grabilla.com/05118-aac607a1-d6e2-4405-ac8e-26958ec4add3.png)  
Finalmente, para comprobar que está todo correcto, nos vamos a nuestro navegador y escribimos la ip del servidor seguido de /info.php (192.xxx.xxx.xxx/info.php) y deberia aparecernos algo así:  
![phpok](http://grabilla.com/05118-357c9e5c-9aec-4242-90e8-0f5c107cd5f2.png)  

# Instalar phpMyAdmin  

Ahora instalaremos phpmyadmin en nuestro servidor, para ello, escribiremos  
![phpmyadmin](http://grabilla.com/05119-09ffdf46-9d35-47af-9ead-f9b9c3ecf484.png)  
Nos pedira que le digamos para que servidor lo queremos, en este caso elegiremos apache (pulsando espacio en la opción correcta)  
![seleccion](http://grabilla.com/05119-8334cce9-f15f-413c-a6cd-2c025dcfb042.png)  
Una vez seleccionado, la instalación continuará hasta el punto en que nos preguntará si queremos configurar la base de datos de phpmyadmin con dbconfig-common, donde le diremos que SI  
![dbconfig](http://grabilla.com/05119-5b9851da-a7fd-4156-9ecc-20cfa14d2373.png)  
Nos pedirá la contraseña de mysql  
![pwd mysql](http://grabilla.com/05119-7e0cd696-e3d2-4934-8ffe-75441697ddec.png)  
![pwd2](http://grabilla.com/05119-011c349d-86ae-475a-afee-b6934f435054.png)  
Y por último nos pedirá que confirmemos la contraseña. Hecho esto, continuará la instalación hasta el final.
Finalmente, para activar el módulo escribimos  
![activar phpmyadmin](http://grabilla.com/05119-fa82b401-796b-4332-a2f5-8733ddebe3ae.png)  
y finalmente reiniciamos apache para que acepte los cambios  
![restart](http://grabilla.com/05119-527e8175-0b79-4022-a81a-b4fbe9fa21b5.png)

# Una vez echo estos pasos pones este comando: 
 sudo cp -r wordpress /var/www/html hay que estar en la carpeta de html para poder ejecutar este comando 
luego pones sudo  chmod 777 -R wordpress."hay que hacer este paso para que filezilla te permita conectar en el servidor  una ves puesto el usuario y la contraseña, porque, si no  te dará error critico a la hora de conectarse. 
