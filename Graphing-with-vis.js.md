# Visualizations in VisualGit
VisualGit uses vis.js's Network package to visualize your repository as a linked graph. The documentation can be found [here](https://visjs.org/docs/network/). The main graph is created, sorted, and populated in the `app > misc > graphing.ts` file. The graph's options are created in `app > misc > graphSetup.ts`.
## Graphing.ts Introduction
### Defining the Functions
_Organizing Functions_  
`processGraph()`: Initializes the graph variables in order to sort commits, and graph them.  
`sortCommits()`: Wanders through the various commits, and sorts them to be ordered on a timeline.  
`populateCommits()`: Orders the commits to be associated with each author, associating parents to each node. This ordering eventually deals with the various zoom levels of graph.  
`addEdges(), addBasicEdge()`: All add edges to the varying levels of zoom of the graph.  
`sortBasicGraph()`: Is as named, it sorts the graph.  
`makeBranchColor()`: Looks for branches associated with the repository, and places them in order along the same timeline as created by `sortCommits()`  

_Node Creating Functions_  
The commit nodes created with these functions are sometimes condensed based on the level of zoom you are currently sitting at within the graph.  This condensing of nodes is dependent on how large the repository is. If it is a fairly small repository, with few commits, there may be no condensing at all. Each node will show the author of the commit when hovered over with the mouse.  

`makeBasicNode()`: This function creates the nodes, and edges you view when you first open a repository with VisualGit. This is the highest level of zoom for the graph. It should show branches, and tags associated with a series of commits that may, or may not, be currently condensed into one node. At this level the hover text is the author, and the number of commits they've made.  
`makeNode()`: This function creates the nodes, and edges viewed at the largest zoom level on a repository. This zoom level will show the author, and the individual commit messages for each commit when the node is hovered over.  
  
The remaining functions in the file are additional organization functions that create edges, define a numerical identification system, and allow for the manipulation of the graph.  

### Nodes and Their Properties
Each of the node creating functions has an `add()` function within it. Here's what each of the defined properties are:  
**id:** a unique identification of the node.  
**shape:** defines what the node looks like. The definition comes from the list of shapes featured in the [node documentation](https://visjs.org/docs/network/nodes.html). _image, circularImage,_ and _icon_ all depend on the **image** definition as they are independently defined images. _icon_ needs the additional dependency in `index.html` for font-awesome: `<link rel="stylesheet" href="node_modules/font-awesome/css/font-awesome.css" type="text/css">` as visjs currently uses an older font-awesome version that looks for this folder specifically.     
**title:** the text shown when the mouse hovers over the node.  
**image:** optional dependency on if the shape defined is _image, circularImage,_ or _icon_. In VisualGit the image is being defined by a function found in the `app > misc > images.ts` file.
**label:** text that is shown either in, or under the defined shape. There are some shapes that show the text outside of the shape. These are defined in the [node documentation](https://visjs.org/docs/network/nodes.html).  
**physics & fixed:** the nodes in VisualGit are not defined as part of the physics simulation. The Physics variable allows for the nodes to be dragged around manually.  
**x & y:** the initial x and y coordinates of the nodes.  

### Node Identification
At the start of each node function `makeBasicNode()`, and `makeNode()` a node is defined with a simple id: `id`. This is the node associated with a single, or condensed number of commits.  
If a branch, or tag exists, a specialized node is created for each of them.

### Edges and Their Properties
Following the addition of a specialized node (branch or tag), is the addition of an edge. This `.add()` function is fairly self explanatory:  
**from:** This is the **id** of the node VisualGit is adding an edge from. In `app > misc > graphing.ts` this is identical to the **id** of the node defined just above it.  
**to:** This is the id of the node VisualGit is adding an edge to. In `app > misc > graphing.ts` this is the commit node.  

### Possibly Helpful Variable Definitions
**c:** A reference to the _commitHistory_ array that contains a list of all the commits associated with the repository.  
**bname:** An array of branch names.  
**tags:** An array of tag names.

## Modules
The initial modules are initialized in `graphSetup.ts` and are defined on vis.js [here](https://visjs.org/docs/network/#modules). Module definitions can be changed or overwritten in other files as seen in `graphing.ts` when branches and tags are added to the graph, and for the ahead/behind colours of the nodes.  

## Events
There are a series of [events](https://visjs.org/docs/network/#Events) that can be added to the graph. Some of the these events are triggered by the interaction module definition. They are useful for graph manipulation, and are defined in `graphSetup.ts`.

You can leverage specific events by:  
`network.on("[event-name]", function(){}` and define what should occur during said event.

# Future Development
Issue [#197](https://github.com/uvicgse/project-virtual-team-1/issues/197) speaks to a feature requested by the product owner making the graph more readily visible upon initial launch of the program. This will likely be done using the `graphing.ts` and `graphSetup.ts` files and the [vis.js documentation](https://visjs.org/docs/network/).

### Research
The likely solution to creating a graph that is better viewed upon launch may depend on three key points in vis.js:  
* [layout](https://visjs.org/docs/network/layout.html)
* [viewport](https://visjs.org/docs/network/#methodViewport): specifically the focus() method  
* [groups](https://visjs.org/docs/network/groups.html): [example 1](https://visjs.org/examples/network/nodeStyles/groups.html), [example 2](http://www.howtobuildsoftware.com/index.php/how-do/bUqw/javascript-visjs-visjs-fit-a-set-of-nodes-on-screen)  
  
The graph currently sets a randomSeed of 1, with experimentation this can likely be manipulated to the desired effect. Using this in conjunction with setting focus() to the master branch after it's been created, or setting focus() to the head commit should allow the graph to show the important information first.  
  
It might be beneficial to experiment with the hierarchical layout as well to see if the graph is generated in a better way. Hierarchical may allow for better layout manipulation, and a horizontal orientation.

Additionally leveraging the [network examples](https://visjs.org/network_examples.html) from vis.js, should help with solving the problems behind the desired out-comes.  

### Using Network Examples
The examples are a little counter intuitive to use. Open the chosen example, then open the development panel of your browser (usually F12). This should show how the vis.js code is being utilized for reverse engineering of the desired outcome. There will likely be a lot of combination needed to achieve the desired layout options. The various options, like layout, are found within the `html` file as a `<script>`, to utilize these in VisualGit, add these to the `graphSetup.ts` file in the appropriate module definition in the _options_ variable near the beginning of the file.








