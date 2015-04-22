* Restraining player movement inside a dungeon crawling maze eases some tech challenges. 

Spatial information on the scene can be retrieved more easily (map info) instead of resorting into more complicated approaches like BSP trees etc. 

Collision detection is also much more easier to manage as all you have to do is to ensure that the player moves into the path defined by the map. 

* Another idea revolves around the ability to load maps into the game by scanning squared-paper. The technique would be similar to the use of height maps for terrain generation. 

* Ability to look back in the way that has been implemented in "Outlast" using the Q and/or E key. The player's view will rotate 180 degrees in the Y axis and then back in front once the key is up. It would also be nice to add blurring effect in this one.

* Movement per tile with animation while transitioning from one tile to another. Left-right Rotation per 90 degrees should also be provided.

* Make use of existing particle engine for casting spells in way similar to Stonekeep. 
* Ability to load .obj models. Also create .obj file for the cube.
* Ability to load multiple shaders.
* Load models from http://people.sc.fsu.edu/~jburkardt/data/obj/obj.html and experiment with superbible's code that has shaders for cell shading effect.