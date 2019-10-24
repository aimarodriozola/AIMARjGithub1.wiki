# Esta es mi primera wiki 
(los # se utilizan para crear encabezados cuantos mas mayo h 2 # es h2) 
Esta wiki se utilizara como guía para los principales comandos de git.

### Comandos de git basicos

1. git init (crea el archivo .git te crea la rama master y te permite utilizar los comandos git)
2. git status (sirve para que archivos han sufrido modificaciones desde el ultimo commit)
3. git add (añade los archivos al status para al hacer el commit entren dentro)
4. git commit -m "(nombre del commit)" (crea una imagen de tus archivos añadidos previamente)
5. git log (mostraba todos los commits realizados es recomendable usar el git log --oneline muestra la informacion importante en una linea)

### Comandos de linux
* nano (crea un archivo si al instalar git as dicho que utilize este gestor de archivos)
* cd (sirve para moverte cd .. vuelves a la carpeta anterior)
* ls (ves que ficheros hay en esa carpeta si añades -la también ves los ficheros ocultos)
### Git y git hub
1. git remote add origin "link" (hacer una conexión remota)
2. git pull origin master (copiar lo que hay en origin (remotanmente)
3. git push orgin master (subir los archivos)
4. git clone "link" (clona los archivos)
### Ramas
1. git branch "nombre" (crear la rama)
2. git checkout "nombre" (cambiarte la rama)
3. git merge "ramaactualizada" "rama que quieres actualizar" (actualiza los commits de una rama a otra)
4. git branch -d "nombre de la rama" (borras la rama)
5. git branch -m "anteriornombre" "nuevonombre" cambiar el nombre
### Comandos de borrar git
* git reset (volver a un commit anterior)
* git reset --soft (vuelves a la version sin borrar ficheros)
* git reset --mixed (es lo mismo que el soft pero tendrias que volver a añadir el add para el commit)
* git reset --hard (borra los ficheros que no esten el commit)
### Otros comandos
* nano .gitignored (este archivo ignora los archivos al hacer tendras que crear un archivo con la extension .gitignore)
* git rm "fichero" (borra el archivo) 
* git config --global user.mail"email" poner el correo
* git config --global user.name "nombre" poner el nombre
  (si no pones las "" te mostrara en actual) 
### Errores
* Empezar haciendo git init ya que no te dejara usar el resto de comandos
* Asegúrate de escribir bien las cosas  
* en el comando reset copiar el bash no el nombre del commit (numeros en amarillos)
* seguir trabajando en local sin descargarme lo que hay en github 

  
 
 
