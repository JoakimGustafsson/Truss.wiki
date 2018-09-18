# button label

When this label is added to a node, a button apears next to the node.
The content of this should be a javascript function that is executed when the button is pressed.
The text on the button will be the same as the node name.

The function must be in arrow form and has the same arguments as a normal button 'click' HTML javascript function.

The javascript 'this' keyword will reference the object containing the label, ie the node. 

***
## Example
Button script:

`() => {alert("Button pressed");}`

