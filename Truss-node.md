All nodes and tensors are part of a truss node. This truss node, can in itself be an ordinary node in another truss node. 
This chain of currently entered truss nodes are handled by the [[universe]]. 

A node having the 'truss' label on it represents a sub truss.

Seen from the outside, it is just another ordinary node, but when triggered, for example by proximity, the view is changed into the sub truss.

Currently the top truss node needs to be programatically created:

`new Node(world, undefined, 'truss', {'name': 'MainNode', 'localPosition': new Position(0, 0), 'scale': new Vector(30, 35), 'framerate': 1 / 60);`