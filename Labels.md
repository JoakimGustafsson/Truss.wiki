Labels are words that are added to a [[Node|Nodes]] or [[Tensor|Tensors]].

The use of Labels are realized in two steps.
* It can be used to reference the node from somewhere else.
* As a consequence the behavior of the [[Node|Nodes]] or [[Tensor|Tensors]] may change when labels are added.

You can add any word you want as a label, however, some words are hardcoded to change its behaviour. In order to determine how to do that, several new parameters might be added.

`<table style="width:100%">
  <tr>
    <th>Firstname</th>
    <th>Lastname</th> 
    <th>Age</th>
  </tr>
  <tr>
    <td>Jill</td>
    <td>Smith</td> 
    <td>50</td>
  </tr>
  <tr>
    <td>Eve</td>
    <td>Jackson</td> 
    <td>94</td>
  </tr>
</table>`