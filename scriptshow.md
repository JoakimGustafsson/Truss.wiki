# scriptshow label

When this label is added to a node, the Show script property is added.
The content of this should be a javascript function drawing something on the screen.

The function must be in arrow form and has the following arguments
trussNode: The truss node containing the view used to draw things
time : number representing the time from the truss creation
graphicDebugLevel: a number between 0 and 10 that determines how much extra info that should be drawn. Normally, the object should not be drawn if this is 0.

The javascript 'this' keyword will reference the object containing the label, ie the node or tensor. 

***
## Example
Position script:

`(truss, time, graphicDebugLevel = 0) => {`

`  let view=truss.view;`

`  view.context.strokeStyle = 'red';`

`  this.highLight(view.context);`

`  if (view.inside(this.getPosition())) {`

`					view.context.lineWidth = 2;`

`					view.context.beginPath();`

`					view.drawCircle(this.getPosition(), .5);`
					`view.drawLine(Vector.subtractVectors(this.getPosition(), new Position(0, 0.5)), Vector.addVectors(this.getPosition(), new Position(0, 0.5)));`
					`view.drawLine(Vector.subtractVectors(this.getPosition(), new Position(0.5, 0)), Vector.addVectors(this.getPosition(), new Position(0.5, 0))); `

`					view.context.stroke();`

`				}`

`				return 1; // blocks all other drawing of this node.`

`			}`

This will force the node to move up and down around position (5, 10).