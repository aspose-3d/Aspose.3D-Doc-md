---
title: Simplify the creation of transformation matrix by the chain operations
type: docs
weight: 60
url: /nodejs-java/simplify-the-creation-of-transformation-matrix-by-the-chain-operations/
description: Aspose.3D API offers the TransformBuilder class which simplifies the creation of the transformation matrix by the chain operations.
---

{{% alert color="primary" %}}

Aspose.3D API offers the `TransformBuilder` class which simplifies the creation of the transformation matrix by the chain operations.

{{% /alert %}}

Suppose, there is a TransformBuilder instance **tb**, and chain operations:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

var tb = new aspose.threed.TransformBuilder(aspose.threed.ComposeOrder.PREPEND);
// Change the (x, y, z) into (x + 1, y, z)
tb.translate(1, 0, 0);
// Rotate along the Y axis with 180 deg will change the (x, y, z) into (-x, y, -z)
tb.rotateEulerDegree(0, 180, 0);
// Scale by 2 will change the (x, y, z) into (2x, 2y, 2z)
tb.scale(2);
// Change the (x, y, z) into (z, y, x)
tb.rearrange(aspose.threed.Axis.Z_AXIS, aspose.threed.Axis.Y_AXIS, aspose.threed.Axis.X_AXIS);
var m = tb.getMatrix();
{{< /highlight >}}

If the compose order of this instance is Prepend, the final matrix is calculated from the left to right, that means the final transformation matrix will do these tasks:

1. Change the (x, y, z) into (x + 1, y, z)
1. Rotate along the Y axis with 180deg will change the (x, y, z) into (-x, y, -z)
1. Scale by 2 will change the (x, y, z) into (2x, 2y, 2z)
1. Change the (x, y, z) into (z, y, x)

But if the compose order is Append, the order will be reversed like:

1. Change the (x, y, z) into (z, y, x)
1. Scale by 2 will change the (x, y, z) into (2x, 2y, 2z)
1. Rotate along the Y axis with 180deg will change the (x, y, z) into (-x, y, -z)
1. Change the (x, y, z) into (x + 1, y, z)

{{< highlight "java" >}}
// Use prepend order so the calculation is performed from left to right
var tb = new aspose.threed.TransformBuilder(aspose.threed.ComposeOrder.PREPEND);
tb.translate(1, 0, 0);
tb.rotateEulerDegree(0, 180, 0);
tb.scale(2);
tb.rearrange(aspose.threed.Axis.Z_AXIS, aspose.threed.Axis.Y_AXIS, aspose.threed.Axis.X_AXIS);
// The built matrix can be assigned to a node's transform directly
var scene = new aspose.threed.Scene();
var node = scene.getRootNode().createChildNode("n");
node.getTransform().setTransformMatrix(tb.getMatrix());
{{< /highlight >}}

{{% alert color="primary" %}}

The added methods in the `Matrix4` and `TransformBuilder` classes are the utilities for developers to model the scene by program, so they do not need to manually construct the transform matrix, this is usually used by expert developers.

Ordinal developers can use the `Transform` property of class `Node` to change the translation/scaling/rotation of an object.

Developers can also assign the matrix created by `TransformBuilder` to `Node.Transform`.

More information about transformation matrix can be found at Wikipedia [Transformation matrix](https://en.wikipedia.org/wiki/Transformation_matrix#Examples_in_3D_computer_graphics) and [Affine Transofrmation](https://en.wikipedia.org/wiki/Affine_transformation)

{{% /alert %}}
