---
title: Tüm poligonları 3D modelinde üçgenlere dönüştürün
type: docs
weight: 10
url: /tr/python-net/convert-all-polygons-to-triangles-in-3d-model/
description: Using Aspose.3D for Python via .NET API, developers can convert all polygons to triangles in any supported 3D file.
---
{{% alert color="primary" %}}

Using [Aspose.3D for Python via .NET](http://products.aspose.com/3d/net) API, developers can convert all polygons to triangles in any supported 3D file.

{{% /alert %}}
##  **Tonvert All olyolygons Triangles**
Bu kod örneğinde gösterildiği gibi bir parametre olarak [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) sınıf nesnesini alan [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier) sınıfında `triangulate` yönteminin başka bir aşırı yüklenmesini ekledik:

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
