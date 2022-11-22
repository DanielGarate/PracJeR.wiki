# **CAMBIOS EN LA VERSIÓN 0.3 CON GESTIÓN DE ESCENAS**
Este cambio se ha efectuado para la implementación de diferentes escenas en el juego y la correcta organización de estas. Para ello se ha tenido que reestructurar el código e implementar nuevas funcionalidades que se describirán a continuación:
## **Carpeta de js antes**
![jsAntes](https://user-images.githubusercontent.com/74834169/203410176-cfff33eb-6a9d-4d24-8726-14bf1ab03878.png)
## **Carpeta de js ahora**
![jsDespues](https://user-images.githubusercontent.com/74834169/203410256-ace86fd6-a60b-40c1-ba7e-0c98483a324b.png)
## **Clase index.js**
![indexJS](https://user-images.githubusercontent.com/74834169/203410324-9900a098-4882-4b73-b266-ff4d5ee0b28c.png)
### --------------------------------------------------------------------
Las novedades de esta clase respecto a lo que se tenía antes son la aparición de la primera línea de código “import { Game } from ‘./scenes/game.js’;”, esto nos permite importar las escenas al índice y es esencial ponerlo para que se cargue la escena (para añadir nuevas escenas se haría con “import { nombre de la clase a la que se quiera acceder } from ‘dirección de la clase’;”. 
La otra nueva funcionalidad es el array de escenas “scene:[Game],” que guardará todas las escenas de nuestro juego (la primera escena que se carga es la primera escena del array).
## **Clase game.js y futuras escenas**
![gameJS](https://user-images.githubusercontent.com/74834169/203410434-2f1c273d-5ffa-4142-926c-30bc332ea258.png) 
### --------------------------------------------------------------------
* Lo primero a destacar es la nueva estructura del archivo, como ahora se trabajará con archivos diferentes para cada escena y se recogen todos en el index, se ha de implementar la clase con export class “nombre de la clase” extend Phaser.Scene{.  
* También, se tendrá que crear un constructor con un identificador que usaremos para llamar a la escena desde otra constructor() { super({ key: 'game' }); }. 
* Las funciones ya no se tendrán que poner con “function” delante.
* Las variables se deberán declarar fuera de la clase
![GameJS2](https://user-images.githubusercontent.com/74834169/203411119-c1058674-a285-4864-bdd7-793f6e3ec4ba.png)
* En el caso de que no se quiera declarar la variable fuera de la clase, se deberá poner la variable con un “this.” delante siempre que se use. Por ejemplo “this.keys” y “this.cursors”
![thisCursors](https://user-images.githubusercontent.com/74834169/203411128-7fc49235-2a63-4caa-968e-b8dab2361694.png)


