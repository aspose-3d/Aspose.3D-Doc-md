---
title: Skapa normala data för alla maskor i en 3D fil
type: docs
weight: 70
url: /sv/python-net/generate-normal-data-for-all-meshes-in-a-3d-file/
description: Med Aspose.3D for Python via .NET kan utvecklare generera normala data för alla maskor i en 3D-modell (utan normala data).
---
{{% alert color="primary" %}}

Med [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) kan utvecklare generera normala data för alla maskor i en 3D-modell (utan normala data).

{{% /alert %}}
##  **Skapa normala data för alla maskor i en 3DS fil**
Den `generate_normal`-metod som exponeras av [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier)-klassen kan användas för att skapa normala data för alla maskor i en 3DS-fil. Om `VertexElementSmoothingGroup` element definierades i mesh, kommer den genererade normala data att jämnas ut av `VertexElementSmoothingGroup`.
###  **Programmeringsprova**
Det här kodexemplet laddar en 3DS-fil, besöker alla noder och skapar normala data för alla maskor.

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
