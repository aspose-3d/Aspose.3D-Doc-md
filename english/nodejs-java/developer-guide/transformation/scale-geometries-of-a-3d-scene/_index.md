---
title: Scale geometries of a 3D Scene
type: docs
weight: 70
url: /nodejs-java/scale-geometries-of-a-3d-scene/
description: Developers can scale only geometries of a 3D node or all nodes of 3D Scene. In order to achieve this, developers can call multiple Scale members of the PolygonModifier class instance.
---

## **Scale geometries of a single 3D node or all nodes of 3D Scene**
Developers can scale only geometries of a 3D node or all nodes of 3D Scene. In order to achieve this, developers can call multiple `scale` members of the `PolygonModifier` class. This is the code example to scale all nodes or single node:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

// Load a scene, for example from huge-scene.obj
var scene = aspose.threed.Scene.fromFile("huge-scene.obj");

// Scale the geometries of a single node
aspose.threed.PolygonModifier.scale(scene.getRootNode().getChildNodes().get(0), new aspose.threed.Vector3(0.01, 0.01, 0.01));

// Scale the geometries of all nodes
aspose.threed.PolygonModifier.scale(scene, new aspose.threed.Vector3(0.01, 0.01, 0.01));

// Save the scaled scene to another file
scene.save("scaled-scene.obj", aspose.threed.FileFormat.WAVEFRONTOBJ);
{{< /highlight >}}
