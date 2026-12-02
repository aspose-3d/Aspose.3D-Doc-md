---
title: Add Node hierarchy and Share Geometric data of Mesh among Multiple Nodes of 3D Scene
type: docs
weight: 40
url: /java/add-node-hierarchy-and-share-geometric-data-of-mesh-among-multiple-nodes-of-3d-scene/
description: Aspose.3D for Java offers to build a Node hierarchy. The Node is basic building block of a scene. A hierarchy of nodes defines the logical structure of a scene, and provide visible content by attaching geometries, lights, and cameras to nodes.
---

## **Add Node Hierarchy in 3D Scene Document**
Aspose.3D for Java offers to build a Node hierarchy. The Node is basic building block of a scene. A hierarchy of nodes defines the logical structure of a scene, and provide visible content by attaching geometries, lights, and cameras to nodes.

In Aspose.3D, each `Node` instance can have multiple child nodes, in this example, we created a node with two cube nodes, if we rotate the root node, all child nodes are also get affected:

{{< highlight "java" >}}
// Initialize scene object
Scene scene = new Scene();

// Get a child node object
Node top = scene.getRootNode().createChildNode();
// Each cube node has their own translation
Node cube1 = top.createChildNode("cube1");
// Point the node to a Box mesh geometry
cube1.setEntity(new Box().toMesh());
// Set first cube translation
cube1.getTransform().setTranslation(new Vector3(-10, 0, 0));
Node cube2 = top.createChildNode("cube2");
// Point node to the same mesh instance
cube2.setEntity(cube1.getEntity());
// Set second cube translation
cube2.getTransform().setTranslation(new Vector3(10, 0, 0));

// The rotated top node will affect all child nodes
top.getTransform().setRotation(Quaternion.fromEulerAngle(Math.PI, 4, 0));

// Save 3D scene in the supported file formats
scene.save("NodeHierarchy.fbx");
{{< /highlight >}}
## **Share Mesh's Geometry Data between Multiple Nodes**
To diminish memory necessities, a single instance of [`Mesh`](https://reference.aspose.com/3d/java/aspose.threed.entities/Mesh) class can be bound to various instances of [`Node`](https://reference.aspose.com/3d/java/aspose.threed/Node) class. Envision that you require a system where all 3D cubes seemed to be indistinguishable, however you required numerous a large number of them. You could spare memory by making one Mesh object when the system begins up. At that point, each time you required another shape, you make another Node object, then point that node to the one Mesh. This is called instancing. Aspose.3D APIs allow to do instancing.
### **Instancing example**
In the RTS (Real-time strategy) games like, we can always see multiple NPCs (Non-Player Character) with same 3D model, maybe in different colors, rendering engine usually share same mesh geometry data across different NPCs, this technique is called Instancing.

Demonstration of the example code:

{{< highlight "java" >}}
// Initialize scene object
Scene scene = new Scene();

// Define color vectors
Vector3[] colors = new Vector3[]{
    new Vector3(1, 0, 0),
    new Vector3(0, 1, 0),
    new Vector3(0, 0, 1)
};

// One Box mesh instance shared by all nodes
Mesh mesh = new Box().toMesh();

int idx = 0;
for (Vector3 color : colors) {
    // Initialize cube node object
    Node cube = new Node("cube");
    cube.setEntity(mesh);
    LambertMaterial mat = new LambertMaterial();
    // Set color
    mat.setDiffuseColor(color);
    // Set material
    cube.setMaterial(mat);
    // Set translation
    cube.getTransform().setTranslation(new Vector3(idx * 20.0, 0, 0));
    // Add cube node
    scene.getRootNode().getChildNodes().add(cube);
    idx++;
}

// Save 3D scene in the supported file formats
scene.save("instancing.fbx");
{{< /highlight >}}
