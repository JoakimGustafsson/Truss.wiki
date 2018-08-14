A node represent a position in 2D space.


Parameters:
* X position (the position to the right of the Origin).
* Y Position (The position below the Origin).
* [[Labels]] (By adding labels it is possible for other things to reference this node and change the nodes behavior.)


Common node labels:
* moveable - this node moves when subject to force (through a tensor)
* angle - this node has a specific angle that can change when subject to torque (through a tensor)
* truss - this node can be 'entered' and contain its own (sub)truss