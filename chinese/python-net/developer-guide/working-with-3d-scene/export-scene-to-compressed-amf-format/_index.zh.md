---
title: 将场景导出为压缩的 AMF 格式
type: docs
weight: 30
url: /zh/python-net/export-scene-to-compressed-amf-format/
description: Aspose.3D for Python via .NET 提供AmfSaveOptions类，允许您根据您的要求设置压缩的bool值。默认情况下，该值设置为true。
---
#  **将场景导出为压缩的 AMF 格式**
Aspose.3D for Python via .NET 提供 `AmfSaveOptions` 类，允许您根据需要设置压缩的bool值。默认情况下，该值设置为true。以下代码段显示了生成压缩的 AMF 格式文件的完整功能:

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Box
from aspose.threed.formats import AmfSaveOptions
from aspose.threed.utilities import Vector3

# Create a scene
scene = Scene()
box = Box()
# Scale the first box and move it away from the second box
tr = scene.root_node.create_child_node(box).transform
tr.scaling = Vector3(12.0, 12.0, 12.0)
tr.translation = Vector3(10.0, 0.0, 0.0)
tr = scene.root_node.create_child_node(box).transform
# Scale the second box and set its Euler angles
tr.scaling = Vector3(5.0, 5.0, 5.0)
tr.euler_angles = Vector3(50.0, 10.0, 0.0)
scene.root_node.create_child_node()
scene.root_node.create_child_node().create_child_node(box)
scene.root_node.create_child_node().create_child_node(box)
options = AmfSaveOptions()
# Compression is enabled by default, set it to False to save uncompressed AMF
options.enable_compression = False
# Save compressed AMF file
scene.save("CompressedAMF.amf", options)
{{< /highlight >}}
