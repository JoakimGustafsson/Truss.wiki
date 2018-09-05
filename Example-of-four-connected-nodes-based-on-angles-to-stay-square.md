See [[anglenode]] for more details about angle handling.

TODO: change this example since torque constant has been moved from node to tensor

The example below model a square (top, left, bottom right) where left and right node have angle constraints:


		let top = new Node(this.world, this, 'moveable', {
			'name': 'top',
			'mass': 1,
			'localPosition': new Position(5, 9),
			'torqueConstant': 10,
		});

		let left = new Node(this.world, this, 'moveable anglenode', {
			'name': 'left',
			'mass': 1,
			'localPosition': new Position(3, 7),
			'angle': 0,
			'torqueConstant': 10,
		});

		let right = new Node(this.world, this, 'moveable anglenode', {
			'name': 'right',
			'mass': 1,
			'localPosition': new Position(7, 7),
			'angle': 0,
			'torqueConstant': 10,
		});

		let bottom = new Node(this.world, this, 'moveable', {
			'name': 'bottom',
			'mass': 1,
			'localPosition': new Position(5, 9),
		});

		new Tensor(top, right,
			'spring angletensor',
			{
				'constant': 100,
				'equilibriumLength': 5,
				'angle1': 1,
				'angle2': -2,
			});
			
		new Tensor(right, bottom,
			'spring angletensor',
			{
				'constant': 100,
				'equilibriumLength': 5,
				'angle1': 2,
				'angle2': -1,
			}); 

