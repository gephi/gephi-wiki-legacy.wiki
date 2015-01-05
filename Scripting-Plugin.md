This introduction tutorial will guide you through the features of the Gephi Scripting Plugin. The plugin originated as a [GSoC 2011 project](https://gephi.org/2011/gsoc-mid-term-scripting-plugin), in a joint proposal with the [GUESS](http://graphexploration.cond.org/) project which aimed at porting the Gython language as a console plugin for Gephi.

![console](https://cloud.githubusercontent.com/assets/197285/5621763/951d8a5e-9539-11e4-9a4f-9f925060ddb9.png)

*A sample scripting console session.*

## Background

The Scripting Plugin provides a console in which the user can execute Python commands and manipulate the graph. The plugin allows users to do tasks that are usually repetitive and tedious on the GUI in a very easy way, by making the graph accessible through a concise scripting language called Gython.

Gython was originally conceived by the GUESS project and consists of a Domain-Specific Language for manipulating graph structures, implemented over Python. Among the main features of the language are:

- Nodes and edges are exported to the scripting language as regular objects. Attributes of these objects can be accessed directly (e.g. v1.color).
- Additional operators for handling graph structures, like the A -> B operator, which selects all the edges that connect the nodes (or set of nodes) A and B.
- Filters can be easily created with the comparison operators on nodes or edges attributes (e.g., dept == "IT" builds a filter that selects all nodes in the IT department).
- The attributes of a set of nodes can be set easily with a single command (e.g., (dept == "IT").color = blue sets the color of all the nodes in the IT department to blue).

## Installation

The Scripting Plugin can be installed through the Gephi's Tools/Plug-ins menu:

1. Go to the Tools > Plug-ins menu on Gephi's user interface.
2. Open the Available Plugins tab.
3. Click the "Reload Catalog" button, to make sure you have an up-to-date catalog.
4. Select the "Scripting Plugin" on the list and click the Install button.

After installation, the plugin can be accessed through the left slide on Gephi's UI (as shown on figure) or through the Window > Console menu. 

![console-location](https://cloud.githubusercontent.com/assets/197285/5621764/9525a69e-9539-11e4-9232-f70fd38fe917.png)

*Location of the Scripting Console on Gephi's UI.*

## Usage

Since the plugin's language is based on Python, it is desirable that you have some basic Python knowledge to work with the plugin. Although, you should be able to follow this quick start guide even if you have never programmed before.

After installing the plugin, you can open the Console through the Window menu from Gephi's user interface. The Console window works similarly to a command line window that you would find in most operating systems: you type commands into this console and hit enter to have them evaluated.

If you type there a simple arithmetic expression like 2 + 2, you should get the following output on the console:

```python
>>> 2 + 2
4
```

The next sections assume that you have a graph opened on the current workspace. You can use any of the [Gephi sample datasets](`http://wiki.gephi.org/index.php/Datasets) or any graph of your own. Note that there is one console session for each workspace. This means that you can only access the current workspace through the console session.

### Accessing the Graph

The main graph object can be accessed through the reserved variable name `g` (or through the alias `graph`). This object has a few methods and attributes. The most important ones are probably the attributes `nodes` and `edges`, which are respectively the set of the graph's nodes and edges.

Let's say that, for example, you would like to see the set of nodes and the set of edges of the graph:

```python
>>> g.nodes
set([v1, v2, v3, v4, v5, v6, v7, v8])
>>> g.edges
set([e1, e2, e3, e4, e5])
```

Based on the output above, we can conclude that this graph has 8 nodes and 5 edges. To get the number of nodes and edges through code, you can use the len built-in function from Python:

```python
>>> len(g.nodes)
8
>>> len(g.edges)
5
```

As you can see, each node and edge of the graph can also be accessed through reserved variables. You can access the nodes simply by prefixing the node id with "v", while the edges can be accessed by prefixing the edge id with "e". Gython names them based on their internal identification number on the Gephi toolkit.

The graph object "g" has three methods to look if the graph is directed, undirected or mixed: isDirected, isUndirected and isMixed:

```python
>>> g.isDirected()
False
>>> g.isUndirected()
True
```

### Nodes

To access a node from the console, just prefix the node's id with v. If you're unsure of the node's id, you can check the Data Laboratory or just see the entire list of nodes by calling "g.nodes" in the console.

The nodes objects (v1, v2, etc) make it very easy to read/write attributes to nodes. For instance, if you have a node attribute column called "gender" you can access it directly for both reading and writing, for example:

```python
>>> v42.gender = "female"
>>> v42.gender
"female"
```

Topological attributes and other default attribute columns are also available from the node object attributes:

Attribute  | Type | Read-Only | Description
-----------| ---- | --------- | -----------
color | java.awt.Color (or simply "color") | No | The color of the node
size | Float | No | The size of the node
label | String | No | The label of the node
x | Float | No | The x coordinate of the node
y | Float | No | The y coordinate of the node
fixed | Boolean | No | True if the node's position is fixed
indegree | Integer | Yes | The number of incoming edges incident to node
outdegree | Integer | Yes | The number of outgoing edges incident to node
degree | Integer | Yes | The degree of the node
neighbors | Set | Yes | A list of the nodes that are connected to the node 


So, if you want to set v1's color to red, you can run the following command:

```python
>>> v1.color = red
```

To get the set of neighbors of a given node:

```python
>>> v1.neighbors
set([v5, v7])
```

Or to get the degree of a node:

```python
>>> v1.degree
2
```

Creating new attribute columns is straightforward. If you try to set a node's attribute that does not exist, its corresponding attribute column will be created automatically.

### Edges

Accessing edges through the scripting console is done in a similar way as nodes, but through the reserved variable names prefixed with "e". You can also access your edge's attributes with the same notation as nodes. Let's say you have a edge attribute column called "relationship":

```python
>>> e4.relationship = "friends"
>>> e4.relationship
"friends"
```

Just like nodes, edges also have some default attributes available:

Attribute  | Type | Read-Only | Description
-----------| ---- | --------- | -----------
color | java.awt.Color (or simply "color") | No | The color of the edge
weight | Float | No | The color of the edge
label | String | No | The label of the edge
directed | Boolean | Yes | Indicates if this edge is directed
source | Node | Yes | The source of this edge
target | Node | Yes | The target of this edge


These attributes work just like the nodes' attributes. So, if you want to see which is the source node of the edge e3, you would just run the following command:

```python
>>> e3.source
v2
```

The Additional Operators

If compared to Python, the Gython grammar has four additional operators for selecting edges. These operators work as follows:

- v1 <-> v2: selects the undirected edge connecting nodes v1 and v2.
- v1 -> v2 (or v2 <- v1): selects the directed edge from node v1 to node v2.
- v1 ? v2: selects any edges connecting nodes v1 and v2.

These operators can be applied to sets of nodes too. So, for instance, if you want to get all the directed edges from nodes v3, v4 or v5 to any of the graph's nodes, you could get them by doing the following (recall that the nodes attribute from the main graph (g) corresponds to the set of all the graph's nodes):

```python
>>> set([v3, v4, v5]) -> g.nodes
set([e4, e7, e9, e10])
```

Now let's say you want to update an attribute of these edges. For example, to set the weight of these edges to 2.5, we could assign the resulting set of edges to a new variable and modify the attribute as follows:

```python
>>> our_edges = set([v3, v4, v5]) -> g.nodes
>>> our_edges.weight = 2.5
```python

Or, we could simply do the following:

```python
>>> (set([v3, v4, v5]) -> g.nodes).weight = 2.5
```