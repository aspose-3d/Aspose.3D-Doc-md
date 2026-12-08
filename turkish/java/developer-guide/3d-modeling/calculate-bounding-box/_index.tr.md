---
title: "Bounding Box Hesaplama"
type: docs
weight: 45
url: /tr/java/calculate-bounding-box/
description: "Aspose.3D for Java, bir düğümün veya varlığın bounding box'ını hesaplamanızı sağlar — geometriyi çerçeveleyen eksene hizalı kapsam; kamera çerçeveleme, frustum culling ve model ölçümü için kullanışlıdır."
---

# **Bounding Box Hesaplama**

Bir bounding box, bir geometri parçasını çerçeveleyen eksene hizalı kapsamdır. Aspose.3D bunu varlığın gerçek geometrisinden `getBoundingBox` ile hesaplar; bu yöntem hem `Entity` hem de `Node` tarafından sunulur — kamera otomatik çerçeveleme, görünüm culling veya model ölçümü için kullanışlıdır:

{{< highlight "java" >}}
Scene scene = new Scene(new Box(4, 6, 8).toMesh());
Node node = scene.getRootNode().getChildNodes().get(0);

BoundingBox bbox = node.getBoundingBox();
System.out.println("minimum : " + bbox.getMinimum());
System.out.println("maximum : " + bbox.getMaximum());
System.out.println("center  : " + bbox.getCenter());
System.out.println("size    : " + bbox.getSize());
{{< /highlight >}}

Bir `Node` üzerinde `getBoundingBox` çağrısı, düğümün kendi dönüşüm değerlendirmesini de içerir; dolayısıyla bir düğümü ölçeklemek veya kaydırmak onun kutusunu da uygun şekilde taşır — sahnenin kök düğümünde çağırmak tüm sahnenin kapsamını verir:

{{< highlight "java" >}}
BoundingBox sceneBox = scene.getRootNode().getBoundingBox();
System.out.println("scene center: " + sceneBox.getCenter() + ", scene size: " + sceneBox.getSize());
{{< /highlight >}}

`BoundingBox` yapısı ayrıca `scale` değerini — içerdiği herhangi bir noktanın mutlak en büyük koordinat değerini — ve kutunun boş mu (geometri yok) yoksa sonsuz mu olduğunu bildiren `extent` bayrağını da sunar.
