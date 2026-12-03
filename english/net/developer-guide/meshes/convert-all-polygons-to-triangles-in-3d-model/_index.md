---
title: Convert all Polygons to Triangles in 3D Model
type: docs
weight: 50
url: /net/convert-all-polygons-to-triangles-in-3d-model/
description: Using Aspose.3D for .NET API, developers can convert all polygons to triangles in any supported 3D file.
---

## **Convert All Polygons to Triangles**

The `Triangulate` method of the `PolygonModifier` class converts an n-sided polygon mesh into a triangle mesh. Triangulation is useful for real-time graphics because the triangle is the only primitive GPUs rasterize natively — non-triangular data gets triangulated again in the driver, which is inefficient at render time.

Triangulate each mesh of the scene and replace the node's entity with the triangulated copy:

{{< highlight "csharp" >}}
// Load an existing 3D file
Scene scene = Scene.FromFile("document.fbx");
// Triangulate all meshes of the scene
scene.RootNode.Accept(node =>
{
    Mesh mesh = node.GetEntity<Mesh>();
    if (mesh != null)
    {
        // Triangulate the mesh
        Mesh newMesh = PolygonModifier.Triangulate(mesh);
        // Replace the old mesh
        node.Entity = newMesh;
    }
    return true;
});
// Save 3D scene
scene.Save("triangulated_out.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

{{% alert color="primary" %}}

Triangulation rewrites the polygon index data — normals/UVs and other per-vertex elements are dropped by the procedure, so triangulate before you generate them (see [Generate Normal Data](/3d/net/generate-normal-data-for-all-meshes-in-a-3d-file/)).

{{% /alert %}}
