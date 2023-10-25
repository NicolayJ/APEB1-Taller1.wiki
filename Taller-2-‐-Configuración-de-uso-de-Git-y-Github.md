#  **DATOS ACADEMICOS**
***
**Asignatura:** _Introducción a la Programación._

**Estudiante:** _Diego Nicolay Jiménez Carrión._
***

<details>
  <summary>-----------INSTALACIÓN DEL GIT------------</summary>
  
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

# **PROCESO DE CLONACIÓN DE MI PROYECTO DE GIT HUB HACIA MI ALMACENAMIENTO LOCAL USANDO GIT BASH**

1. Una vez acada la instalación abrimos en el buscador y colocamos la palabra "Git" aparecerán 3 programas abrimos el Git Bash

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/6208039af3139027b16a0e862e017195646c239e/Git%20Base/3.png" 
width="600" height="400">

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/6208039af3139027b16a0e862e017195646c239e/Git%20Base/4.png" width="600" height="400">


2. Una vez abierto el Git Bash comenzamos con la **configuración básica** del mismo

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/6208039af3139027b16a0e862e017195646c239e/Git%20Base/7.png" 
width="700" height="400">

> Para empezar con la configuración primero se debe registrar el username del repositorio con el que se quiere vincular del repositorio de [Git Hub](https://github.com/) para ello se agrega el siguiente comando: git config --global user.name "Nombre Usuario"

> Una vez obtenido el registro del username se vincula el correo de la cuenta del repositorio del cual tendremos vinculación para ello se ingresa el siguiente comando: git config --global user.email username@gmail.com

> Para poder verificar que lo que hemos hecho esta correcto ingresamos el mismo comando, pero sin el username en el caso del username, en el caso del email no ingresamos el email y así el Git nos dirá que user y email está conectado

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/6208039af3139027b16a0e862e017195646c239e/Git%20Base/9.png" 
width="600" height="400">
   
> Ahora a continuación buscamos en que carpeta estamos ubicados con el comando "pwd" y al ver que estamos en un sitio que no queremos lo que hacemos es cambiar a diferencia sitio con el comando "cd ./dirección de la carpeta donde se quiere guardar"

3. En mi caso guardaré todo en mi disco local C en una carpeta que asigné para mis trabajos de programación una vez aclarado eso continuamos con "git clone (agregamos el link del repositorio que deseamos clonar)" logramos clonar en la carpeta asignada nuestro repositorio.

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/a8ee0d7cc2bbea23549a82efa0837232a89c6971/Pasos%20del%20Taller%202%20de%20Programa/Git%20Bash%20codigos/1%20Bush.png" 
width="1000" height="600">

4. Asi mismo en el IDE abrimos y creamos un nuevo proyecto y le llamamos proyecto01 y la carpeta la guardamos en el lugar de la clonación.

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/a8ee0d7cc2bbea23549a82efa0837232a89c6971/Pasos%20del%20Taller%202%20de%20Programa/NetBeans/1%20Net.png" 
width="700" height="400">

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/a8ee0d7cc2bbea23549a82efa0837232a89c6971/Pasos%20del%20Taller%202%20de%20Programa/NetBeans/2%20Net.png" 
width="700" height="400">

5. Una vez abierto el proyecto ingresamos en la consola System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/a8ee0d7cc2bbea23549a82efa0837232a89c6971/Pasos%20del%20Taller%202%20de%20Programa/NetBeans/3%20Net.png" 
width="900" height="500">

6. y luego ejecutamos el proyecto

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/a8ee0d7cc2bbea23549a82efa0837232a89c6971/Pasos%20del%20Taller%202%20de%20Programa/NetBeans/Neat%20Run%20File%20Proyecto%201.png" 
width="900" height="300">

7. Una vez finalizado el proyecto en el Git aplicamos los siguientes comandos "git status", "git add .", "git commit -a -m "primer commit" y "git push"

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/a8ee0d7cc2bbea23549a82efa0837232a89c6971/Pasos%20del%20Taller%202%20de%20Programa/Git%20Bash%20codigos/2%20Bush.png" 
width="900" height="500">

> Nota a recalcar en la captura se muestra que en el git commit envés de colocar "primer commit" coloqué "Mi primer programa"

8. A continuación, lo que se hace es verificar que el repositorio en su cuenta de GitHub esté actualizado; en caso de no estar actualizado, debe revisar los casos previos.

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/a8ee0d7cc2bbea23549a82efa0837232a89c6971/Pasos%20del%20Taller%202%20de%20Programa/Verificaci%C3%B3n%20del%20trabajo%20en%20el%20repositorio/Edge%20.png" 
width="900" height="200">

9. Se modifica la clase de Java creada en el proyecto de Netbeans, con el siguiente texto, para que se muestre cuando se ejecute el programa: Ejemplo de Java Manejado desde GitHub Versionado a través de Git Creado por <ubicar su usuario de github>, asi mismo se ejecuta 

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/a8ee0d7cc2bbea23549a82efa0837232a89c6971/Pasos%20del%20Taller%202%20de%20Programa/NetBeans/Proyecto%201%20modificado%20con%20mi%20nombre.png" width="900" height="500">

10. Una vez finalizado el proyecto en el Git aplicamos los siguientes comandos "git status", "git add .", "git commit -a -m "segundo commit" y "git push"

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/a8ee0d7cc2bbea23549a82efa0837232a89c6971/Pasos%20del%20Taller%202%20de%20Programa/Git%20Bash%20codigos/4%20Bush.png" 
width="900" height="600">

> En esta circunstacia el comando "git add ." sería opcional; pues, no hay archivos nuevos que gestionar, solo archivos modificados.

11. Abrimos el IDE y creamos un nuevo proyecto llamándolo Proyecto02, así mismo se lo guarda en la carpeta del proyecto01

12. En la clase de Java creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente al ejecutar el programa: "Ejemplo dos básico de Java versionado a través de Git manejado desde GitHub además se usar GitHubClassroom"

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/a8ee0d7cc2bbea23549a82efa0837232a89c6971/Pasos%20del%20Taller%202%20de%20Programa/NetBeans/Proyecto%202/3%20Proyecto%202%20Net.png" 
width="900" height="600">

13. Regresamos al git-bash (verificar que estemos dentro de la carpeta clonada)

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/a8ee0d7cc2bbea23549a82efa0837232a89c6971/Pasos%20del%20Taller%202%20de%20Programa/Git%20Bash%20codigos/3%20Bush.png" 
width="900" height="600">

14. Una vez finalizado el proyecto en el Git aplicamos los siguientes comandos "git status", "git add .", "git commit -a -m "tercer commit" y "git push"

15. Y finalmente verificamos que el repositorio en su cuenta de github esté actualizado.

<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/a8ee0d7cc2bbea23549a82efa0837232a89c6971/Pasos%20del%20Taller%202%20de%20Programa/Verificaci%C3%B3n%20del%20trabajo%20en%20el%20repositorio/Edge%202.png" width="900" height="100">
<img src="https://github.com/NicolayJ/APEB1-Taller1/blob/a8ee0d7cc2bbea23549a82efa0837232a89c6971/Pasos%20del%20Taller%202%20de%20Programa/Verificaci%C3%B3n%20del%20trabajo%20en%20el%20repositorio/Edge%203.png" width="900" height="200">


