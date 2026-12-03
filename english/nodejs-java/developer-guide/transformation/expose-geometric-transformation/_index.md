---
title: Expose Geometric Transformation
type: docs
weight: 80
url: /nodejs-java/expose-geometric-transformation/
description: Aspose.3D allows exposing geometric transformation of a 3D scene. You can evaluate the global transformation using EvaluateGlobalTransform method.
---

## **Expose Geometric Transformation**
Aspose.3D allows exposing geometric transformation of a 3D scene. You can evaluate the global transformation using `evaluateGlobalTransform` method. The following code snippet shows how to expose the geometric transformation.

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

var scene = new aspose.threed.Scene();

// Create a node under the scene root
var n = scene.getRootNode().createChildNode("n");
// Get geometric translation
n.getTransform().setGeometricTranslation(new aspose.threed.Vector3(10, 0, 0));
// The first evaluation outputs the transform matrix that includes the geometric translation
// while the second one does not.
console.log(n.evaluateGlobalTransform(true).toString());
console.log(n.evaluateGlobalTransform(false).toString());
{{< /highlight >}}

For a node with only a geometric translation of (10, 0, 0), this code example outputs a matrix that translates by 10 when the geometric transformation is included, and an identity matrix when it is not.
