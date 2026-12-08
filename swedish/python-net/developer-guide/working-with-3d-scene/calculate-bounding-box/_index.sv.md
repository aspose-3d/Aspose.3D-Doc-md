---
title: "Beräkna en bounding box"
type: docs
weight: 30
url: /sv/python-net/calculate-bounding-box/
description: "Aspose.3D for Python via .NET låter dig beräkna bounding box för en nod eller en entitet – den axelparallella utsträckning som ramar in geometrin; användbart för kamerainramning, culling och mätning av modeller."
---

# **Beräkna en bounding box**

En bounding box är den axelparallella utsträckning som ramar in en bit geometri. Aspose.3D beräknar den från entitetens verkliga geometri med `get_bounding_box`, exponerat av både entiteter och noder — praktiskt för automatisk kamerainramning, vy-culling eller mätning av en modell:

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

Anrop av `get_bounding_box` på en `Node` inkluderar utvärderingen av nodens egen transformation, så skalning eller förflyttning av en nod flyttar dess box i motsvarande grad — anrop på scenens rotnod ger hela scenens utsträckning:

{{< highlight "python" >}}
scene_box = scene.root_node.get_bounding_box()
print("scene center:", scene_box.center, ", scene size:", scene_box.size)
{{< /highlight >}}

Strukturen `BoundingBox` exponerar också `scale` — det största absoluta koordinatvärdet för någon innesluten punkt — och flaggan `extent`, som rapporterar om boxen är null (ingen geometri) eller oändlig.
