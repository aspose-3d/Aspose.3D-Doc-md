---
title: Boolean Operations on Meshes
type: docs
weight: 20
url: /nodejs-java/boolean-operations-on-meshes/
description: Aspose.3D for Node.js via Java can perform boolean operations on meshes — union, intersection and subtraction — and cut meshes with half spaces.
---

{{% alert color="primary" %}}

This feature is supported by version 25.3 or greater.

{{% /alert %}}
# **Boolean Operations on Meshes**
Aspose.3D for Node.js via Java lets you apply boolean operations on meshes through the `BooleanOperator` class. The supported operation kinds are defined by the `BooleanOperation` enum:

- `ADD` — union of two meshes
- `INTERSECT` — the shared volume of two meshes
- `SUB` — the first mesh minus the second mesh

Each operand of a boolean operation can be an instance of `Node`, any entity that implements `IMeshConvertible` (like `Mesh`), or a `HalfSpace`. For two plain meshes the `Mesh.doBoolean()` static method applies the operation directly, accepting a transformation matrix for each operand.

{{% alert color="primary" %}}

Boolean operations require manifold meshes. You can check a mesh with the `Mesh.isManifold()` method before applying an operation, see [validate and optimize meshes](/3d/nodejs-java/validate-and-optimize-meshes/).

{{% /alert %}}
# **Union of Two Overlapping Meshes**
This code example calculates the union of two overlapping box meshes:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

// Create two overlapping box meshes
var a = new aspose.threed.Box(1, 1, 1).toMesh();
var b = new aspose.threed.Box(1, 1, 1).toMesh();
// Translate the second box by (0.25, 0, 0) so the two boxes overlap
var transform = new aspose.threed.Matrix4(
    1, 0, 0, 0,
    0, 1, 0, 0,
    0, 0, 1, 0,
    0.25, 0, 0, 1);
// Union of the two boxes
var union = aspose.threed.Mesh.doBoolean(aspose.threed.BooleanOperation.ADD, a, transform, b, null);
console.log("The union mesh has " + union.getPolygonCount() + " polygons");
{{< /highlight >}}
# **Cut a Mesh with a Half Space**
A `HalfSpace` represents an infinite space divided by a plane, defined by its normal and a position on the plane. Cutting a mesh with a half space keeps the portion of the mesh on the positive side of the plane — the side the normal points to. Use the `BooleanOperation.SUB` operation with a `HalfSpace` operand:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

// Create a scene with a box mesh
var scene = new aspose.threed.Scene();
var boxNode = scene.getRootNode().createChildNode("box", new aspose.threed.Box(2, 2, 2).toMesh());
// Define a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
var halfSpace = new aspose.threed.HalfSpace();
halfSpace.setNormal(new aspose.threed.Vector3(0, 0, 1));
halfSpace.setPosition(new aspose.threed.Vector3(0, 0, 0.5));
// Cut the box, this keeps the part of the box above z = 0.5
var op = new aspose.threed.BooleanOperator();
op.setOperator(aspose.threed.BooleanOperation.SUB);
op.setFirst(aspose.threed.BooleanOperand.of(boxNode));
op.setSecond(aspose.threed.BooleanOperand.of(halfSpace));
var cut = op.toMesh();
console.log("The cut mesh has " + cut.getPolygonCount() + " polygons");
{{< /highlight >}}
