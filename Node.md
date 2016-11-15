![](https://s14.postimg.org/44ubfc941/nodes_header.png)

# Nodes

A node is an instance in your project. For example, 3D & 2D instances, lights and cameras are all nodes.

![](https://camo.githubusercontent.com/6e113aaa50e433b3db2cb9c50691edf00b57cf44/68747470733a2f2f61746f6d696377696b692e75732f6c69622f6578652f66657463682e7068703f773d3132383026683d37363726746f6b3d376136643736266d656469613d77696b693a6e6f6465732e706e67)

> Just as all other 3D models and/or 2D sprites in your scene, these crates and the pallet are nodes. In the Inspector, the first component seen is the “Node” component which contains the name, position/rotation/scale values and prefab options for the selected node.

---

### Creating new nodes

<img src="https://atomicwiki.us/lib/exe/fetch.php?w=227&h=110&tok=ddce66&media=wiki:node_selection.png" align="left"/>**In the Atomic Editor**<br/>
In the Hierarchy, click on the “Create” button and click “Node”. An empty node will appear in your scene. To add a 3D mesh to this node, add the StaticModel component to this node as well.
<br/><br/>

**With scripting**<br/>
JavaScript:<br/>
```
var newNode = Atomic.game.scene.createChild("nodeName");
```

C#:<br/>
```
var newNode = Scene.CreateChild("nodeName");
```
