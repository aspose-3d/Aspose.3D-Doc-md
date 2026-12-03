---
title: Create 3D Mesh and Scene
type: docs
weight: 40
url: /java/create-3d-mesh-and-scene/
description: A Mesh is defined by a set of control points and the many n-sided polygons as needed. This article explains how to define a Mesh.
---

## **Create a 3D Cube Mesh**
A `Mesh` is defined by a set of control points and the many n-sided polygons as needed. This article explains how to define a `Mesh`.

In order to create a `Mesh` surface, we need to define control points and polygons as follows:

- [Define the Control Points](/3d/java/create-3d-mesh-and-scene/)
- [Create Polygons](/3d/java/create-3d-mesh-and-scene/)

Here's an example to attach a Phong material to the cube node:
### **Define the Control Points**
A mesh is composed by a set of control points in space, and polygons to describe the mesh surface, to create a mesh, we need to define the control points:

{{% alert color="primary" %}}

The control points of all geometries in Aspose.3D use homogeneous coordinate, so it's `Vector4` instead of `Vector3` in the example code.

{{% /alert %}}

**Example:**

{{< highlight "java" >}}
// Initialize control points
List<Vector4> controlPoints = new ArrayList<>();
controlPoints.add(new Vector4(-5.0, 0.0, 5.0, 1.0));
controlPoints.add(new Vector4(5.0, 0.0, 5.0, 1.0));
controlPoints.add(new Vector4(5.0, 10.0, 5.0, 1.0));
controlPoints.add(new Vector4(-5.0, 10.0, 5.0, 1.0));
controlPoints.add(new Vector4(-5.0, 0.0, -5.0, 1.0));
controlPoints.add(new Vector4(5.0, 0.0, -5.0, 1.0));
controlPoints.add(new Vector4(5.0, 10.0, -5.0, 1.0));
controlPoints.add(new Vector4(-5.0, 10.0, -5.0, 1.0));
{{< /highlight >}}

### **Create Polygons**
The control points are not renderable, to make the cube visible, we need to define polygons in each side:

{{< highlight "java" >}}
// Initialize mesh object
Mesh mesh = new Mesh();
// Add control points to the mesh
mesh.getControlPoints().addAll(controlPoints);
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
### **Create a Cube Node and Attach a Material**
A node is invisible, but the geometry attached to the node can be rendered.

{{< highlight "java" >}}
// Initialize scene object
Scene scene = new Scene();
// Initialize Node class object and add the mesh geometry
Node cubeNode = scene.getRootNode().createChildNode("cube", mesh);
// Initialize PhongMaterial class object
PhongMaterial mat = new PhongMaterial();
// Set diffuse color of material, RGB components in the 0..1 range
mat.setDiffuseColor(new Vector3(1.0, 0.549, 0.039));
// Set material to cube node
cubeNode.setMaterial(mat);
// Save 3D scene in the supported file formats
scene.save("CubeScene.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

{{% alert color="primary" %}}

NOTE: The entities attached to the root node are usually ignored in CAD/CAM softwares, so we need to create a new node to render the geometry.

{{% /alert %}}
## **How to Triangulate a Mesh**
Triangulate mesh is useful for game industry because the triangular is the only supported primitive that GPU hardware supports (non-triangular data are triangulated in driver-level, which is inefficient in real-time rendering)

{{% alert color="primary" %}}

In this version we only triangulated the polygons since it's required by 3ds file exporting, normals/uvs and other vertex elements are lost during this procedure, we can implement this in the future.

{{% /alert %}}

In this example, we triangulate all meshes of a scene loaded from an FBX file and save it in FBX format.

{{< highlight "java" >}}
// Initialize scene object
Scene scene = Scene.fromFile("document.fbx");
scene.getRootNode().accept(new NodeVisitor() {
    @Override
    public boolean call(Node node) {
        if (node.getEntity() instanceof Mesh) {
            // Triangulate the mesh and replace the old mesh
            Mesh newMesh = PolygonModifier.triangulate((Mesh) node.getEntity());
            node.setEntity(newMesh);
        }
        return true;
    }
});
scene.save("document.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}
