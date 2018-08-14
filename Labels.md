Labels are words that are added to a [[Node|Nodes]] or [[Tensor|Tensors]].

The use of Labels are realized in two steps.
* It can be used to reference the node from somewhere else.
* As a consequence the behavior of the [[Node|Nodes]] or [[Tensor|Tensors]] may change when labels are added.

You can add any word you want as a label, however, some words are hardcoded to change its behaviour. In order to determine how to do that, several new parameters might be added.