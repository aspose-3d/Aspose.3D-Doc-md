---
title: Convert all Polygons to Triangles in 3D Model
type: docs
weight: 10
url: /python-net/convert-all-polygons-to-triangles-in-3d-model/
description: Using Aspose.3D for Python via .NET API, developers can convert all polygons to triangles in any supported 3D file.
---

## **Convert All Polygons to Triangles**

The `triangulate` method of the `PolygonModifier` class converts an n-sided polygon mesh into a triangle mesh. Triangulation is useful for real-time graphics because the triangle is the only primitive GPUs rasterize natively — non-triangular data gets triangulated again in the driver, which is inefficient at render time.

Triangulate each mesh of the scene and replace the node's entity with the triangulated copy:

{{< highlight "python" >}}
from aspose.threed import FileFormat, Scene
from aspose.threed.entities import Mesh, PolygonModifier

#  Load an existing 3D file
scene = Scene.from_file("document.fbx")

#  Visit all nodes and triangulate their meshes
def visit(node, callback):
    callback(node)
    for child in node.child_nodes:
        visit(child, callback)

def triangulate(node):
    entity = node.entity
    if isinstance(entity, Mesh):
        #  Triangulate the mesh and replace the old mesh
        node.entity = PolygonModifier.triangulate(entity)

visit(scene.root_node, triangulate)

#  Save 3D scene
scene.save("triangulated_out.fbx", FileFormat.FBX7400ASCII)
{{< /highlight >}}

{{% alert color="primary" %}}

Triangulation rewrites the polygon index data — normals/UVs and other per-vertex elements are dropped by the procedure, so triangulate before you generate them (see [Generate Normal Data](/3d/python-net/generate-normal-data-for-all-meshes-in-a-3d-file/)).

{{% /alert %}}
