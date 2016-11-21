## Architecture

```
            ________________________________________________________________________
           |                                                                        |
           | library                                                                |
           |                                                                        |
           |                                                                        |
           |                ***************************************                 |
           |                * core                                *                 |
           |                *                                     *                 |
 _______   |   +---------+  *   +-------------+    +-----------+  *   +---------+   |    ________
|       |  |   |         |  *   |             |    |           |  *   |         |   |   |        |
| input |--+-->| input   |--+-->| positioning |--->| rendering |--+-->| output  |---+-->| output |
|_______|  |   | adapter |  *   | strategy    |    | engine    |  *   | adapter |   |   |________|
           |   |         |  *   |             |    |           |  *   |         |   |
           |   +---------+  *   +-------------+    +-----------+  *   +---------+   |
           |                *                                     *                 |
           |                ***************************************                 |
           |________________________________________________________________________|
```


## Node description

1. It should have a name property
1. It should know own parent node
1. It should know own child nodes (order is not important, FIFO will be used)
1. It should know nodes which was mixed in (order is not important, FIFO will be used)

### `NodeData`

Raw node data structure, which will be accepted as input argument for further processing.

```js
{
	name: '',
	parent: '',
	children: [],
	mixins: []
}
```


## Diagram

1. All parent nodes till the root parent node
1. All own children should be displayed
1. All mixed in nodes should be displayed


## Building

### Abstract `getParentStack(nodeName, nopeMap)`

1. Let `node` will be the [node description](#node-description), which is stored in `nodeMap` under the name `nodeName`
1. If `node` is **null** after lookup into the `nodeMap`, then
	1. This is unreachable node and it should return an empty array
1. If `state` is **undefined** or **none** then
	1. Let `node._parentStack` be an empty array
	1. Set `state` for the `node` to **in progress**
	1. If `node` has `parent` property, then
		1. Push `node.parent` into the `node._parentStack`
		1. Concatenate the `node._parentStack` with the result of `getParentStack(node.parent, nodeMap)` and store the concatenation result in into `node._parentStack`
	1. Set `state` for the `node` to **done**
	1. Return `node._parentStack`
1. Else if `state` is **in progress**, then
	1. Throw an exception that cyclic dependency was occurred
1. Else if `state` is **done**, then
	1. Return `node._parentStack`


### Abstract build diagram function `buildDiagramFor(node, nodeMap)`

This builds a diagram for a single `node`. `nodeMap` is required for identifying a stack of parent nodes. The resulting format and exact representation is not covered here. For more details refer to [view recommendations](#view-recommendations)

1. Render `node`
1. Let `parents` be the result of `getParentStack(node, nodeMap)`
1. Render `parents` and connect them with rendered `node`
1. Render own children only (`node.children`) and connect them with rendered `node`
1. Render own mixins only (`node.mixins`) and connect them with rendered `node`
1. Return the resulting diagram

### Build diagrams `build(path)`

1. Path to the folder where the resulting diagrams will be stored is required
1. Let `nodes` be an array of [node descriptions](#node-description) which will be passed as input argument
1. Let `nodeMap` be the converted array of nodes to the map, where the key will be a node name and the value is a [node description](#node-description)

	*This will guarantie that there is no node diplicates.*

1. For each `name` in the `nodeMap`, do
	1. Let `node` be the [node descriptions](#node-description) stored in the map under the name **name**
	1. Let `result` will be the result of `buildDiagramFor(node, nodeMap)`
	1. Save `result` in SVG format with the name `name` to the path `path`


## View recommendations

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

### Colors:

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


## Roadmap

### v1.1

#### To [Diagram](#diagram)

1. Children nodes:
	1. All own children should be displayed
	1. Next levels of inheritance should be displayed if:
		- The amount of own children is not more that 5
		- The amount of next children level is not more than 3

