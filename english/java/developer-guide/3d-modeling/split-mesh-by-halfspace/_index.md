---
title: "How to Split Mesh by HalfSpace in Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Learn how to split 3D meshes using HalfSpace planes in Aspose.3D"
url: /java/split-mesh-by-halfspace/
weight: 10
---

# Splitting Meshes by HalfSpace in Aspose.3D

This tutorial demonstrates how to use Aspose.3D to perform mesh splitting operations using HalfSpace planes. This technique is useful for extracting specific portions of a 3D model based on spatial criteria.

## Understanding HalfSpace Operations

A HalfSpace represents an infinite space divided by a plane. When combined with Aspose.3D's boolean operations, it allows you to extract specific portions of a mesh that exist on one side of the defined plane.

### Key Concepts:
- **HalfSpace**: Represents an infinite space divided by a plane, defined by its `normal` and a `position` on the plane
- **Boolean Operations**: Used to extract mesh portions relative to the HalfSpace
- **Positive Side**: The portion of space where the plane normal points to

{{% alert color="primary" %}}

Boolean operations are a licensed feature — without a valid license the operation throws `TrialException`. See [Licensing](https://docs.aspose.com/3d/java/licensing/).

{{% /alert %}}

## Code Example: Splitting a Mesh with HalfSpace

The following code demonstrates how to create a simple box mesh and split it using a HalfSpace plane:

{{< highlight "java" >}}
Scene scene = new Scene();

// Create a box mesh
Mesh boxMesh = new Box(2, 2, 2).toMesh();
Node boxNode = scene.getRootNode().createChildNode("Box", boxMesh);

// Create a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
HalfSpace halfSpace = new HalfSpace();
halfSpace.setNormal(new Vector3(0, 0, 1));
halfSpace.setPosition(new Vector3(0, 0, 0.5));

// Cut the box with the half space, this keeps the part of the box
// on the positive side of the plane - the part above z = 0.5
BooleanOperator op = new BooleanOperator();
op.setOperator(BooleanOperation.SUB);
op.setFirst(BooleanOperand.of(boxNode));
op.setSecond(BooleanOperand.of(halfSpace));
Mesh splitResult = op.toMesh();

// Add the result to the scene and save
scene.getRootNode().createChildNode("SplitResult", splitResult);
scene.save("halfspace_split_result.obj", FileFormat.WAVEFRONTOBJ);

System.out.println("Mesh split using HalfSpace completed successfully.");
{{< /highlight >}}

### Defining the Cutting Plane
- The plane normal, `(0, 0, 1)` points to +Z
- The position is a point on the plane, so the plane is `z = 0.5`
- The positive side of the plane is where `z > 0.5`

### Performing the Operation
- The `SUB` operation with a `HalfSpace` operand returns the portion of the mesh on the positive side of the plane
- Only the kept fragment is returned as a new mesh, the original mesh is not modified

### Saving the Result
- Supported formats include OBJ, STL, FBX, glTF, and more

## Advanced Usage

### Getting the Other Side of the Cut

Flip the plane normal to keep the part below `z = 0.5` instead:

{{< highlight "java" >}}
halfSpace.setNormal(new Vector3(0, 0, -1));
{{< /highlight >}}

### Adjusting the Cutting Plane

A different orientation — an angled cut at 45 degrees in the XZ plane:

{{< highlight "java" >}}
halfSpace.setNormal(new Vector3(0.7071, 0, 0.7071));
halfSpace.setPosition(new Vector3(0, 0, 1));
{{< /highlight >}}

This implementation demonstrates the core functionality of Aspose.3D's mesh splitting capabilities using HalfSpace planes, allowing for precise extraction of 3D geometry based on spatial criteria.
