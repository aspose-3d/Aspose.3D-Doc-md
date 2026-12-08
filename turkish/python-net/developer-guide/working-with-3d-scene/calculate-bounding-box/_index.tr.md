---
title: "Bounding Box Hesaplama"
type: docs
weight: 30
url: /tr/python-net/calculate-bounding-box/
description: "Aspose.3D for Python via .NET, bir düğümün veya varlığın bounding box'ını hesaplamanızı sağlar — geometriyi çerçeveleyen eksene hizalı kapsam; kamera çerçeveleme, frustum culling ve model ölçümü için kullanışlıdır."
---

# **Bounding Box Hesaplama**

Bir bounding box, bir geometri parçasını çerçeveleyen eksene hizalı kapsamdır. Aspose.3D bunu varlığın gerçek geometrisinden `get_bounding_box` ile hesaplar; bu yöntem hem varlıklar hem de düğümler tarafından sunulur — kamera otomatik çerçeveleme, görünüm culling veya model ölçümü için kullanışlıdır:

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

Bir `Node` üzerinde `get_bounding_box` çağrısı, düğümün kendi dönüşüm değerlendirmesini de içerir; dolayısıyla bir düğümü ölçeklemek veya kaydırmak onun kutusunu da uygun şekilde taşır — sahnenin kök düğümünde çağırmak tüm sahnenin kapsamını verir:

{{< highlight "python" >}}
scene_box = scene.root_node.get_bounding_box()
print("scene center:", scene_box.center, ", scene size:", scene_box.size)
{{< /highlight >}}

`BoundingBox` yapısı ayrıca `scale` değerini — içerdiği herhangi bir noktanın mutlak en büyük koordinat değerini — ve kutunun boş mu (geometri yok) yoksa sonsuz mu olduğunu bildiren `extent` bayrağını da sunar.
