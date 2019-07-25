A node represent a position in 2D space. All tensors must be connected to a start and an end node.


Parameters:
* X position (the position to the right of the Origin).
* Y Position (The position below the Origin).
* [[Labels]] (By adding labels it is possible for other things to reference this node and change the nodes behavior.)


Common node labels:
* moveable - this node moves when subject to force (through a tensor)
* angle - this node has a specific angle that can change when subject to torque (through a tensor)
* [[truss|Truss node]] - this node can be 'entered' and contain its own (sub)truss. Each node points to its parent truss node.
* selector - the node that follows the cursor and is used to select other nodes or tensors for editing purposes.
* [[scriptposition]] - this forces the position of the node to be the javascript returned Position object
* [[scriptshow]] - this overrides the normal drawing of the node with your own javascript
* [[anglenode]] - This node acts as a sort of stiff joint that tries to keep the [[angletensor|anglenode]] labled tensors at constant angle depending on its torque constant.


<table style="width:100%">
  <tr>
    <th>Label</th>
    <th>Properties</th> 
    <th>Behaviour</th>
  </tr>
  <tr>
    <td>node</td>
    <td>a, constant</td> 
    <td>b</td>
  </tr>
  <tr>
    <td>moveable</td>
    <td>c</td> 
    <td>this node moves when subject to force (through a tensor)</td>
  </tr>
  <tr>
    <td>truss</td>
    <td>constant</td> 
    <td>[[truss|Truss node]] - this node can be 'entered' and contain its own (sub)truss. Each node points to its parent truss node.</td>
  </tr>
  <tr>
    <td>selector</td>
    <td>constant</td> 
    <td>selector - the node that follows the cursor and is used to select other nodes or tensors for editing purposes.</td>
  </tr>

  <tr>
    <td>scriptposition</td>
    <td>constant</td> 
    <td>[[scriptposition]] - this forces the position of the node to be the javascript returned Position object</td>
  </tr>
 <tr>
    <td>scriptshow</td>
    <td>constant</td> 
    <td>[[scriptshow]] - this overrides the normal drawing of the node with your own javascript</td>
  </tr>
 <tr>
    <td>angle</td>
    <td>constant</td> 
    <td>this node has a specific angle that can change when subject to torque (through a tensor)</td>
  </tr>
 <tr>
    <td>anglenode</td>
    <td>constant</td> 
    <td>[[anglenode]] - This node acts as a sort of stiff joint that tries to keep the [[angletensor|anglenode]] labled tensors at constant angle depending on its torque constant.</td>
  </tr>
 <tr>
    <td>hardnode</td>
    <td>constant</td> 
    <td>d</td>
  </tr>
</table>