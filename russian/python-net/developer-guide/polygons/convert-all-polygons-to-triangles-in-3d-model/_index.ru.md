---
title: Преобразовать все многоугольники в треугольники в модели 3D
type: docs
weight: 10
url: /ru/python-net/convert-all-polygons-to-triangles-in-3d-model/
description: Используя Aspose.3D for Python via .NET API, разработчики могут конвертировать все многоугольники в треугольники в любом поддерживаемым файле 3D.
---
{{% alert color="primary" %}}

Используя [Aspose.3D for Python via .NET](http://products.aspose.com/3d/net) API, разработчики могут конвертировать все многоугольники в треугольники в любом поддерживаемым файле 3D.

{{% /alert %}}
##  **Конвертировать Все полигоны в треугольники**
Мы добавили еще одну перегрузку метода `triangulate` в класс [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier), который принимает объект класса [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) в качестве параметра, как показано в этом примере кода:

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
