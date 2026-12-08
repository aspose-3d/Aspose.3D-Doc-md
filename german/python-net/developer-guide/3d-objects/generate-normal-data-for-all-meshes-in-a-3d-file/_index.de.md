---
title: Generieren Sie normale Daten für alle Maschen in einer 3D-Datei
type: docs
weight: 70
url: /de/python-net/generate-normal-data-for-all-meshes-in-a-3d-file/
description: Mit Aspose.3D for Python via .NET können Entwickler normale Daten für alle Netze in jedem 3D-Modell generieren (ohne die normalen Daten).
---
{{% alert color="primary" %}}

Mit [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) können Entwickler normale Daten für alle Netze in jedem 3D-Modell generieren (ohne die normalen Daten).

{{% /alert %}}
##  **Generieren Sie normale Daten für alle Maschen in einer 3DS-Datei**
Die `generate_normal`-Methode, die von der [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier)-Klasse angezeigt wird, kann verwendet werden, um normale Daten für alle Netze in einer 3DS-Datei zu generieren. Wenn das `VertexElementSmoothingGroup`-Element im Netz definiert wurde, werden die generierten normalen Daten durch die `VertexElementSmoothingGroup` geglättet.
###  **Programmier probe**
Dieses Code beispiel lädt eine 3DS-Datei, besucht alle Knoten und erstellt normale Daten für alle Netze.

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
