---
title: Konvertera alla polygoner till trianglar i 3D Modell
type: docs
weight: 10
url: /sv/python-net/convert-all-polygons-to-triangles-in-3d-model/
description: Med Aspose.3D for Python via .NET API kan utvecklare konvertera alla polygoner till trianglar i vilken 3D-fil som stöds.
---
{{% alert color="primary" %}}

Med [Aspose.3D for Python via .NET](http://products.aspose.com/3d/net) API kan utvecklare konvertera alla polygoner till trianglar i vilken 3D-fil som stöds.

{{% /alert %}}
##  **Konvertera alla polygoner till triangler**
Vi har lagt till en annan överbelastning av `triangulate`-metoden i [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier)-klassen som tar ett [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene)-objekt som en parameter som visas i Detta kodexempel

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
