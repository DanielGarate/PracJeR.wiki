#Cómo implementar diversas escenas en un juego#

Cuando realizamos el objeto de configuración para crear un nuevo juego teníamos un array en una propiedad llamada "scene" donde por el momento sólo habíamos colocado una escena, el propio juego.

Sin embargo ahora vamos a agregar nuevas escenas y ese array se entregará con nuevos elementos
////////////////////////////////////////
const config = {
  type: Phaser.AUTO,
  width: 800,
  height: 500,
  scene: [Game, Gameover, Congratulations], ////////<-----------------------------
  physics: {
    default: 'arcade',
    arcade: {
      debug: false
    }
  }
}
////////////////////////////////////////
la primera escena que se renderizará es la primera en el array de escenas

Cada escena la hemos construido en una clase distinta, así mantenemos cada cosa en su sitio y nos ayuda a manejarnos mejor por las pantallas del programa.
Por supuesto, dado que cada escena está en un archivo aparte, las vamos a tener que importar antes de poder agregarlas al array de escenas del juego. Por tanto, el código del archivo index.js quedará así:
////////////////////////////////////////
import { Game } from './scenes/game.js';
import { Congratulations } from './scenes/congratulations.js';
import { Gameover } from './scenes/gameover.js';

const config = {
  type: Phaser.AUTO,
  width: 800,
  height: 500,
  scene: [Game, Gameover, Congratulations],
  physics: {
    default: 'arcade',
    arcade: {
      debug: false
    }
  }
}

var game = new Phaser.Game(config);
////////////////////////////////////////
Cada escena la implementaremos de manera muy similar a lo que hemos aprendido para la escena principal, con los típicos métodos preload(), create() y todos los que necesites.
