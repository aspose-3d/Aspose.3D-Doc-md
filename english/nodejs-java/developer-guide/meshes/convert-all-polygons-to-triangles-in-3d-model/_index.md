---
title: Convert all Polygons to Triangles in 3D Model
type: docs
weight: 50
url: /nodejs-java/convert-all-polygons-to-triangles-in-3d-model/
description: Using Aspose.3D API, developers can convert all polygons to triangles in any supported 3D file.
---

## **Convert All Polygons to Triangles**

The `triangulate` method of the `PolygonModifier` class converts an n-sided polygon mesh into a triangle mesh. Triangulation is useful for real-time graphics because the triangle is the only primitive GPUs rasterize natively — non-triangular data gets triangulated again in the driver, which is inefficient at render time.

Triangulate each mesh of the scene and replace the node's entity with the triangulated copy:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

// Load an existing 3D file
var scene = aspose.threed.Scene.fromFile("document.fbx");

// Visit all nodes and triangulate their meshes
function visit(node, callback) {
    callback(node);
    for (var i = 0; i < node.getChildNodes().size(); i++) {
        visit(node.getChildNodes().get(i), callback);
    }
}

visit(scene.getRootNode(), function (n) {
    var entity = n.getEntity();
    if (entity && entity.getClass().getName() === "com.aspose.threed.Mesh") {
        // Triangulate the mesh and replace the old mesh
        n.setEntity(aspose.threed.PolygonModifier.triangulate(entity));
    }
});

// Save 3D scene
scene.save("triangulated_out.fbx", aspose.threed.FileFormat.FBX7400ASCII);
{{< /highlight >}}

{{% alert color="primary" %}}

Triangulation rewrites the polygon index data — normals/UVs and other per-vertex elements are dropped by the procedure, so triangulate before you generate them (see [Generate Normal Data](/3d/nodejs-java/generate-normal-data-for-all-meshes-in-a-3d-file/)).

{{% /alert %}}
