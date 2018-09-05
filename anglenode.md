# Using angles

A normal node lets all connecting tensors rotate around the node freely.

Sometimes, for varying reasons, it is desirable to let the joint act as a spring itself. Attempting to let the angle between incoming tensors have a specified angle between them.

Doing this in the truss framework has several stages: 
1. The node must have the anglenode label which adds the properties 'angle', 'rotation rate' and 'rotational friction'
2. The incoming tensors that should abide by this behaviour need to have the 'angletensor' label, which adds the 'start angle', 'start torque constant, 'end angle', and 'end torque constant' properties.

Explaining the most important properties:
* angle - The current angle of the joint. This is the angle all connecting 'angletensor's should relate to. The current angle will constantly change depending on the torque applied by all connected 'angletensor's and the nodes own mass. 
* start angle - Specifies the ideal (rest) angle between the start-nodes current angle and the the 'angletensor' 
* end angle - Specifies the ideal (rest) angle between the end-nodes current angle and the the 'angletensor'
* start/end torque constant - Describes how stiff is the imaginary spring inside the joint is at the start or end node. In other words how fast is the torque ramped up when the node angle and the incoming 'angletensors' current angle differs from its start (or end) angle property 

NOTE: All angles are specified in radians. This will probably be changed to degrees later.


Explaining the other properties:
* turn rate - the currents speed at which the node rotates. 
* rotational friction - How much node rotation bleed of does the joint have. A value of one means no bleed of - a single node with no influence will just keep rotating. A value of 0 means instant bleed of - the node will not rotate at all.

[[Example of four connected nodes based on angles to stay square]]