---
title: Concatenate Quaternions and apply on 3D entities
type: docs
weight: 50
url: /nodejs-java/concatenate-quaternions-and-apply-on-3d-entities/
description: Aspose.3D allows developers to combine two rotation transformation into one represented in a quaternion.
---

{{% alert color="primary" %}}

Aspose.3D allows developers to combine two rotation transformation into one represented in a quaternion.

{{% /alert %}}
## **Concatenate Quaternions**
Quaternions are used to represent an orientation in 3D space. The `concat` method exposed by the `Quaternion` class can be used to combine two quaternions. In this code example, we combine two quaternions and get a third resulting quaternion, and then apply these three quaternions to three cylinders.
### **Programming Sample**
This code example combine two quaternions and apply them to different cylinders.

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

var scene = new aspose.threed.Scene();

var q1 = aspose.threed.Quaternion.fromEulerAngle(Math.PI * 0.5, 0, 0);
var q2 = aspose.threed.Quaternion.fromAngleAxis(-Math.PI * 0.5, new aspose.threed.Vector3(1, 0, 0));
// Concatenate q1 and q2. q1 and q2 rotate along the x-axis with the same angle but different direction,
// so the concatenated result is the identity quaternion.
var q3 = q1.concat(q2);

// Create 3 cylinders to represent each quaternion
var cylinder = scene.getRootNode().createChildNode("cylinder-q1", new aspose.threed.Cylinder(0.1, 1.0, 2.0, 24, 1, false));
cylinder.getTransform().setRotation(q1);
cylinder.getTransform().setTranslation(new aspose.threed.Vector3(-5, 2, 0));

cylinder = scene.getRootNode().createChildNode("cylinder-q2", new aspose.threed.Cylinder(0.1, 1.0, 2.0, 24, 1, false));
cylinder.getTransform().setRotation(q2);
cylinder.getTransform().setTranslation(new aspose.threed.Vector3(0, 2, 0));

cylinder = scene.getRootNode().createChildNode("cylinder-q3", new aspose.threed.Cylinder(0.1, 1.0, 2.0, 24, 1, false));
cylinder.getTransform().setRotation(q3);
cylinder.getTransform().setTranslation(new aspose.threed.Vector3(5, 2, 0));
// Save to file
scene.save("test_out.fbx");
{{< /highlight >}}
