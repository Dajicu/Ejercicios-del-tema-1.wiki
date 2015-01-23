'''bash    
$ sudo  
$ apt-get update  
$ apt-get upgrade  
$ apt-get install     # instalar un programa  
$ ifconfig            # visualizar la ip del equipo  
$ iwconfig            # visualizar la ip de una tarjeta wifi    
$ nano                # editor de texto  
$ ls                  # listar ficheros dentro del directorio  
$ mkdir               # crear directorio  
$ rmdir               # borrar directorio  
$ mv                  # cambiar nombre de directorio (mv nombre viejo; mv nombre nuevo) 

**Crear un servidor LAMP**  
$ sudo apt-get install apache2      #Instala Apache.  
$ sudo apt-get install mysql-server php5-mysql     #Instala MySql  
   $ sudo mysql_install_db  
   $ sudo mysql_secure_installation  
   $ mysql -u root -p  
$ sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt   #Instala PHP5   
   $ sudo service apache2 restart  
$ sudo apt-get install phpmyadmin  #Instala phpmyadmin     
   # Elegir configuración de Apache    
   # SI para dbconfig-common e INTRO para el resto  
   $ sudo php5enmod mcrypt  
   $ sudo service apache2 restart  
  

 