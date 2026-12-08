---
title: 为 3D 文件中的所有网格生成普通数据
type: docs
weight: 70
url: /zh/python-net/generate-normal-data-for-all-meshes-in-a-3d-file/
description: 使用 Aspose.3D for Python via .NET，开发人员可以为任何 3D 模型中的所有网格生成正常数据 (没有正常数据)。
---
{{% alert color="primary" %}}

使用 [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/)，开发人员可以为任何 3D 模型中的所有网格生成正常数据 (没有正常数据)。

{{% /alert %}}
##  **为 3DS 文件中的所有网格生成普通数据**
由 [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier) 类公开的 `generate_normal` 方法可用于为 3DS 文件中的所有网格生成普通数据。如果在网格中定义了 `VertexElementSmoothingGroup` 元素，则生成的法线数据将被 `VertexElementSmoothingGroup` 平滑。
###  **编程示例**
此代码示例加载一个 3DS 文件，访问所有节点并为所有网格创建正常数据。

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
