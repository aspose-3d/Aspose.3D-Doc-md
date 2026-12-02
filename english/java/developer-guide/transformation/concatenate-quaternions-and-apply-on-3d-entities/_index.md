---
title: Concatenate Quaternions and apply on 3D entities
type: docs
weight: 50
url: /java/concatenate-quaternions-and-apply-on-3d-entities/
description: Aspose.3D for Java allows developers to combine two rotation transformation into one represented in a quaternion.
---

{{% alert color="primary" %}}

[Aspose.3D for Java](https://www.aspose.com/products/3d) allows developers to combine two rotation transformation into one represented in a quaternion.

{{% /alert %}}
## **Concatenate Quaternions**
Quaternions are used to represent an orientation in 3D space. The `concat` method exposed by the [`Quaternion`](https://reference.aspose.com/3d/java/aspose.threed.utilities/Quaternion) class can be used to combine two quaternions. In this code example, we combine two quaternions and get a third resulting quaternion, and then apply these three quaternions to three cylinders.
### **Programming Sample**
This code example combine two quaternions and apply them to different cylinders.

{{< highlight "java" >}}
Scene scene = new Scene();

Quaternion q1 = Quaternion.fromEulerAngle(Math.PI * 0.5, 0, 0);
Quaternion q2 = Quaternion.fromAngleAxis(-Math.PI * 0.5, new Vector3(1, 0, 0));
// Concatenate q1 and q2. q1 and q2 rotate along the x-axis with the same angle but different direction,
// so the concatenated result is the identity quaternion.
Quaternion q3 = q1.concat(q2);

// Create 3 cylinders to represent each quaternion
Node cylinder = scene.getRootNode().createChildNode("cylinder-q1", new Cylinder(0.1, 1.0, 2.0, 24, 1, false));
cylinder.getTransform().setRotation(q1);
cylinder.getTransform().setTranslation(new Vector3(-5, 2, 0));

cylinder = scene.getRootNode().createChildNode("cylinder-q2", new Cylinder(0.1, 1.0, 2.0, 24, 1, false));
cylinder.getTransform().setRotation(q2);
cylinder.getTransform().setTranslation(new Vector3(0, 2, 0));

cylinder = scene.getRootNode().createChildNode("cylinder-q3", new Cylinder(0.1, 1.0, 2.0, 24, 1, false));
cylinder.getTransform().setRotation(q3);
cylinder.getTransform().setTranslation(new Vector3(5, 2, 0));
// Save to file
scene.save("test_out.fbx");
{{< /highlight >}}
