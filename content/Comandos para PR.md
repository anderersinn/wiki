Este documento describe cómo crear una rama de la rama principal de un repositorio en GitHub, hacer un cambio y subirlo al proyecto remoto.

Es particularmente útil para [[contribuir a un cerebro colectivo]], o eventualmente [[contribuir a la Wiki]].

Todo este proceso se puede trabajar mucho más sencillo siguiendo [el siguiente video sobre GitHub Desktop](https://photos.app.goo.gl/fCGEGWeXG3F8D68M8).

## Antes de abrir la bóveda de Obsidian
	
	git status
	
Con esto podemos confirmar que nos encontramos en la rama **main**, debemos estar siempre en la rama *main* para hacer cambios.

	git pull
Con este comando nos aseguramos de que todo esté al día.

	git checkout -B alfredo/biblio-adicional
Con esto creamos una rama llamada "alfredo/biblio-adicional" que denota que el cambio lo hará Alfredo, y en principio es una mera inserción de bibliografía. Realmente no es camisa de fuerza la descripción que se ponga aquí, sólo escoger un nombre de rama medianamente descriptivo está bien.

## Abrir la bóveda Obsidian

En este punto podemos abrir el vault de [[Obsidian]] y jugar libremente con los documentos. Elaborar todos los cambios deseados.

## Cerrar la bóveda Obsidian
Para enviar los cambios es bueno cerrar la bóveda de Obsidian que corresponde al repo que se está modificando. No hace falta cerrar todas las bóvedas abiertas; solamente la que se va a modificar. (Por ejemplo, se puede tener la Wiki abierta mientras se hacen los cambios). Así, primero:

	git status
Una vez más, pero esta vez mostrará que hay algunos cambios que no han sido rastreados.

	git add .
Para incluir los archivos modificados, aparecerán en pantalla. Si se desea, en lugar del punto se puede poner solamente el archivo modificado.

	git commit -am "Comenté sobre bibliografía nueva"
Se especifica un mensaje conciso pero descriptivo de lo que se hizo. Si se invoca **git status** en este punto, debe registrar que no hay cambios que agregar al *commit* actual. Estamos habilitados para crear el **pull request**.

	git push origin alfredo/biblio-adicional
Se especifica el mismo nombre de la rama creada.

Posteriormente hay que <u>abrir GitHub</u> [aquí](https://github.com/), entrar al repositorio y crear un **Pull Request**. Debe aparecer allí el PR que se especificó localmente. Y en el mensaje se puede hacer cualquier comentario adicional (admite markdown).

Finalmente se **hace clic en  "Crear Pull Request"**. 

En la esquina superior derecha se especifica **Agregar un reviewer**. Y se agrega el administrador del proyecto.

## ¿Qué pasa si queremos hacer cambios en este punto?
En ese caso se abre la bóveda de Obsidian y se hacen los cambios. Se cierra la bóveda y hecho esto:

	git status

	git add .

	git status
Para confirmar que de hecho aparece en el commit.

	git commit -am "Agrega un comentario reflexivo"

	git push origin alfredo/biblio-adicional
Ya en este punto el mismo PR se actualiza automáticamente con un segundo commit.

## Después del *merge*
	git checkout main
Para volver a la rama principal del proyecto.

	git pull
## Aprobación de PR
En caso de ser administrador del repositorio, los PR son revisados (principalmente para verificar que no quede comprometida la integridad de los enlaces en la bóveda de Obsidian).

Se sigue el siguiente [[protocolo de aprobación de PR]].



