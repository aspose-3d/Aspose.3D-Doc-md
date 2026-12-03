---
title: Create 3D Mesh and Scene
type: docs
weight: 10
url: /nodejs-java/create-3d-mesh-and-scene/
description: A Mesh is defined by a set of control points and the many n-sided polygons as needed. This article explains how to define a Mesh.
---

## **Create a 3D Cube Mesh**
A `Mesh` is defined by a set of control points and the many n-sided polygons as needed. This article explains how to define a `Mesh`.

In order to create a `Mesh` surface, we need to define control points and polygons as follows:

- [Define the Control Points](/3d/nodejs-java/create-3d-mesh-and-scene/)
- [Create Polygons](/3d/nodejs-java/create-3d-mesh-and-scene/)

Here's an example to attach a Phong material to the cube node:
### **Define the Control Points**
A mesh is composed by a set of control points in space, and polygons to describe the mesh surface, to create a mesh, we need to define the control points:

{{% alert color="primary" %}}

The control points of all geometries in Aspose.3D use homogeneous coordinate, so it's `Vector4` instead of Vector3 in the example code.

{{% /alert %}}

**Example:**

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

// Initialize control points
var controlPoints = [
    new aspose.threed.Vector4(-5.0, 0.0, 5.0, 1.0),
    new aspose.threed.Vector4(5.0, 0.0, 5.0, 1.0),
    new aspose.threed.Vector4(5.0, 10.0, 5.0, 1.0),
    new aspose.threed.Vector4(-5.0, 10.0, 5.0, 1.0),
    new aspose.threed.Vector4(-5.0, 0.0, -5.0, 1.0),
    new aspose.threed.Vector4(5.0, 0.0, -5.0, 1.0),
    new aspose.threed.Vector4(5.0, 10.0, -5.0, 1.0),
    new aspose.threed.Vector4(-5.0, 10.0, -5.0, 1.0)
];
{{< /highlight >}}

### **Create Polygons**
The control points are not renderable, to make the cube visible, we need to define polygons in each side:

{{< highlight "java" >}}
// Initialize mesh object
var mesh = new aspose.threed.Mesh();
// Add control points to the mesh
for (var i = 0; i < controlPoints.length; i++) {
    mesh.getControlPoints().add(controlPoints[i]);
}
// Create polygons to mesh
// Front face (Z+)
mesh.createPolygon(0, 1, 2, 3);
// Right side (X+)
mesh.createPolygon(1, 5, 6, 2);
// Back face (Z-)
mesh.createPolygon(5, 4, 7, 6);
// Left side (X-)
mesh.createPolygon(4, 0, 3, 7);
// Bottom face (Y-)
mesh.createPolygon(0, 4, 5, 1);
// Top face (Y+)
mesh.createPolygon(3, 2, 6, 7);
{{< /highlight >}}

Now it's finished, to make the mesh visible, we need to prepare a node for it.
## **Create a 3D Cube Scene**
This topic demonstrates how to add Mesh geometry to the 3D scene. The example code places a cube and save 3D scene in the supported file formats.
### **Create a Cube Node**
A node is invisible, but the geometry attached to the node can be rendered.

{{< highlight "java" >}}
// Initialize scene object
var scene = new aspose.threed.Scene();
// Initialize Node class object and add the mesh geometry
var cubeNode = scene.getRootNode().createChildNode("cube", mesh);
{{< /highlight >}}

### **Attach the Material to the Node**
A mesh alone is not enough for visual details, we can also attach a material to the node:

{{< highlight "java" >}}
// Initialize PhongMaterial class object
var mat = new aspose.threed.PhongMaterial();
// Set diffuse color of material, RGB components in the 0..1 range
mat.setDiffuseColor(new aspose.threed.Vector3(1.0, 0.549, 0.039));
// Set material to cube node
cubeNode.setMaterial(mat);
// Save 3D scene in the supported file formats
scene.save("cube.fbx", aspose.threed.FileFormat.FBX7400ASCII);
{{< /highlight >}}
