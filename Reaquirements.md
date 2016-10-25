## Node

1. It should have a name property
1. It should know own parent nodes (order is not important, FIFO will be used)
1. It should know own child nodes (order is not important, FIFO will be used)
1. It should know nodes which was mixed in (order is not important, FIFO will be used)

Example of a node object:

```js
{
	name: '',
	parents: [],
	children: [],
	mixins: []
}
```


## Diagram

1. All parent nodes should be displayed
1. Children nodes:
	1. All own children should be displayed
	1. Next levels of inheritance should be displayed if:
		- The amount of own children is not more that 5
		- The amount of next children level is not more than 3
1. All mixed in nodes should be displayed


### View recommendations

- Rectangle with a node name inside, aligned by center
- display `(+)` after the node name to indicate that that node has children that are not displayed on the current diagram
- The whole area should behave as a link to redirect to an appropriate node description
- All displayed nodes should have the same dimension
- Node should be vertically and horizontally equidistant
	- horizontal step - 10px
	- vertical step - 25px
- Parent nodes should be positioned on one side, child nodes on the other

	*For example parent nodes are positioned on top of the diagram and child nodes on the bottom.*

- Connecting lines are starting and ending at the center of a node edge

#### Colors:

- Border:
	- Solid black - node with an available description
	- Solid gray - node without a description
	- Dashed orange - mixed in node
- Area:
	- Gray - active node
	- No/white - any other nodes
- Connecting arrows:
	- to a parent node - solid black arrow
	- to a mixed in node - dashed orange arrow
