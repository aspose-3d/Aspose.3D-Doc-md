---
title: 计算包围盒
type: docs
weight: 30
url: /zh/python-net/calculate-bounding-box/
description: "Aspose.3D for Python via .NET 允许您计算节点或实体的包围盒——框住几何体的轴对齐范围,可用于取景相机、剔除和测量模型。"
---

# **计算包围盒**

包围盒是框住一段几何体的轴对齐范围。Aspose.3D 通过 `get_bounding_box` 从实体的真实几何体计算它,实体和节点都暴露了该方法——可用于相机自动取景、视锥剔除或测量模型:

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Box

scene = Scene(Box(4.0, 6.0, 8.0).to_mesh())
node = scene.root_node.child_nodes[0]

bbox = node.get_bounding_box()
print("minimum :", bbox.minimum)
print("maximum :", bbox.maximum)
print("center  :", bbox.center)
print("size    :", bbox.size)
{{< /highlight >}}

对 `Node` 调用 `get_bounding_box` 会包含节点自身的变换评估,因此缩放或平移节点会相应移动其包围盒——对场景根节点调用则得到整个场景的范围:

{{< highlight "python" >}}
scene_box = scene.root_node.get_bounding_box()
print("scene center:", scene_box.center, ", scene size:", scene_box.size)
{{< /highlight >}}

`BoundingBox` 结构体还暴露 `scale`(所包含点的绝对最大坐标值)和 `extent` 标志,后者报告包围盒是空(无几何体)还是无限。
