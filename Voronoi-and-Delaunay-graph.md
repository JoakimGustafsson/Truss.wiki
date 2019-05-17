Voronoi and Delaunay graph

## Seed
Seed nodes are the initial points in the system that generates the cells.

Everything inside the cell is closer to the cells seed than any other seed.

The seed nodes must have the 'seed' label. This adds the 'firstEdgeNode' property.

## Cell edge
These edge tensors constitutes the cells limits. They connect two cell nodes.

The cell edge tensors must have the 'celledge' label. This adds the 'startSeed' and 'endSeed' property.

## Cell node
The cell nodes are the endpoints of the cell edges, marking the boundary of a cell, surrounding a seed.

The cell node must have the 'cellnode' label. 
