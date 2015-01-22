![google](http://grabilla.com/05116-0e8b8334-4573-4305-a78c-55c1b0e0e0fd.png)

una ves echo estos comando presionar coneccion parida en filezilla


IFCT0509

Instalar LAMP

$ sudo tasksel

Instalar servicio FTP en ubuntu server

$ sudo apt-get install vsftpd

$ sudo cp /etc/vsftpd.conf /etc/vsftpd.old   # copia de seguridad

Editar /etc/vsftpd.conf y cambiar las siguientes lineas:

 (#) desconectar usuario  anónimo
anonymous_user=NO

 (#) los usuarios pueden escribir
write_enable=YES

 (#) los usuarios solo ven su carpeta
local_umask=022 

 (#) solo accede a su carpeta personal
chroot_local_user=NO

 (#) permiso para conectar a los usuarios locales
local_enable=YES

Reiniciar el servidor

$ sudo /etc/init.d/vsftpd restart

$ sudo service vsftpd restart # si no funciona el anterior
Instalar Apache
$ sudo apt-get install apache2
Instalar MySQL

$ sudo apt-get install mysql-server-php5 mysql
(#) Crear la BD propia de mysql 

$ sudo mysql_install_db
(#) Eliminar configuraciones peligrosas

$ sudo mysql_secure_installation
Instalar PHP

$ sudo apt-get install libapache2-mod-php5 php5 php5-mcrypt