---
title: Esporta la scena nel formato AMF compresso
type: docs
weight: 30
url: /it/python-net/export-scene-to-compressed-amf-format/
description: Aspose.3D for Python via .NET offre la classe AmfSaveOptions che ti consente di impostare il valore bool per la compressione secondo le tue esigenze. Per impostazione predefinita il valore è impostato su true.
---
#  **Esporta la scena nel formato AMF compresso**
Aspose.3D for Python via .NET offre una classe `AmfSaveOptions` che ti consente di impostare il valore bool per la compressione secondo le tue esigenze. Per impostazione predefinita il valore è impostato su true. Il seguente frammento di codice mostra la funzionalità completa per generare file in formato AMF compresso:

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
