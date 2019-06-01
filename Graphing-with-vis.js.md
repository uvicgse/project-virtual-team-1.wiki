# Visualizations in VisualGit
VisualGit uses vis.js's Network package to visualize your repository as a linked graph. The documentation can be found [here](https://visjs.org/docs/network/). The main graph is created, sorted, and populated in the `app > misc > graphing.ts` file.
## Basic Graphing Introduction
### Defining the Functions
_Organizing Functions_  
`processGraph()`: Initializes the graph variables in order to sort commits, and graph them.  
`sortCommits()`: Wanders through the various commits, and sorts them to be ordered on a timeline.  
`populateCommits()`: Orders the commits to be associated with each author, associating parents to each node. This ordering eventually deals with the various zoom levels of graph.  
`addEdges(), addAbsEdge(), addBasicEdge()`: All add edges to the varying levels of zoom of the graph.  
`sortBasicGraph()`: Is as named, it sorts the graph.  
`makeBranchColor()`: Looks for branches associated with the repository, and places them in order along the same timeline as created by `sortCommits()`  

_Node Creating Functions_  
The commit nodes created with these functions are sometimes condensed based on the level of zoom you are currently sitting at within the graph.  This condensing of nodes is dependent on how large the repository is. If it is a fairly small repository, with few commits, there may be no condensing at all. Each node will show the author of the commit when hovered over with the mouse.  

`makeBasicNode()`: This function creates the nodes, and edges you view when you first open a repository with VisualGit. This is the highest level of zoom for the graph. It should show branches, and tags associated with a series of commits that may, or may not, be currently condensed into one node. At this level the hover text is the author, and the number of commits they've made.  
`makeAbsNode()`: This function creates the nodes, and edges viewed when you zoom in one level on a repository. This is the second level of zoom for the graph, and should still show branches, and tags associated with a single, or series of commits depending on how condensed the nodes remain. At this level the hover text is the author, and the number of commits they've made.  
`makeNode()`: This function creates the nodes, and edges viewed at the largest zoom level on a repository. This zoom level will show the author, and the individual commit messages for each commit when the node is hovered over.  
  
The remaining functions in the file are additional organization functions that create edges, define a numerical identification system, and allow for the manipulation of the graph.  

### Nodes and Their Properties
Each of the node creating functions has an `add()` function within it. Here's what each of the defined properties are:  
**id:** a unique identification of the node.  
**shape:** defines what the node looks like. The definition comes from the list of shapes featured in the [node documentation](https://visjs.org/docs/network/nodes.html). _image, circularImage,_ and _icon_ all depend on the **image** definition as they are independently defined images.  
**title:** the text shown when the mouse hovers over the node.  
**image:** optional dependency on if the shape defined is _image, circularImage,_ or _icon_. In VisualGit the image is being defined by a function found in the `app > misc > images.ts` file.
**label:** text that is shown either in, or under the defined shape. There are some shapes that show the text outside of the shape. These are defined in the [node documentation](https://visjs.org/docs/network/nodes.html).  
**physics & fixed:** the nodes in VisualGit are not defined as part of the physics simulation. The Physics variable allows for the nodes to be dragged around manually.  
**x & y:** the initial x and y coordinates of the nodes.  

### Node Identification
At the start of each node function `makeBasicNode(), makeAbsNode(),` and `makeNode()` a node is defined with a simple id: `id`. This is the node associated with a single, or condensed number of commits.  
If a branch, or tag exists, a specialized node is created for each of them.

### Edges and Their Properties
Following the addition of a specialized node (branch or tag), is the addition of an edge. This `.add()` function is fairly self explanatory:  
**from:** This is the **id** of the node VisualGit is adding an edge from. In `app > misc > graphing.ts` this is identical to the **id** of the node defined just above it.  
**to:** This is the id of the node VisualGit is adding an edge to. In `app > misc > graphing.ts` this is the commit node.  

### Possibly Helpful Variable Definitions
**c:** A reference to the _commitHistory_ array that contains a list of all the commits associated with the repository.  
**bname:** An array of branch names.  
**tags:** An array of tag names.

