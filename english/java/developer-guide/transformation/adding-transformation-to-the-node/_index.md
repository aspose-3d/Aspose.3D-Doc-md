---
title: Adding Transformation to the Node
type: docs
weight: 30
url: /java/adding-transformation-to-the-node/
description: TSR (Translation/Scaling/Rotation) are most commonly used in 3D scenario, we provided a class Transform to access these in Aspose.3D.
---

{{% alert color="primary" %}}

Aspose.3D for Java offers to rotate objects in 3D space. There are three ways to define object's rotation in 3D space, Euler angles, Quaternion and Custom Matrix, all of them are supported by the [`Transform`](https://reference.aspose.com/3d/java/aspose.threed/Transform) class.

{{% /alert %}}

TSR (Translation/Scaling/Rotation) are most commonly used in 3D scenario, we provided a class `Transform` to access these in Aspose.3D. Affine transformations include:

- Translation
- Scaling
- Rotation
- Shear mapping
- Squeeze mapping

## **Rotate by Quaternion**
{{< highlight "java" >}}
// Initialize scene object
Scene scene = new Scene();

// Initialize Node class object
Node cubeNode = new Node("cube");

// Point node to a Box mesh geometry
cubeNode.setEntity(new Box().toMesh());
// Set rotation
cubeNode.getTransform().setRotation(Quaternion.fromRotation(new Vector3(0, 1, 0), new Vector3(0.3, 0.5, 0.1)));
// Set translation
cubeNode.getTransform().setTranslation(new Vector3(0, 0, 20));
// Add cube to the scene
scene.getRootNode().getChildNodes().add(cubeNode);

// Save 3D scene in the supported file formats
scene.save("TransformationToNode.fbx");
{{< /highlight >}}
## **Rotate by Euler Angles**
{{< highlight "java" >}}
// Initialize scene object
Scene scene = new Scene();

// Initialize Node class object
Node cubeNode = new Node("cube");

// Point node to a Box mesh geometry
cubeNode.setEntity(new Box().toMesh());
// Euler angles
cubeNode.getTransform().setEulerAngles(new Vector3(0.3, 0.1, -0.5));
// Set translation
cubeNode.getTransform().setTranslation(new Vector3(0, 0, 20));
// Add cube to the scene
scene.getRootNode().getChildNodes().add(cubeNode);

// Save 3D scene in the supported file formats
scene.save("TransformationToNode.fbx");
{{< /highlight >}}
## **Custom Transformation Matrix**
We can also use Matrix directly:

{{< highlight "java" >}}
// Initialize scene object
Scene scene = new Scene();

// Initialize Node class object
Node cubeNode = new Node("cube");

// Point node to a Box mesh geometry
cubeNode.setEntity(new Box().toMesh());
// Set custom translation matrix
cubeNode.getTransform().setTransformMatrix(new Matrix4(
        1, -0.3, 0, 0,
        0.4, 1, 0.3, 0,
        0, 0, 1, 0,
        0, 20, 0, 1
));
// Add cube to the scene
scene.getRootNode().getChildNodes().add(cubeNode);

// Save 3D scene in the supported file formats
scene.save("TransformationToNode.fbx");
{{< /highlight >}}
