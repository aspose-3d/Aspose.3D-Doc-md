---
title: "How to Split Mesh by HalfSpace in Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Learn how to split 3D meshes using HalfSpace planes in Aspose.3D"
url: /python-net/split-mesh-by-halfspace/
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

Boolean operations are a licensed feature — without a valid license the operation throws `TrialException`. See [Licensing](https://docs.aspose.com/3d/python-net/licensing/).

{{% /alert %}}

## Code Example: Splitting a Mesh with HalfSpace

The following code demonstrates how to create a simple box mesh and split it using a HalfSpace plane:

{{< highlight "python" >}}
from aspose.threed import License, Scene, FileFormat
from aspose.threed.entities import Box, HalfSpace, BooleanOperation, BooleanOperator, BooleanOperand
from aspose.threed.utilities import Vector3

scene = Scene()

# Create a box mesh
box_mesh = Box(2.0, 2.0, 2.0).to_mesh()
box_node = scene.root_node.create_child_node("Box", box_mesh)

# Create a half space whose plane passes through (0, 0, 0.5)
# and whose normal points to +Z
half_space = HalfSpace(Vector3(0.0, 0.0, 1.0), Vector3(0.0, 0.0, 0.5))

# Cut the box with the half space, this keeps the part of the box
# on the positive side of the plane - the part above z = 0.5
op = BooleanOperator()
op.operator = BooleanOperation.SUB
op.first = BooleanOperand.of(box_node)
op.second = BooleanOperand.of(half_space)
split_result = op.to_mesh()

# Add the result to the scene and save
scene.root_node.create_child_node("SplitResult", split_result)
scene.save("halfspace_split_result.obj", FileFormat.WAVEFRONT_OBJ)

print("Mesh split using HalfSpace completed successfully.")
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

{{< highlight "python" >}}
half_space.normal = Vector3(0.0, 0.0, -1.0)
{{< /highlight >}}

### Adjusting the Cutting Plane

A different orientation — an angled cut at 45 degrees in the XZ plane:

{{< highlight "python" >}}
half_space.normal = Vector3(0.7071, 0.0, 0.7071)
half_space.position = Vector3(0.0, 0.0, 1.0)
{{< /highlight >}}

This implementation demonstrates the core functionality of Aspose.3D's mesh splitting capabilities using HalfSpace planes, allowing for precise extraction of 3D geometry based on spatial criteria.
