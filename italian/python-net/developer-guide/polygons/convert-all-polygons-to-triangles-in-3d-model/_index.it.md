---
title: Convertire tutti i poligoni in triangoli nel modello 3D
type: docs
weight: 10
url: /it/python-net/convert-all-polygons-to-triangles-in-3d-model/
description: Utilizzando Aspose.3D for Python via .NET API, gli sviluppatori possono convertire tutti i poligoni in triangoli in qualsiasi file 3D supportato.
---
{{% alert color="primary" %}}

Utilizzando [Aspose.3D for Python via .NET](http://products.aspose.com/3d/net) API, gli sviluppatori possono convertire tutti i poligoni in triangoli in qualsiasi file 3D supportato.

{{% /alert %}}
##  **Convertire tutti i poligoni a triangoli**
Abbiamo aggiunto un altro overload di `triangulate` nella classe [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier) che accetta un oggetto di classe [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) come parametro, come mostrato in questo esempio di codice:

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
