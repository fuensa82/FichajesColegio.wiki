# FichajesColegio wiki!
 Aquí voy a ir dejando configuraciones y aplicaciones que utilizo para poner a punto la raspberry.

### 1. ¿Cómo hacer que la aplicación de fichajes se abra al iniciar la raspberry?
Hay que editar el siguiente fichero:

`/etc/xdg/lxsession/LXDE-pi/autostart`

Añadir el comando que abrirá la aplicación. Por ejemplo:

`java -cp /home/pi/Fichajes/FichajesNV.jar com.iteku.fichajes.PantallaFichajesConLogo > /home/pi/Fichajes/log.txt`

### 2. Hacer que no se apague nunca la pantalla.
Editar el fichero:

`/etc/xdg/lxsession/LXDE-pi/autostart`

y añadir lo siguiente:

`@xset s noblank`
`@xset s off`
`@xset -dpms`

### 3. Aplicación para que desaparezca el ratón de la pantalla al no moverlo

### 4. Driver pantalla 3,5'
Clonar el proyecto de GitHub siguiente:

``git clone https://github.com/waveshare/LCD-show.git``

### 5. Teclado para pantalla

``sudo apt-get install matchbox-keyboard``

### 6. Cambiar puerto mysql
Editar el fichero my.cnf o el 50-server.cnf

`/etc/mysql/mariadb.conf.d/50-server.cnf`
