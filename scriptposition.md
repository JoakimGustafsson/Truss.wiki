# scriptposition label

When this label is added to a node, the Position script property is added.
The content of this should be a javascript function returning the exact position of the node at a given timepoint.

The function must be in arrow form and has the following argument
* time : number representing the time from the truss creation

The javascript 'this' keyword will reference the object containing the label, ie the node. 

***
## Example
Position script:

`(time) => {return new Position(5, Math.sin(time*5)+10);}`

This will force the node to move up and down around position (5, 10).
