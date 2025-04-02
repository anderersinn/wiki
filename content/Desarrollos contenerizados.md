#articulo-en-proceso
En el estudio hemos trabajado previamente con múltiples tecnologías que son desplegadas en entornos o dispositivos diversos. Entre estas están tecnologías móviles ([[flutter]]), web ([[react]]), *back-end* ([[firebase]]), además de desarrollos algorítmicos gráficos ([[glsl]]).

En general, para las tecnologías que se despliegan en un entorno de nube, es práctica general desarrollar mediante [[contenedores]]. Para esto utilizamos [[docker]]. 

Contenerizar un desarrollo ofrece varias **ventajas**. Entre estas:
- **Consistencia:** si funciona en el contenedor local, funciona en el entorno de producción.
- **Independencia:** evita conflictos entre versiones diversas de librerías o frameworks.
- **Portabilidad:** es independiente del sistema operativo en que se desarrolle (Windows, Linux, Mac, entornos de servidor).
- **Velocidad de configuración:** dado que el entorno se describe en la definición del contenedor, la configuración del entorno no requiere mayor instalación.

En el presente artículo se explica cómo iniciar un desarrollo contenerizado con node.js como ejemplo.
## 1. Instalar Docker
### En Linux (sistemas derivados de ubuntu)
Es posible instalar [[docker]] por medio de apt oficial:

``sudo apt update
`sudo apt install docker.io -y
``sudo usermod -aG docker $USER

Posterior a esto se debe **cerrar la terminal y abrirla de nuevo**.

Para verificar que Docker fue instalado correctamente: 
![[docker instalado.png]]

### En Windows y Mac
Sólo hace falta descargar e instalar Docker Desktop. Para Linux también está disponible.
![[docker-desktop-install.png]]

## 2. Configuración del entorno

Para un entendimiento más detallado de docker, es recomendable seguir el siguiente video (clase de 1 hora y media):

[Introducción a Docker](https://youtu.be/4Dko5W96WHg)

### Creación de un Dockerfile
Un Dockerfile es un archivo de configuración que define la imagen de la aplicación a ejecutar en el contenedor. También es recomendable crear un archivo **.dockerignore** para no incluir en el contenedor carpetas como node_modules (ver video anterior de [Fireship](https://youtu.be/gAkwW2tuIqE) para más detalles).

La forma más práctica para crear un Dockerfile es apoyarse en un LLM como ChatGPT o Gemini con un comando que describe en detalle el proyecto y sus componentes. 

![Develop in docker](https://youtu.be/5JQlFK6MdVQ)

1. Partimos de una aplicación de node con su correspondiente código y dependencias especificadas en package.json.
2. Creación del Dockerfile (para más detalles puede consultar brevemente [cómo dockerizar una aplicación node](https://youtu.be/gAkwW2tuIqE?t=157)).
	
	Crear un archivo .dockerignore que no considere node_modules y un .gitignore correspondiente.
	
3. Crear la imagen a partir del Dockerfile con:

	`docker build -t [nombre de la imagen] .
	
	*(Nótese el punto al final denotando el directorio a contenerizar)*
4. Correr el contenedor ejecutando:

	`docker run -p [puerto local]:[puerto en contenedor] [nombre de la imagen]
	
	Por ejemplo:
	`docker run -p 3000:8080 aplicacion
	
	Para detener el contenedor, utilizamos docker ps para identificar el id del contenedor, y luego lo detenemos
	`docker ps
	`docker stop [id del contenedor]

5. En el caso de un proyecto node, para habilitar [[Hot Reload]] se habilita la opción **--watch**  (a partir de node versión 18) de la siguiente manera:
	
	`docker run -p 3000:8080 
	`-v $(pwd):[directorio WORKDIR] 
	`aplicacion 
	`node --watch server.js
	
	O bien en lugar de **node --watch server.js** puede ir el script de inicio que se suele ejecutar con "node". Por otro lado,
	`-v
	funciona para montar un volumen. Por ejemplo: `$(pwd):/usr/src/app

	En caso de utilizar node en versiones anteriores sólo hace falta instalar nodemon y agregar **nodemon server.js** en lugar de **node --watch server.js**

	**NOTA:** para este paso es importante haber creado el .dockerignore indicando ignorar la carpeta node_modules.

	Así un ejemplo completo es:
	```bash
	docker run -p 3000:8080 
	v $(pwd):/app
	aplicacion 
	node --watch server.js
	```
### Configuración de debugger *Inspect*
Para conectar un depurador (_debugger_) a nuestra aplicación en ejecución dentro del contenedor, debemos habilitar el modo _inspect_ en Node.js.

`--inspect=0.0.0.0:9229
además de redireccionar el puerto correspondiente con:
`-p 9229:9229

Finalmente, lo conectamos de esta forma: [Conectar Debugger](https://youtu.be/5JQlFK6MdVQ?t=466)

### Inicio de sesión en Firebase
Si hace falta ejecutar algún código de sistema es posible hacerlo mediante:
```bash
docker run --rm -it -v "$(pwd)":/app apata-react-dev sh
```

Y posteriormente
```bash
firebase login --no-localhost
```

Y seguir las instrucciones.
Para verificar acceso a los proyectos de Firebase:
```bash
firebase projects:list
```

Para relacionar el proyecto con el correspondiente proyecto de Firebase:
```bash
firebase use --add
```
Se puede indicar un alias como "default" (si sólo se trabaja con uno) o "dev", "prod", etc.

Se verifica que el proyecto quedó enlazado corriendo nuevamente:

```bash
firebase projects:list
```

Ya con esto debería poder correrse el contenedor sin problema.
### Acceso al shell
En caso de necesitar correr cualquier comando, sólo es necesario identificar el id del contenedor después de iniciarlo y luego abrir una terminal con ese id:

```bash
docker ps
docker exec -it <nombre_o_id_del_contenedor> sh
```
### Request dentro del contendor

Para probar si los servicios están funcionado dentro del contenedor es posible validar con curl:

```bash
curl http://127.0.0.1:5000
```

## 3. Documentación
Es muy importante que cada proyecto que se desarrolle contenerizado contenga un README.md donde se indique el correspondiente código detonante "docker run" para inicializar sin fricciones, sobretodo para otras personas que ingresen a desarrollar. 

También, el README.md debería dirigir un enlace a este artículo de la [[Wiki]].

Complementariamente, es posible crear un **docker-compose.yaml** para un entorno de desarrollo. 

Esto permite especificar las anteriores configuraciones, incluyendo variables de entorno, puertos y volúmenes, entre otros. Por ejemplo:

```docker-compose.yaml
version: '3'
services:
  app:
    build: .
    ports:
      - "3000:8080"
    volumes:
      - .:/usr/src/app

```

Para más detalle sobre esto se puede consultar el siguiente [fragmento de video](https://youtu.be/5JQlFK6MdVQ?t=538)
