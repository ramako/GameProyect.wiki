# Análisis de herramientas.

A la hora de elegir las herramientas hay que valorar el tipo de juego y a la plataforma a la que va dirigido.
El juego va a ser un plataformas en 2D para la web.

* Unity
* http://www.unity3d.com
* IDE
* Versión de prueba gratuita.
  * 75 $/mes
* Características
    * Documentación y comunidad muy extensa.
    * Facilidad de uso.
    * Multiplataforma.
* Limitaciones
    * Limitado a lo que el IDE te ofrece.
    * Control de versiones.
    * Matar moscas a cañonazos para un juego 2D.

***

* Phaser.io
* http://www.phaser.io
* Framework
* MIT
* Características
     * Uso de javascript.
     * Código del framework en GitHub (posibilidad de modificación).
     * Relativamente fácil de usar.
     * 3 motores para físicas con complejidad creciente.
* Limitaciones
     * Rendimiento.
     * Obligado a usar javascript.
     * No tiene un diseño modular específico, la arquitectura la creas tu.

***

* Construct 2
* https://www.scirra.com/construct2
* IDE
* Versión de prueba gratuita
   * Licencia personal 99 €
   * Licencia Business 329,99 €
* Características
     * Muy fácil de usar.
     * Mucha documentación.
     * Multiplataforma.
* Limitaciones
     * La versión de prueba gratuita es muy limitada.
     * Limitado a lo que el IDE te ofrece.
     * Rendimiento.

## Selección de herramienta.

La herramienta elegida ha sido **Phaser.io**.

Las razones han sido:

* Es un framework en el que ni todo es demasiado facil, ni todo es demasiado dificil. Es de un nivel medio para aprender lo básico de un juego sin tener que lidiar con sistemas de físicas, renderizado de sprites,etc... pero que obliga a aprender el game loop, game states, como funcionan los tweens, etc...

* Aunque el rendimiento es relativamente bueno, es posible que sea bastante menor que en otras herramientas dado que usa javascript, y por debajo tiene pixi.js. Sin embargo, esto no deberia de ser un problema ya que el juego desarrollado es un plataformas 2D en el cual no se va a requerir una gran potencia de calculo.

* Documentación extensa y bastantes ejemplos en la web.

* Algunos juegos hechos con Phaser.io 

   * http://www.zefwebdesign.co.uk/moon/

   * http://topdownsoccer.foosballmanager.com/

   * http://portalrun.azurewebsites.net/

