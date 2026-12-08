---
title: Alle Polygone in Dreiecke in 3D Modell konvertieren
type: docs
weight: 10
url: /de/python-net/convert-all-polygons-to-triangles-in-3d-model/
description: Mit Aspose.3D for Python via .NET API können Entwickler alle Polygone in Dreiecke in jeder unterstützten 3D-Datei konvertieren.
---
{{% alert color="primary" %}}

Mit [Aspose.3D for Python via .NET](http://products.aspose.com/3d/net) API können Entwickler alle Polygone in Dreiecke in jeder unterstützten 3D-Datei konvertieren.

{{% /alert %}}
##  **Alle Polygone zu Dreiecke konvertieren**
Wir haben eine weitere Überlastung der `triangulate`-Methode in der [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier)-Klasse hinzugefügt, die ein [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene)-Klassen objekt als Parameter verwendet, wie in diesem Code beispiel gezeigt:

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
