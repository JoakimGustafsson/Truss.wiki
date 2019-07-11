A tensor represent a connection between two [[Nodes]].
A tensors base behaviour is most often to transmit [[force]] in some sense.


Parameters:
* Start node - the node the tensor starts from
* End node - the node the tensor ends in
* [[Labels]] (By adding labels it is possible for other things to reference this tensor and change its behavior.)


Common tensor labels:
* spring - makes the tensor act like a classical 'physics' spring. Push the nodes apart if they are too kloas and pull them together if they are too far apart.
* pullspring- makes the tensor act like a rubber band. As long as it is stretched it pulls the nodes togther, but if they are closer than the relaxed length of the band, it does nothing.
* field- a force field between two nodes are inversely proportional to the square of the distance
* absorber - acts like a dampener between two nodes. as opposed to many other tensor types, that base the force on the distance between the nodes, the absorber instead base the force on the relative difference in speed between the nodes. In other words, if they move fast towards or away from each other, the absorber generates a force that tries to slow their relative speed down. Take care when using this type of tensor. a too high dampeningConstant gives too much force to the node and it sails away into infinity. I also noticed that It only makes sense to use this in combination with a spring label, otherwise there is nothing to 'balance the force from the absorber.
* [[angletensor|anglenode]] - This tensor reacts to [[anglenode]] labled nodes and ad attempts to stay at constant angle from the other angletensor marked tensor acting on the same node.


<table style="width:100%">
  <tr>
    <th>Label</th>
    <th>Properties</th> 
    <th>Behaviour</th>
  </tr>
  <tr>
    <td>spring</td>
    <td>equilibriumlength, constant</td> 
    <td>makes the tensor act like a classical 'physics' spring. Push the nodes apart if they are too close and pull them together if they are too far apart.</td>
  </tr>
  <tr>
    <td>pullspring</td>
    <td>equilibriumlength, constant</td> 
    <td>makes the tensor act like a rubber band. As long as it is stretched it pulls the nodes togther, but if they are closer than the relaxed length of the band, it does nothing.</td>
  </tr>
  <tr>
    <td>field</td>
    <td>constant</td> 
    <td>a force field between two nodes are inversely proportional to the square of the distance</td>
  </tr>
  <tr>
    <td>absorber</td>
    <td>absorber</td> 
    <td>acts like a dampener between two nodes. as opposed to many other tensor types, that base the force on the distance between the nodes, the absorber instead base the force on the relative difference in speed between the nodes. In other words, if they move fast towards or away from each other, the absorber generates a force that tries to slow their relative speed down. Take care when using this type of tensor. a too high dampeningConstant gives too much force to the node and it sails away into infinity. I also noticed that It only makes sense to use this in combination with a spring label, otherwise there is nothing to 'balance' the force from the absorber.</td>
  </tr>
  <tr>
    <td>[[angletensor|anglenode]]</td>
    <td>startangle, torqueconstant1, endangle, torqueconstant2</td> 
    <td>This tensor reacts to [[anglenode]] labled nodes and attempts to stay at constant angle from the other angletensor-marked tensors acting on the same node.</td>
  </tr>
  <tr>
    <td>impulsespring</td>
    <td>nodes:size, nodes:elasticModulus</td> 
    <td>This tensor type is used to prevent the end nodes from colliding by using the two endnodes sizes to see when the tensor is so short that they toch each other, then the nodes' elesticModulus is used to push them apart</td>
  </tr>
</table>