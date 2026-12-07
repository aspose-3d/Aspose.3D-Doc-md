---
title: Bir sınırlayıcı kutu hesaplama
type: docs
weight: 30
url: /tr/net/calculate-bounding-box/
description: "Aspose.3D for .NET bir düğüm veya varlık için sınırlayıcı kutuyu hesaplamanızı sağlar — geometriyi çerçeveleyen eksene hizalı kapsam; kamera çerçeveleme, ayıklama ve model ölçümü için kullanışlıdır."
---

# **Bir sınırlayıcı kutu hesaplama**

Sınırlayıcı kutu, bir geometriyi çerçeveleyen eksene hizalı kapsamdır. Aspose.3D bunu varlığın gerçek geometrisinden `GetBoundingBox` ile hesaplar; hem `Entity` hem `Node` bunu sunar — otomatik kamera çerçeveleme, görüş frustum ayıklama ve model ölçümü için kullanışlıdır:

{{< highlight "csharp" >}}
var scene = new Scene(new Box(4, 6, 8).ToMesh());
var node = scene.RootNode.ChildNodes[0];

BoundingBox bbox = node.GetBoundingBox();
Console.WriteLine("minimum : {0}", bbox.Minimum);
Console.WriteLine("maximum : {0}", bbox.Maximum);
Console.WriteLine("center  : {0}", bbox.Center);
Console.WriteLine("size    : {0}", bbox.Size);
{{< /highlight >}}

`Node` üzerindeki `GetBoundingBox`, düğümün kendi dönüşüm değerlendirmesini kapsar — bir düğümü ölçeklemek veya taşımak kutusunu da kaydırır — sahnenin kök düğümünde çağırmak tüm sahnenin kapsamını verir:

{{< highlight "csharp" >}}
BoundingBox sceneBox = scene.RootNode.GetBoundingBox();
Console.WriteLine("scene center: {0}, scene size: {1}", sceneBox.Center, sceneBox.Size);
{{< /highlight >}}

`BoundingBox` yapısı ayrıca `Scale` — içeren herhangi bir noktanın mutlak en büyük koordinat değeri — ve kutunun `Null` (geometri yok) mu yoksa `Infinite` mı olduğunu bildiren `Extent` bayrağını sunar.
