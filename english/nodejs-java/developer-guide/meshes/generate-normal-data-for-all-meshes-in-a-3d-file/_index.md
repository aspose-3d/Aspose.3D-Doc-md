---
title: Generate Normal Data for All Meshes in a 3D File
type: docs
weight: 17
url: /nodejs-java/generate-normal-data-for-all-meshes-in-a-3d-file/
description: Using Aspose.3D, developers can generate normal data for all meshes in any 3D model (without the normal data).
---

## **Generate Normal Data for All Meshes in a 3DS File**

The `generateNormal` method exposed by the `PolygonModifier` class can be used to generate normal data for a mesh. If a `VertexElementSmoothingGroup` element is defined in the mesh, the generated normal data will get smoothed by it.

This code example loads a 3DS file — the 3DS format stores no normal data — visits all nodes recursively and creates normal data for all meshes:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

// Load a 3ds file, 3ds file doesn't have normal data, but it has smoothing group
var s = aspose.threed.Scene.fromFile("camera.3ds");

// Visit all nodes and create normal data for all meshes
function visit(node, callback) {
    callback(node);
    for (var i = 0; i < node.getChildNodes().size(); i++) {
        visit(node.getChildNodes().get(i), callback);
    }
}

visit(s.getRootNode(), function (n) {
    var entity = n.getEntity();
    if (entity && entity.getClass().getName() === "com.aspose.threed.Mesh") {
        var normals = aspose.threed.PolygonModifier.generateNormal(entity);
        entity.getVertexElements().add(normals);
    }
});

// Save the scene, the generated normal data is now part of the meshes
s.save("camera-with-normals.fbx", aspose.threed.FileFormat.FBX7400ASCII);
{{< /highlight >}}
