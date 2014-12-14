# Instalacion en Linux

El sistema utilizado es Ubuntu

## Instalación de Nginx, git y Node.js

Primeramente actualizamos el servidor:

```
sudo apt-get update
sudo apt-get upgrade
``` 

Instalamos en el servidor nginx, node.js, npm y el paquete build-essential ya que algunos paquetes de npm necesitan compilarse desde el código fuente.

```
sudo apt-get install nginx git nodejs npm build-essential
```

Una vez acabada la instalación, comprobamos que se ha instalado correctamente node.js y el gestor de paquetes de node (npm - Node pakage manager), para ello utilizamos el parámetro -v en ambos casos que debería dar como resultado la versión de dichos paquetes:

```
node -v
npm -v
```

debería dar un resultado parecido a esto:
``` 
v.0.11.13
1.4.28
```
son las versiones que tenemos instaladas, no tienen por que ser las mismas que se muestran aquí.

## Instalación y puesta en marcha de MongoDB

Página oficial de MongoDB [http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/)

Instalación:
```
sudo apt-get install -y mongodb-org
```

Puesta en marcha:
```
sudo service mongod start
```

## Descarga de las aplicaciones quehacen desde github e instalación de dependencias de las aplicaciones

```
#creamos las carpetas del proyecto
mkdir /var/www/quehacen_api
mkdir /var/www/quehacen_web

#descargamos e instalamos las dependencias de la aplicación de la API
cd /var/www/quehacen_api
git clone https://github.com/quehacen/que_hacen_api
npm install

#descargamos e instalamos las dependencias de la aplicación de la web
cd /var/www/quehacen_web
git clone https://github.com/quehacen/que_hacen_web
npm install
```

En este punto ya tenemos descargados las aplicaciones de quehacen (web y api) e instaladas sus dependencias mediante el comando 'npm install'


## Puesta en marcha de las aplicaciones

Instalamos [pm2](https://github.com/Unitech/pm2) para manejar las instancias de las apliaciones que vamos a lanzar.

```
npm install -g pm2
```
una vez instalado sin errores procedemos a levantar las instancias de las aplicaciones:

```
pm2 start /var/www/quehacen_api/index.js
pm2 start /var/www/quehacen_web/app.js 
```

Comprobamos el estado de las instancias:

```
pm2 list
```
El resultado sería una lista con el nombre del proceso y el estado del proceso, entre otros, en el listado deberían aparecer dos procesos (la api y la web)

y una última comprobación:
```
curl localhost:3001
curl localhost:3002
```
obtendremos una respuesta en HTML en el primer caso y "api.quehacenlosdiputados.net" en el segundo caso

En éste momento si abrimos los puertos del server 3001 y 3002 podríamos acceder desde el exterior a estas dos aplicaciones.
