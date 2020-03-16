Collision handling is one of the most complex parts of the physics engine so far.

For now collisions is handled like this.

On the tensor, two labels should be put.
The first label determines how collision is detected. The 'collide' label is an example of this.
The second label determines how a collision is handled. The 'rubberbounceactuator' label is an example of this.

On the actual node that should be considered for collision, only a custom label (the same name as the content of the 'collisionLabel' on the tensor) needs to be added.

Example
`new Tensor(end2, end, 'spring **rubberbounceactuator** **collide**',`
`new Tensor(end2, end, 'spring **rubberbounceactuator** **collide**',`
`	{`
`	'name': 'bottom',`
				'constant': 10,
				'**collisionLabel**': '**bounce**',
				'equilibriumLength': 0.1,
			});`
new Node(this.world, this.parentTrussNode, '**bounce** moveable', 
                        {
				'name': 'ball'
				'mass': 1,
				'size': 0.02,
				'localPosition': new Position(2, 3),
				'velocityLoss': 1,
			})
