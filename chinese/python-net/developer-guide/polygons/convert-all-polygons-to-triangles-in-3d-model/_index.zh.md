---
title: 将 3D 模型中的所有多边形转换为三角形
type: docs
weight: 10
url: /zh/python-net/convert-all-polygons-to-triangles-in-3d-model/
description: 使用 Aspose.3D for Python via .NET API，开发人员可以在任何受支持的 3D 文件中将所有多边形转换为三角形。
---
{{% alert color="primary" %}}

使用 [Aspose.3D for Python via .NET](http://products.aspose.com/3d/net) API，开发人员可以在任何受支持的 3D 文件中将所有多边形转换为三角形。

{{% /alert %}}
##  **将所有多边形转换为三角形**
我们在 [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier) 类中添加了另一个 `triangulate` 方法的重载，它将 [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) 类对象作为参数，如下面的代码示例所示:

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
