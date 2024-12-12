# Tutorial para nuevos usuarios en el repositorio de seguimiento de libros

Aquí explicamos paso a paso cómo puedes interactuar con el repositorio para agregar y modificar la lista de tus libros leídos o en lectura.

## Paso 1: Solicitar unirte al repositorio
Envía un correo electrónico a los administradores del repositorio solicitando unirte a este proyecto. El correo debe contener tu nombre de usuario (que se usará para crear tu carpeta personal).

Espera a ser aceptado: Cuando tu solicitud sea aceptada, se creará una carpeta con tu nombre de usuario en la estructura del repositorio. Esta carpeta tendrá una rama dedicada solo para ti.

## Paso 2: Clonar el repositorio en tu máquina local
Obtendremos la URL del repositorio: Ve a la página del repositorio en GitHub y haz clic en el botón verde "Code" para obtener la URL del repositorio.
Clona el repositorio en tu máquina local utilizando Git.
Abre una terminal y escribe el siguiente comando:

bash
Copiar código
_git clone https://github.com/Carmasa/Proyecto_BookTrack_Carlos.git_


## Paso 3: Cambiar a tu rama personal
Accede a tu carpeta personal: Dentro del repositorio clonado, dirígete a la carpeta correspondiente a tu nombre de usuario. 

Debería estar en la ruta
_usuarios/tu_nombre/_



Cambia a tu rama personal: En vez de trabajar en la rama principal (master/main), debes trabajar en tu propia rama. Para cambiarte a tu rama, usa el siguiente comando:
bash
Copiar código

_git checkout nombre_de_tu_rama_
Sustituye nombre_de_tu_rama por tu nombre (usa el nombre de usuario que solicitaste).

## Paso 4: Modificar el archivo readme.md
Abre el archivo: Dentro de tu carpeta personal, encontrarás un archivo llamado readme.md. Ábrelo con tu editor de texto (como Visual Studio Code).
Agrega o modifica tus libros: En el archivo readme.md, deberás agregar información sobre tus libros leídos o que estes leyendo. 
Guarda los cambios: Una vez que hayas terminado de editar el archivo, guarda los cambios.

## Paso 5: Confirmar los cambios y hacer commit
Verifica los cambios: Para verificar qué archivos has modificado, usa el siguiente comando:
_git status_

Agrega los cambios al staging area:
_git add usuarios/tu_nombre/readme.md_

Haz un commit con tus cambios:

_git commit -m "Agregados nuevos libros a la lista"_


## Paso 6: Subir los cambios a tu rama
Sube los cambios a tu rama personal en el repositorio:

_git push origin nombre_de_tu_rama_
Esto subirá tus modificaciones a tu rama personal en GitHub.

## Paso 7: Crear un Pull Request para fusionar tus cambios con la rama principal

Ve a GitHub: Accede a la página del repositorio en GitHub.
Crea un Pull Request (PR): En la sección de "Pull requests", haz clic en el botón verde "New pull request".

Selecciona tu rama: Asegúrate de que tu rama personal esté seleccionada en el campo "compare", y que la rama principal (usualmente llamada main o master) esté seleccionada en el campo "base".

Revisa y crea el Pull Request: Escribe un comentario para describir lo que has hecho (por ejemplo, "Añadidos nuevos libros a la lista") y haz clic en "Create pull request".

Espera la revisión: Los administradores del repositorio revisarán tu Pull Request. Si todo está bien, lo fusionarán con la rama principal.

## Paso 8: ¡Listo!
¡Felicidades! Has aprendido a colaborar con el repositorio de seguimiento de libros. Cuando tu Pull Request sea fusionado, tus cambios estarán disponibles en la rama principal para que todos los demás usuarios puedan verlos.

