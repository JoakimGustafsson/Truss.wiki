A node represent a position in 2D space. All tensors must be connected to a start and an end node.


Parameters:
* X position (the position to the right of the Origin).
* Y Position (The position below the Origin).
* [[Labels]] (By adding labels it is possible for other things to reference this node and change the nodes behavior.)


Common node labels:
<table style="width:100%">
  <tr>
    <th>Label</th>
    <th>Properties</th> 
    <th>Behaviour</th>
  </tr>
  <tr>
    <td>node</td>
    <td>position(x,y), name, visibility, size, color</td> 
    <td>the base label for all nodes</td>
  </tr>
  <tr>
    <td>moveable</td>
    <td>mass, nodefriction</td> 
    <td>this node moves when subject to force (through a tensor)</td>
  </tr>
  <tr>
    <td>[[truss|Truss node]]</td>
    <td>screensize, worldsize, offset, lockedratio, timemultiplier</td> 
    <td>this node can be 'entered' and contain its own (sub)truss. Each node points to its parent truss node.</td>
  </tr>
  <tr>
    <td>selector</td>
    <td></td> 
    <td>selector - the node that follows the cursor and is used to select other nodes or tensors for editing purposes.</td>
  </tr>

  <tr>
    <td>[[scriptposition]]</td>
    <td>positionscript</td> 
    <td>this forces the position of the node to be the javascript returned Position object</td>
  </tr>
 <tr>
    <td>[[scriptshow]]</td>
    <td>showscript</td> 
    <td>this overrides the normal drawing of the node with your own javascript</td>
  </tr>
 <tr>
    <td>angle</td>
    <td>constant</td> 
    <td>this node has a specific angle that can change when subject to torque (through a tensor)</td>
  </tr>
 <tr>
    <td>[[anglenode]]</td>
    <td>constant</td> 
    <td>This node acts as a sort of stiff joint that tries to keep the [[angletensor|anglenode]] labled tensors at constant angle depending on its torque constant.</td>
  </tr>
 <tr>
    <td>button</td>
    <td>buttonscript</td> 
    <td></td>
  </tr>
 <tr>
    <td>debug</td>
    <td></td> 
    <td>This node acts as a sensor that will fill in values in the debug window</td>
  </tr>
 <tr>
    <td>center</td>
    <td></td> 
    <td>if this label is set, the view will always be centered on this node</td>
  </tr>
 <tr>
    <td>keysensor</td>
    <td>key, restposition </td> 
    <td>The position of this node will depend on the keyes pressed on the keyboard</td>
  </tr>
 <tr>
    <td>gravitywell</td>
    <td>constant, mass, name</td> 
    <td>This will be the center of gravity when using the gravity button to automattically add a gravity fields</td>
  </tr>
 <tr>
    <td>picture</td>
    <td></td> 
    <td></td>
  </tr>
 <tr>
    <td>sensor</td>
    <td></td> 
    <td>abstract label for all nodes triggered in the sensor phase</td>
  </tr>
 <tr>
    <td>velocitynode</td>
    <td>velocity</td> 
    <td>displays the velocity in the editing window</td>
  </tr>
 <tr>
    <td>collide</td>
    <td>collisionlabel</td> 
    <td>this node will collide with tensors containing the collisionlabel</td>
  </tr>
 <tr>
    <td>hardball</td>
    <td>elasticModulus</td> 
    <td>A node that bounces with other nodes on the same tensor when they touch, the 'hardness' depends on the elasticModulus</td>
  </tr>
</table>