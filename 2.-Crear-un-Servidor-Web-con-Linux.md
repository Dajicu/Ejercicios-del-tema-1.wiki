### [1. Instalar Apache](https://github.com/Dajicu/Ejercicios-del-tema-1/wiki/Crear-un-Servidor-Web-con-Linux#1-instalar-apache-1)
### [2. Instalar MySql](https://github.com/Dajicu/Ejercicios-del-tema-1/wiki/Crear-un-Servidor-Web-con-Linux#2-instalar-mysql-1) 
### 3. Instalar vsftpd   
### 4. Instalar Openssh
### 5. Instalar PHP5  
### 6. Instalar phpMyAdmin  
---  

Una vez ya tenemos creada nuestra máquina virtual, en la que instalamos [Ubuntu Web Server](https://github.com/Dajicu/Ejercicios-del-tema-1/wiki/Instalar-Ubuntu-Web-Server), vamos a instalar un servidor LAMP, para lo que necesitaremos Apache, MySql, vsftpd, openssh, PHP5 y phpMyAdmin.  

### 1. Instalar Apache  
Apache es un software de servidor web http de código abierto, gratuito y muy utilizado para plataformas UNIX. Su misión es atender a todas las peticiones que provienen de los visitantes que acceden a nuestro sitio web y gestionar su entrega o denegación, de acuerdo a las políticas de seguridad establecidas.  
Para comenzar su instalación en nuestra máquina virtual, primero podemos tendremos que poner los siguientes comandos:  
* Para ver si hay algo nuevo en los repositorios usaremos _Update_. ![Update](http://grabilla.com/05118-15c3fbac-d61f-4410-8923-3dfdd1d79229.png) 
*  y después el _Upgrade_ para instalarlo.![Upgrade](http://grabilla.com/05118-e3f30af4-d1fb-438e-a672-59cfa6a41230.png)  
* Y ya una vez hemos actualizado, nos disponemos a instalar Apache con el siguiente comando ![Apache2](http://grabilla.com/05118-cd2cdf00-7aaa-46fb-927e-549026fe816e.png)  
Finalmente, para comprobar que apache se ha instalado correctamente en nuestro servidor, podemos ir a nuestro navegador, y en la barra de dirección ponemos la ip que tenemos en el servidor. Para ver la ip que tenemos asignada, pondremos lo siguiente ![ifconfig](http://grabilla.com/05118-adff08a9-e6b3-4e7c-a4f1-cf0c1ab42f7f.png) y nos aparecerá la configuración ip de nuestro servidor, algo así  
![configuración ip](http://grabilla.com/05118-20001733-d72a-4166-b479-c620721f61ca.png)  

Es posible, que nuestra ip, comience por 10.x.x.x, si esto es así deberemos cambiar el adaptador de red que tenemos en nuestra máquina virtual (Virtual Box en este caso) e ir a CONFIGURACIÓN y seleccionar RED  
![configuracion red](http://grabilla.com/05118-cd985cb9-1a1a-4001-b6df-7944b41843e4.png)  
Veremos que lo tenemos conectado a NAT, y deberemos cambiarlo al adaptador de red que tengamos en nuestro ordenador, por ello, deberemos seleccionar la opción _Adaptador puente_ en el desplegable  
![Adaptador puente](http://grabilla.com/05118-751c71a7-ea67-4aaa-b4e4-5cccbcda61f2.png)  
Una vez se ha cambiado, pulsamos aceptar y reiniciamos el servidor con ![reinicio](http://grabilla.com/05118-a9a9ce63-8150-441f-931c-df86f772a624.png) para que el servidor acepte el nuevo adaptador de red. Una vez reiniciado, volvemos a comprobar nuestra ip con **ifconfig** y en la información que nos muestra podemos comprobar que la ip que antes empezaba por 10.x.x.x ahora comienza por 192.168.x.x. 
Volviendo a la comprobación, pondremos en el navegador la ip que tenemos y nos llevará a la página de comprobación de Apache, así que deberiamos ver algo así  
![Apache it works](http://grabilla.com/05118-331e962c-a7f8-463f-9b60-1039421e46bc.png)  
[Volver](https://github.com/Dajicu/Ejercicios-del-tema-1/wiki/Crear-un-Servidor-Web-con-Linux) 

### 2. Instalar MySql  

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
[Volver](https://github.com/Dajicu/Ejercicios-del-tema-1/wiki/Crear-un-Servidor-Web-con-Linux)
