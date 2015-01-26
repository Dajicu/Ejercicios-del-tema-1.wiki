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
