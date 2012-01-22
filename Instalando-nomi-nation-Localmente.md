Para instalar localmente nomi-nation necesitas hacer lo siguiente:

    $ git clone git://github.com/nodejs-mexico/nomi-nation.git
    $ cd nomi-nation
    $ npm install

En caso de que `npm install` falle hazlo manualmente con esta linea:
   
    $ npm install express log i18next mongodb connect-mongodb facebook-js mongoose jade
    
Luego necesitas agregar un nuevo localhost, esto por las claves de facebook y el oAuth. tienes que editar `/etc/hosts`:

    $ sudo vim /etc/hosts

Y agregar la siguiente linea:
   
    0.0.0.0 nomination.cloudno.de

Una vez hecho esto, abre `server.js` que se encuentra en el directorio raiz y en la linea `64` cambia:
    
    if (!module.parent) {
        app.listen(process.env.PORT || 3000);
        console.log("Express server listening on port %d in %s mode", 
            app.address().port, app.settings.env);
    }

Por: 

    if (!module.parent) {
        app.listen(process.env.PORT || 80); //<-- Exactamente este cambio
        console.log("Express server listening on port %d in %s mode", 
            app.address().port, app.settings.env);
    }
  
Y luego haz:

    $ sudo node server.js

`sudo` es necesario, ya que estas corriendo la aplicación en el puerto 80. Por último abre tu navegador en http://nomination.cloudno.de, de esta manera nos aseguramos de que corra la versión local y no la que esta en `cloudno.de`.