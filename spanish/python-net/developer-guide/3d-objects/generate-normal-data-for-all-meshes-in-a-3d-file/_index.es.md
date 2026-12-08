---
title: Generar datos normales para todas las mallas en un archivo 3D
type: docs
weight: 70
url: /es/python-net/generate-normal-data-for-all-meshes-in-a-3d-file/
description: Usando Aspose.3D for Python via .NET, los desarrolladores pueden generar datos normales para todas las mallas en cualquier modelo 3D (sin los datos normales).
---
{{% alert color="primary" %}}

Usando [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/), los desarrolladores pueden generar datos normales para todas las mallas en cualquier modelo 3D (sin los datos normales).

{{% /alert %}}
##  **Generar datos normales para todas las mallas en un archivo 3DS**
El método `generate_normal` expuesto por la clase [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier) se puede usar para generar datos normales para todas las mallas en un archivo 3DS. Si el elemento `VertexElementSmoothingGroup` se definió en la malla, los datos normales generados serán suavizados por `VertexElementSmoothingGroup`.
###  **Muestra de programación**
Este ejemplo de código carga un archivo 3DS, visita todos los nodos y crea datos normales para todas las mallas.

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
