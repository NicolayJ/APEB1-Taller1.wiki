#  **DATOS ACADEMICOS**
***
**Asignatura:** _Introducción a la Programación._

**Estudiante:** _Diego Nicolay Jiménez Carrión._
***

<details>
  <summary>INSTALACIÓN DEL GIT</summary>
  
  Para iniciar debemos descargar el [Git](https://git-scm.com/downloads) de su página oficial 

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/6208039af3139027b16a0e862e017195646c239e/Git%20Base/1.png" 
width="600" height="400">
<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/6208039af3139027b16a0e862e017195646c239e/Git%20Base/2.png" 
width="600" height="400">
<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/623ebfb84be961a534318f36ab703bc9474d97a2/Instalaci%C3%B3n%20Git/1.png" 
width="400" height="300">
<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/623ebfb84be961a534318f36ab703bc9474d97a2/Instalaci%C3%B3n%20Git/2.png" 
width="400" height="300">
<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/623ebfb84be961a534318f36ab703bc9474d97a2/Instalaci%C3%B3n%20Git/3.png" 
width="400" height="300">
<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/623ebfb84be961a534318f36ab703bc9474d97a2/Instalaci%C3%B3n%20Git/4.png" 
width="400" height="300">
<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/623ebfb84be961a534318f36ab703bc9474d97a2/Instalaci%C3%B3n%20Git/5.png" 
width="400" height="300">

</details>


***

# **GIT BASH**

Una vez acada la instalación abrimos en el buscador y colocamos la palabra "Git" aparecerán 3 programas abrimos el Git Bash
<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/6208039af3139027b16a0e862e017195646c239e/Git%20Base/3.png" 
width="600" height="400">

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/6208039af3139027b16a0e862e017195646c239e/Git%20Base/4.png" width="600" height="400">


Una vez abierto el Git Bash comenzamos con la **configuración básica** del mismo

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/6208039af3139027b16a0e862e017195646c239e/Git%20Base/7.png" 
width="700" height="400">

> Para empezar con la configuración primero se debe registrar el username del repositorio con el que se quiere vincular del repositorio de [Git Hub](https://github.com/) para ello se agrega el siguiente comando: git config --global user.name "Nombre Usuario"

> Una vez obtenido el registro del username se vincula el correo de la cuenta del repositorio del cual tendremos vinculación para ello se ingresa el siguiente comando: git config --global user.email username@gmail.com

> Para poder verificar que lo que hemos hecho esta correcto ingresamos el mismo comando, pero sin el username en el caso del username, en el caso del email no ingresamos el email y así el Git nos dirá que user y email está conectado

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/6208039af3139027b16a0e862e017195646c239e/Git%20Base/9.png" 
width="700" height="400">
   
> Ahora a continuación buscamos en que carpeta estamos ubicados con el comando "pwd" y al ver que estamos en un sitio que no queremos lo que hacemos es cambiar a diferencia sitio con el comando "cd ./dirección de la carpeta donde se quiere guardar"

En base a su repositorio creado en la clase 1, ejecutar las siguientes intrucciones y documentarlas en su Wiki. Como entrega de este taller, Ud. debe agregar la URL de su repositorio, con las instrucciones aquí facilitadas.

1.    Clonar (git clone) el repositorio en sus máquinas personales; usar git-bash

2.    Crear un proyecto con el IDE de programación Netbeans, llamado proyecto01, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.

3.    En la clase Java (.java) creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente dicha información al ejecutar el programa:

Ejemplo básico de Java
Versionado a través de Git
Manejado desde GitHub
Recuerde usar la sentencia

System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");

4.    Regresar al git-bash (verificar que estemos dentro de la carpeta clonada, pwd)

5.    Ejecutar el comando

git status

Analizar la salida en consola

6.    Ejecutar el comando

git add .

7.    Ejecutar el comando

git commit -a -m "primer commit"

8.    Ejecutar el comando

git push

Es posible que deba usar el proceso de autenticación con el token (creado previamente)

9.    Verificar que el repositorio en su cuenta de GitHub esté actualizado; en caso de no estar actualizado, debe revisar los casos previos.

10.   Modificar la clase de Java creada en el proyecto de Netbeans, con el siguiente texto, para que se muestre cuando se ejecute el programa:

Ejemplo de Java
Manejado desde GitHub
Versionado a través de Git
Creado por <ubicar su usuario de github>

11.Ejecutar el comando

git add .

En esta circunstacia el comando git add sería opcional; pues, no hay archivos nuevos que gestionar, solo archivos modificados.

12.Ejecutar el comando

git commit -a -m "segundo commit"

13.  Ejecutar el comando

git push

14.  Verificar que el repositorio en su cuenta de github esté actualizado.

15.  Crear un proyecto con el IDE de programación Netbeans, llamado proyecto02, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.

16.  En la clase de Java creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente al ejecutar el programa:

Ejemplo dos básico de Java
Versionado a través de Git
Manejado desde GitHub
Además se usar GitHubClassroom

17.  Regresar al git-bash (verificar que estemos dentro de la carpeta clonada)

18.  Ejecutar el comando

git status

Analizar la salida en consola

19.  Ejecutar el comando

git add .

20.  Ejecutar el comando

git commit -a -m "tercer commit, trabajando con Git y GitHubClassroom"

21.  Ejecutar el comando

git push

22.  Verificar que el repositorio en su cuenta de github esté actualizado.