![](https://s14.postimg.org/44ubfc941/nodes_header.png)

# Nodes

A node is an instance in your project. For example, 3D & 2D instances, lights and cameras are all nodes.
Detailed information about nodes can be found at the [Urho3D wiki](https://github.com/urho3d/Urho3D/wiki/First-Project#basic-functionality-the-node-model).

![](https://s15.postimg.org/5wbr631az/nodes.png)

> Just as all other 3D models and/or 2D sprites in your scene, these crates and the pallet are nodes. In the Inspector, the first component seen is the “Node” component which contains the name, position/rotation/scale values and prefab options for the selected node.

---

### Creating new nodes

<img src="https://s22.postimg.org/4j62nz9bl/create_New_Node.png" align="left"/>**In the Atomic Editor**<br/>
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
