1* Instalamos Ubuntu web server  
* Tener en cuenta que instalaremos manualmente los paquetes, así que seleccionaremos "Manual Package Selection" (selección manual de paquetes) y en la siguiente pantalla pulsaremos "Q" (quit) y le diremos que SI.

2* Instalamos Apache2  
Primero podemos hacer un update y un upgrade para que nos actualice el programa  
* $sudo apt-get update  
* $sudo apt-get upgrade
* $sudo apt-get install apache2  
En VirtualBox cambiamos el adaptador de red de NAT a adaptador puente en configuración/red y reiniciamos la  máquina( $sudo reboot)i para que acepte los cambios.  
Para comprobar que esta todo correcto, ponemos ifconfig en el servidor para ver la ip que tenemos asignada y la ponemos en nuestro navegador, si aparece una pagina de apache indicando que funciona, lo habremos instalado correctamente.

3* Instalar MySQL  
* $sudo apt-get install mysql-server php5-mysql  
   * Nos pedirá una nueva contraseña para el usuario root.  
* $sudo mysql_install_db  
   * Esto nos instalará la base de datos  
* $sudo mysql_secure_installation  
   * Esto nos asegura la instalación y hay que responder lo siguiente  
   * Change the root password? [Y/n]= ¿Cambiar la contraseña root? [Y/n] N
   * Remove anonymous users? [Y/n]= ¿Quitar a los usuarios anónimos? Y
   * Disallow root login remotely? [Y/n]= ¿Prohibir el login remoto del root? Y
   * Remove test database and access to it?[Y/n] ¿Quitar la base test y su acceso? Y
   * Reload privilege tables now? [Y/n]= ¿Re cargar los privilegios? Y   
* mysql -u root -p  
   * Para comprobar que esta correcto, nos pedirá la contraseña de mysql y saldremos escribiendo "quit"   

4* Instalar Openssh  
* $sudo apt-get install openssh-server  

5* Instalar ftp (vsftpd)  
* $sudo apt-get install vsftpd  
   * Una vez instalado, debemos modificar unos archivos de vsftpd.conf, para ello, hacemos primero una copia de seguridad del archivo escribiendo $cd etc (para ir al directorio etc que es donde se encuentra) y poniendo el siguiente comando /etc$ sudo cp vsftpd.conf vsftpd.old (el .old será el archivo original por si queremos recuperarlo)  
   * Una vez hecha la copia de seguridad vamos a editar el archivo, para ello ponemos $sudo nano vsftpd.conf  
   * Modificamos las siguientes lineas  
      * anonimous_enable=NO * Hay que decirle que NO para deshabilitar usuarios anónimos (intrusos)
      * write_enable=YES * Para que los usuarios puedan subir y descargar archivos
      * local_umask=022 * Para que los usuarios vean solo su carpeta y no puedan navegar libremente por el sistema.
      * chroot_local_user=NO * Nos ayuda a que cada usuario acceda solo a su carpeta personal  
   * Guardamos el nuevo archivo con CTRL-X, le decimos que SI y pulsamos INTRO.  

6* Instalar PHP5  
* $sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt  
* Y ahora modificamos el archivo dir.conf que se encuentra en etc/apache2/mods-enabled/ y lo modificamos con nano $sudo nano /etc/apache2/mods-enabled/dir.conf  y lo que haremos será pasar index.php al principio, justo delante de index.html  
* Y finalmente reiniciamos apache con $sudo service apache2 restart  

7* Instalar phpMyAdmin  
* $sudo apt-get install phpmyadmin  
   * Nos pedirá para que queremos configurarlo y le diremos que para Apache2, luego nos preguntará si queremos configurar la base de datos con dbconfig y le decimos que SI, le ponemos unas contraseñas y ya lo habremos instalado.  
   * Finalmente, para activar el módulo ponemos $sudo php5enmod mcrypt y después reiniciamos apache2 (otra vez)  

8* Instalar Wordpress  
* Para ello debemos descargarnos una versión de wordpress y subirlo via ftp (filezilla) a una carpeta que crearemos en /home/servidor-4 (en mi caso) con el nombre wordpress. Lo localizaremos en nuestra parte y la arrastraremos hasta la parte del servidor donde hemos creado el directorio wordpress. Se hace esto, por que no podemos copiarla directamente en /var/www/html, así que una vez lo tenemos en nuestra carpeta, debemos copiarlo a su nueva ubicación con la siguiente orden (desde /home/servidor-4) $sudo cp wordpress -r /var/www/html/  
Una vez hemos hecho esto, debemos crear en phpmyadmin una base de datos para wordpress y configurar el cotejamiento para españa (utf-8 spanish). Vamos al navegador y ponemos la ipdelservidor/wordpress y es posible que tengamos que modificar el fichero wp-config.php con un texto que podemos copiar a mano o bien copiar el texto (CTRL-C) y con el putty (conexion ssh) lo copiamos. Finalmente, nos pedirá unos datos y podremos acceder a wordpress.


### Puedes verlo más detallado en   
[Crear un servidor web con Linux](https://github.com/Dajicu/Ejercicios-del-tema-1/wiki/2.-Crear-un-Servidor-Web-con-Linux) 

  
  
 