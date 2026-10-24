## INSTALACIÓN

Para descargar Git lo haremos des su pagina oficial: [Descargar Git](https://git-scm.com/).<br>
Yo opte por descargar la ultima versión, en mi caso la 2.56.0, si no sabéis que versión de Git tenéis instalada podéis usar el comando `git --version` en la consola de GitBash


## CONFIGURACIÓN 

Para configurar git utilizando la consola hice uso de algunos comandos tales como:

`git config --global user.name "Tu Nombre de usuario"` <br>
Este comando sirve para indicarle a Git cual es tu nombre de usuario.

`git config --global user.email "Tu correo Electrónico"` <br>
Este comando le indica a Git cual es tu correo electrónico.

`git config --global code.editor "code --wait"` <br>
Con este comando le indicaremos cual es el editor de texto por defecto. **¡Importante!** el parámetro "--wait" es imprescindible ya que le indicara a la consola de GitBash que no permita la escritura en consola si el editor de texto aun tiene abierto el archivo de configuración, esto evita incongruéncias.

`git config --global -e` <br>
Con este comando abrimos el archivo de configuración.


## USO

| Comando | Utilidad |
| :--- | :--- |
| `git config --global -h` | Muestra la ayuda y opciones disponibles para la configuración global de Git. |
| `git status -s` | Muestra el estado de los archivos tanto los que están  en seguimiento como los que no. |
| `git init` | Inicializa un nuevo repositorio Git local en la carpeta actual. |
| `git add 'Archivo.extensión'` | Añade un archivo específico a la staging area para el próximo commit. |
| `git commit -m "mensaje"` | Confirma los cambios preparados y los guarda en el historial con un mensaje descriptivo. |
| `git log --oneline` | Muestra el historial de confirmaciones de forma resumida en una sola línea por commit. |
| `git reset --hard 'código instantánea'` | Restablece el repositorio y el directorio de trabajo al commit especificado, **¡Importante!** perderás todo lo posterior a ese commit. |
| `git push -u origin main` | Sube los commits locales a la rama remota 'main' y la establece como predeterminada para futuros pushes. |
| `git pull` | Descarga e integra los cambios del repositorio remoto en la rama local actual. |
| `git tag "nombre_etiqueta" -m "comentario"` | Crea una etiqueta anotada con un comentario para marcar un punto específico en el historial (como una versión). |


## FLUJO DE TRABAJO

Desde una zona de trabajo (Workspace) vacía en visual estudio comienzo abriendo la paleta de comandos con <kbd>control</kbd> + <kbd>shift</kbd> + <kbd>P</kbd> en Windows o <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> en MacOS, una vez abierta la paleta ingresamos el siguiente comando `git: Clone`, pulsamos enter y le volvemos a pulsar para seleccionar GitHub, luego hacemos clic en el repositorio que queremos clonar, una vez le demos veremos como el workspace se llena con nuestros archivos desde el repositorio.

Hacemos los cambios pertinentes y llega la hora de subirlos a GitHub, para ello iremos a la pestaña de "Source Control" (<kbd>control</kbd> + <kbd>Shift</kbd> + <kbd>G</kbd> tanto en Windows como en MacOS), una vez allí seleccionaremos los cambios que queremos reflejar en nuestro repositorio dándole al "+" al lado del archivo modificado.

Una vez que tenemos los cambios listos, escribimos en el recuadro de arriba un mensaje explicativo y pulsamos donde pone "commit", una vez realizado el commit hay que realizar la sincronización con GitHub, volviendo a pulsar el mismo botón en el que ahora pondrá "Sync Changes", aunque hay una manera mas rápida y directa de hacerlo.

Si tras seleccionar los cambios y escribir el mensaje en lugar de hacer clic en el botón de commit pulsamos sobre la flecha '∨', se nos abrirá un desplegable, en ese desplegable pulsamos la opción de commit and sync y listo, ya estará subido a GitHub.


## PROBLEMA Y SU SOLUCIÓN 

La mayoría de problemas de Git y GitHub ocurren porque dos personas trabajando en conjunto modifican el mismo archivo a la vez, cuando eso ocurre Visual Studio Code te muestra ambos cambios y te permite escoger cual es el que debe prevalecer o, en caso de quererlo, puedes seleccionar partes de cada archivo y crear uno nuevo que sea el que se suba al repositorio, esta ultima opción es la que yo utilice en mi proyecto de las "7 y media".



















