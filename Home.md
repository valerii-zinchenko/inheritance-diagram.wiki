## Architecture diagram

![Architecture diagram](wiki/architecture.png)

1. The name of node of interest, map of nodes (node name - node info) and optional options should be provided on the library input
1. If options were provided, then library sets the options to the internal respective processing node
1. Input adapter
	1. Let _NOI_ will be the result of creating a `GraphNode` from the data of node of interest. The data is taken from the map of nodes
	1. Replace all related node names (parent, mixes, children) inside of the _NOI_ into `GraphNode`. All node data is taken from the map of nodes. If data for some node is missing, then an empty `GraphNode` will be created
1. Transfer _NOI_ to the positioning processor
	1. Generate a grid of nodes related to _NOI_

		NOTE 1: Here the final physical node dimensions and spacings are not taken into the account

		NOTE 2: Currently the position of parent, mixin and child nodes cannot be changed (parent nodes are top, mixins are left and children are bottom)

	1. Center all nodes relative to _NOI_
1. Transfer the grid of nodes and _NOI_ to the rendering processor
	1. Scale the relative coordinate system to the final rendered coordinate system
	1. Create the main SVG container
	1. Create visual elements for each node
		* Make links from node if possible
		* Add specific classes
	1. Create connecting lines
1. Transfer the created SVG container to the output adapter
	1. Add default and custom CSS
	1. Convert the SVG element into the string
	1. Let _result_ be the SVG element converted into the string
1. Return _result_


### Example of map of nodes

```js
{
	Node: {
		parent: 'ParentNode',
		children: ['Child', 'Child2'],
		mixes:['Mixin', 'Mixin2', 'Mixin3']
	},
	ParentNode: {
		parent: 'Object',
		children: ['Node'],
		link: '#ParentNode'
	},
	Child2: {
		link: '#Child2',
		children: ['Child3', 'Child4']
	},
	Mixin3: {
		link: '#Mixin3'
	}
}
```
