Labels are words that are added to a [[Node|Nodes]] or [[Tensor|Tensors]].

The use of Labels are realized in two steps.
* It can be used to reference the node from somewhere else.
* As a consequence the behavior of the [[Node|Nodes]] or [[Tensor|Tensors]] may change when labels are added.

You can add any word you want as a label, however, some words are hardcoded to change its behaviour. In order to determine how to do that, several new properties might be added.

`<table style="width:100%">
  <tr>
    <th>Label</th>
    <th>Properties</th> 
    <th>Behaviour</th>
  </tr>
  <tr>
    <td>moveable</td>
    <td>Mass, Node friction</td> 
    <td>This node can now be subject to forces that generate acceleration, i.e change in velocity. Acceleration = Force/Mass. Then each tick of time, the acceleration is added to the velocity, and the velocity is added to the noes position. So the higher Mass, the lower the acceleration will be. Node friction is the amount of velocity that the node will loose each tick of time all of its own. Velocity=Velocity*Node friction. a value of 1 would mean a free floating node and a value of 0.1 would mean a node that scrapes hard against the background</td>
  </tr>
  <tr>
    <td>color</td>
    <td>Color</td> 
    <td>What color should the node have if it is drawn</td>
  </tr>
</table>`