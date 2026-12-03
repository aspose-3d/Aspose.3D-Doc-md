---
title: Build Tangent and Binormal Data for all Meshes in 3D Model
type: docs
weight: 30
url: /nodejs-java/build-tangent-and-binormal-data-for-all-meshes-in-3d-model/
description: Using Aspose.3D API, developers can build tangent and binormal data for all meshes in any supported 3D file.
---

## **Build Tangent and Binormal data for Mesh**

The `buildTangentBinormal` methods of the `PolygonModifier` class build tangent and binormal data — one overload takes the `Scene` class object as a parameter and another one takes a `Mesh` class object as shown in this code example:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

// Load an existing 3D file
var scene = aspose.threed.Scene.fromFile("document.fbx");
// Build tangent and binormal data for all meshes of the scene
aspose.threed.PolygonModifier.buildTangentBinormal(scene);
// Save 3D scene
scene.save("BuildTangentAndBinormalData_out.fbx", aspose.threed.FileFormat.FBX7400ASCII);
{{< /highlight >}}
