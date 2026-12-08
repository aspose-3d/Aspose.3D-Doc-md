---
title: تحويل جميع المضلعات إلى مثلثات في نموذج 3D
type: docs
weight: 10
url: /ar/python-net/convert-all-polygons-to-triangles-in-3d-model/
description: Using Aspose.3D for Python via .NET API, developers can convert all polygons to triangles in any supported 3D file.
---
{{% alert color="primary" %}}

Using [Aspose.3D for Python via .NET](http://products.aspose.com/3d/net) API, developers can convert all polygons to triangles in any supported 3D file.

{{% /alert %}}
##  **Olyonvert ll ll olyأوليغونز إلى riri**
لقد أضفنا زيادة كبيرة أخرى على طريقة `triangulate` في فئة [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier) والتي تأخذ كائن فئة [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) كمعلمة كما هو موضح في مثال الرمز هذا:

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
