---
title: Expose Geometric Transformation
type: docs
weight: 80
url: /java/expose-geometric-transformation/
description: Aspose.3D for Java allows exposing geometric transformation of a 3D scene. You can evaluate the global transformation using EvaluateGlobalTransform method.
---

## **Expose Geometric Transformation**
Aspose.3D for Java allows exposing geometric transformation of a 3D scene. You can evaluate the global transformation using `evaluateGlobalTransform` method. The following code snippet shows how to expose the geometric transformation.

{{< highlight "java" >}}
// Initialize node
Node n = new Node();
// Get geometric translation
n.getTransform().setGeometricTranslation(new Vector3(10, 0, 0));
// The first evaluation outputs the transform matrix that includes the geometric translation
// while the second one does not.
System.out.println(n.evaluateGlobalTransform(true));
System.out.println(n.evaluateGlobalTransform(false));
{{< /highlight >}}

For a node with only a geometric translation of (10, 0, 0), this code example outputs a matrix that translates by 10 when the geometric transformation is included, and an identity matrix when it is not.
