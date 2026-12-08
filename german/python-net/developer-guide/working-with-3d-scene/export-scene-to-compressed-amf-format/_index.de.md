---
title: Szene in komprimiertes AMF-Format exportieren
type: docs
weight: 30
url: /de/python-net/export-scene-to-compressed-amf-format/
description: Aspose.3D for Python via .NET bietet AmfSaveOptions-Klasse, mit der Sie den Bool-Wert für die Kom primi erung gemäß Ihren Anforderungen festlegen können. Standard mäßig ist der Wert auf true gesetzt.
---
#  **Szene in komprimiertes AMF-Format exportieren**
Aspose.3D for Python via .NET bietet die `AmfSaveOptions`-Klasse, mit der Sie den Bool-Wert für die Kom primi erung gemäß Ihren Anforderungen festlegen können. Standard mäßig ist der Wert auf true gesetzt. Das folgende Code-Snippet zeigt die vollständige Funktional ität zum Generieren einer komprimierten AMF-Format datei:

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
