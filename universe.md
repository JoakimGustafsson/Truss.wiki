# The universe, worlds and trusses.

## Universe
The universe is a linked chain of worlds. 
## World
Each worlds consists of 
* a main truss node (called just the worlds truss node or truss),
* any number of governor truss nodes, and
* a label context. I.e all [[labels|Labels]] are shared between the main truss and governor trusses, but not between different worlds
## Truss node (or truss)
A truss node is a normal node in the containing truss, but when entered, it adds a new world to the universe chain and makes that one active. When leaving a world, that world is removed from the bottom of the universe chain, and the current world becomes the world above in the chain.

At any time, the user sees just the bottom world of the universe-chains.
In normal play, the world only displays the main truss node, but in editing mode the governor truss nodes can be viewed as well.