---
title: Generate Normal Data for All Meshes in a 3D File
type: docs
weight: 70
url: /python-net/generate-normal-data-for-all-meshes-in-a-3d-file/
description: Using Aspose.3D for Python via .NET, developers can generate normal data for all meshes in any 3D model (without the normal data).
---

{{% alert color="primary" %}}

Using [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/), developers can generate normal data for all meshes in any 3D model (without the normal data).

{{% /alert %}}
## **Generate Normal Data for All Meshes in a 3DS File**
The `generate_normal` method exposed by the [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier) class can be used to generate normal data for all meshes in a 3DS file. If `VertexElementSmoothingGroup` element was defined in the mesh, the generated normal data will get smoothed by the `VertexElementSmoothingGroup`.
### **Programming Sample**
This code example loads a 3DS file, visit all nodes and create normal data for all meshes.

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Mesh, PolygonModifier, VertexElementNormal

# Load a 3ds file, 3ds file doesn't have normal data, but it has smoothing group
s = Scene.from_file("camera.3ds")

def generate_normals(node):
    mesh = node.entity
    if isinstance(mesh, Mesh):
        normals = PolygonModifier.generate_normal(mesh)
        mesh.vertex_elements.add(normals)
    for child in node.child_nodes:
        generate_normals(child)

generate_normals(s.root_node)
{{< /highlight >}}
