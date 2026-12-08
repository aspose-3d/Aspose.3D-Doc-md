---
title: 以自定义二进制格式保存 3D 网格
type: docs
weight: 20
url: /zh/python-net/save-3d-meshes-in-custom-binary-format/
description: 使用 Aspose.3D for Python via .NET API，开发人员可以打开任何受支持的 3D 文件，然后在自定义二进制文件中写入网格。
---
{{% alert color="warning" %}}

**Python wheel 限制:**此功能使用的二进制节点序列化(`Node.accept`)未在 Python wheel 中暴露,因此下面的代码片段目前无法从 Python 运行——此工作流请参阅 .NET/Java 文档。

{{% /alert %}}

{{% alert color="primary" %}}

使用 [Aspose.3D for Python via .NET API](https://products.aspose.com/3d/python-net/)，开发人员可以打开任何受支持的 3D 文件，然后在二进制文件中写入网格。

{{% /alert %}}
##  **加载 3D 文件并以自定义二进制格式编写网格编程示例**
[`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) 类中的 `root_node` 成员公开的 `accept` 方法允许访问每个子节点。下面的代码片段只允许转换网格。

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Box
from aspose.threed.utilities import Vector3

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Load a 3D file into Aspose.3D
scene = Scene.from_file("document.fbx")
box = scene.root_node.create_child_node("box", Box())
box.transform.scaling = Vector3(12.0, 12.0, 12.0)
box.transform.translation = Vector3(10.0, 0.0, 0.0)
#  Serialize the node into binary file
with open("out" + "customData", "wb") as output:
    scene.root_node.accept(output, "3d")
{{< /highlight >}}
