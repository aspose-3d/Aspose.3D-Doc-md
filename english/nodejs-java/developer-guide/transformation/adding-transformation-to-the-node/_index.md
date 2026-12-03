---
title: Adding Transformation to the Node
type: docs
weight: 30
url: /nodejs-java/adding-transformation-to-the-node/
description: TSR (Translation/Scaling/Rotation) are most commonly used in 3D scenario, we provided a class Transform to access these in Aspose.3D.
---

{{% alert color="primary" %}}

Aspose.3D offers to rotate objects in 3D space. There are three ways to define object's rotation in 3D space, Euler angles, Quaternion and Custom Matrix, all of them are supported by the `Transform` class.

{{% /alert %}}

TSR (Translation/Scaling/Rotation) are most commonly used in 3D scenario, we provided a class `Transform` to access these in Aspose.3D. Affine transformations include:

- Translation
- Scaling
- Rotation
- Shear mapping
- Squeeze mapping

## **Rotate by Quaternion**
{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

// Initialize scene object
var scene = new aspose.threed.Scene();

// Create a cube node under the scene root
var cubeNode = scene.getRootNode().createChildNode("cube");

// Point node to a Box mesh geometry
cubeNode.setEntity(new aspose.threed.Box().toMesh());
// Set rotation
cubeNode.getTransform().setRotation(aspose.threed.Quaternion.fromRotation(new aspose.threed.Vector3(0, 1, 0), new aspose.threed.Vector3(0.3, 0.5, 0.1)));
// Set translation
cubeNode.getTransform().setTranslation(new aspose.threed.Vector3(0, 0, 20));

// Save 3D scene in the supported file formats
scene.save("TransformationToNode.fbx");
{{< /highlight >}}
## **Rotate by Euler Angles**
{{< highlight "java" >}}
// Initialize scene object
var scene = new aspose.threed.Scene();

// Create a cube node under the scene root
var cubeNode = scene.getRootNode().createChildNode("cube");

// Point node to a Box mesh geometry
cubeNode.setEntity(new aspose.threed.Box().toMesh());
// Euler angles
cubeNode.getTransform().setEulerAngles(new aspose.threed.Vector3(0.3, 0.1, -0.5));
// Set translation
cubeNode.getTransform().setTranslation(new aspose.threed.Vector3(0, 0, 20));

// Save 3D scene in the supported file formats
scene.save("TransformationToNode.fbx");
{{< /highlight >}}
## **Custom Transformation Matrix**
We can also use Matrix directly:

{{< highlight "java" >}}
// Initialize scene object
var scene = new aspose.threed.Scene();

// Create a cube node under the scene root
var cubeNode = scene.getRootNode().createChildNode("cube");

// Point node to a Box mesh geometry
cubeNode.setEntity(new aspose.threed.Box().toMesh());
// Set custom translation matrix
cubeNode.getTransform().setTransformMatrix(new aspose.threed.Matrix4(
        1, -0.3, 0, 0,
        0.4, 1, 0.3, 0,
        0, 0, 1, 0,
        0, 20, 0, 1
));

// Save 3D scene in the supported file formats
scene.save("TransformationToNode.fbx");
{{< /highlight >}}
