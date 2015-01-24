### 1. [Diferencia entre IP pública e IP privada.](https://github.com/Dajicu/Ejercicios-del-tema-1/wiki/Conceptos-Elementales#1-diferencia-entre-ip-p%C3%BAblica-e-ip-privada-1)
### 2. [¿Que es FQDN?.](https://github.com/Dajicu/Ejercicios-del-tema-1/wiki/Conceptos-Elementales#2-que-es-un-fqdn)
### 3. [Enumerar servicios de servidores.](https://github.com/Dajicu/Ejercicios-del-tema-1/wiki/Conceptos-Elementales#3-enumerar-servicios-de-servidores-1) 
### 4. [¿Que es un servidor y un cliente?.](https://github.com/Dajicu/Ejercicios-del-tema-1/wiki/Conceptos-Elementales#4-que-es-un-servidor-y-un-cliente-1)

-------------


###1. Diferencia entre IP pública e IP privada.

**Las direcciones IP públicas** son aquellas que permiten que cada dispositivo conectado a una red pueda ser identificado. Cuándo un dispositivo se conecta a internet se le asigna una dirección IP de las que disponga su proveedor de acceso (ISP, Internet Service Provider). Cuándo esta persona escribe el nombre de un dominio en el navegador, este nombre es convertido en la dirección IP del servidor dónde está alojada la web con ese nombre (un servidor no es más que un ordenador conectado a internet que aloja las páginas web y las envía a los usuarios que las solicitan). La dirección IP del servidor es una dirección IP pública y el servidor utiliza la dirección IP pública del usuario para saber dónde enviar la información de vuelta.

Cuándo se crea una red de trabajo local (LAN, Local Area Network) en la que se conectan diversos ordenadores y dispositivos entre sí, ya sea con cables o través de WiFi, están formando una red privada. Dentro de esta red cada dispositivo conectado dispone de una dirección IP para poder ser reconocido dentro de la red y así poder compartir información y recursos. Los dispositivos de esta red no se comunican con los dispositivos de otra red directamente, por lo que varias redes pueden utilizar las mismas direcciones IP internas, **estas son IP privadas.** Un router, o enrutador, se encarga de asignar la IP privada a cada dispositivo de la red y direccionar los datos y comunicación entre ellos según las IP privadas asignadas.


###2. ¿Que es un FQDN?

 FQDN (siglas en inglés de _Fully Qualified Domain Name_) es un nombre que incluye el nombre de la computadora y el nombre de dominio asociado a ese equipo. Por ejemplo, dada la computadora llamada «serv1» y el nombre de dominio «bar.com.», el FQDN será «serv1.bar.com.»; a su vez, un FQDN asociado a serv1 podría ser «post.serv1.bar.com.». En los sistemas de nombre de dominio de zonas, y más especialmente en los FQDN, los nombres de domino se especificarán con un punto al final del nombre.

La longitud máxima permitida para un FQDN es 255 caracteres (bytes), con una restricción adicional a 63 bytes por etiqueta dentro de un nombre de dominio. Las etiquetas FQDN se restringen a un juego de caracteres limitado: letras A-Z de ASCII, los dígitos, y el carácter «-» , y no distinguen mayúsculas de minúsculas. En 2004 se añadieron algunos caracteres como «ä, ö, ü, é, à, è...» como caracteres permitidos para las etiquetas.

###3. Enumerar servicios de servidores 

1. Servidor de archivos
2. Servidor de impresión
3. Servidor de aplicaciones IIS, ASP, NET
4. Servidor de correo POP3, SMTP
5. Terminal
6. Acceso remoto /VPN
7. Controlador de dominio
8. DNS
9. DHCP
10. Multimedia y transmisión por frecuencias.

### 4. ¿Que es un servidor y un cliente?

**Cliente**

El cliente es una aplicación informática o un ordenador que consume un servicio remoto en otro ordenador conocido como servidor, normalmente a través de una red de telecomunicaciones.

**Servidor**

Un servidor es una aplicación en ejecución (software) capaz de atender las peticiones de un cliente y devolverle una respuesta en concordancia. Los servidores se pueden ejecutar en cualquier tipo de computadora, incluso en computadoras dedicadas a las cuales se les conoce individualmente como "el servidor". En la mayoría de los casos una misma computadora puede proveer múltiples servicios y tener varios servidores en funcionamiento. La ventaja de montar un servidor en computadoras dedicadas es la seguridad. Por esta razón la mayoría de los servidores son procesos daemon diseñados de forma que puedan funcionar en computadoras de propósito específico.