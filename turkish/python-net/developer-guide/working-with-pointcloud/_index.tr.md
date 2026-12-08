---
title: "PointCloud ile Çalışma"
type: docs
weight: 150
url: /tr/python-net/working-with-pointcloud/
description: "Aspose.3D for Python via .NET, Google Draco ve PLY dosyalarıyla mesh'leri ve nokta bulutlarını kodlamanıza ve kodunu çözmenize, bir mesh'i nokta bulutuna dönüştürmenize ve tüm bir 3D sahneyi nokta bulutu olarak dışa aktarmanıza olanak tanır."
---

# **PointCloud ile Çalışma**

Bir nokta bulutu, 3D konumları herhangi bir topoloji olmadan depolar — kenar veya yüz yok, sadece noktalar. Aspose.3D bunları `PointCloud` varlığıyla temsil eder (yalnızca kontrol noktaları ve vertex öğeleri tutan bir `Geometry` alt sınıfı) ve Google Draco ile PLY formatları üzerinden hem üretebilir hem okuyabilir.

`FileFormat.DRACO` ve `FileFormat.PLY` doğrudan bir varlık üzerinde çalışır, böylece bir mesh bir `Scene` oluşturmadan kodlanabilir veya kodu çözülebilir.

## **Bir mesh'i Draco dosyasına kodlama**

Bu kod örneği, bir küre mesh'ini sahne oluşturmadan doğrudan bir Draco dosyasına kodlar:

{{< highlight "python" >}}
from aspose.threed import FileFormat
from aspose.threed.entities import Sphere
from aspose.threed.formats import DracoSaveOptions

FileFormat.DRACO.encode(Sphere(), "Sphere.drc", DracoSaveOptions())
{{< /highlight >}}

## **Bir mesh'in kodunu Draco dosyasından çözme**

Bu kod örneği, bir mesh'in kodunu bir Draco dosyasından sahne oluşturmadan doğrudan çözer:

{{< highlight "python" >}}
mesh = FileFormat.DRACO.decode("Sphere.drc")
{{< /highlight >}}

Kod çözme her zaman bir `Mesh` döndürür — buna nokta bulutu olarak yazılmış Draco dosyaları da dahildir, bu yüzden sonucu bir `PointCloud` olarak ele almayın.

## **Bir mesh'i Draco'da nokta bulutu olarak kodlama**

Varlığın yüzeyini örneklemek ve sonucu nokta bulutu olarak yazmak için `DracoSaveOptions` üzerindeki `point_cloud` bayrağını ayarlayın:

{{< highlight "python" >}}
opt = DracoSaveOptions()
opt.point_cloud = True
FileFormat.DRACO.encode(Sphere(), "SpherePointCloud.drc", opt)
{{< /highlight >}}

## **Bir mesh'i PLY dosyasına kodlama**

{{< highlight "python" >}}
from aspose.threed.formats import PlySaveOptions

FileFormat.PLY.encode(Sphere(), "Sphere.ply", PlySaveOptions())
{{< /highlight >}}

## **Bir mesh'in kodunu PLY dosyasından çözme**

{{< highlight "python" >}}
mesh = FileFormat.PLY.decode("Sphere.ply")
{{< /highlight >}}

## **Bir mesh'i PLY'ye nokta bulutu olarak dışa aktarma**

Varlığı üçgenlenmiş bir yüzey yerine nokta bulutu olarak yazmak için `PlySaveOptions` üzerindeki `point_cloud` bayrağını ayarlayın:

{{< highlight "python" >}}
opt = PlySaveOptions()
opt.point_cloud = True
FileFormat.PLY.encode(Sphere(), "SpherePointCloud.ply", opt)
{{< /highlight >}}

## **Bir mesh'i nokta bulutuna dönüştürme**

`PointCloud.from_geometry` metodu herhangi bir geometriden bir `PointCloud` oluşturur. Yoğunluk argümanıyla mesh'in üçgenleri örneklenir — yoğunluk, birim üçgen başına üretilen nokta sayısıdır; birim üçgen, mesh'teki en büyük yüzey alanına sahip üçgendir. Bu örnek, bir kutu mesh'ini 84 örneklenmiş noktadan oluşan bir nokta bulutuna dönüştürür ve OBJ'ye nokta bulutu olarak dışa aktarır:

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Box, PointCloud
from aspose.threed.formats import ObjSaveOptions

cloud = PointCloud.from_geometry(Box(1.0, 8.0, 1.0).to_mesh(), 10)
print("Points:", len(cloud.control_points))  # 84

scene = Scene(cloud)
opt = ObjSaveOptions()
opt.point_cloud = True
scene.save("Cloud.obj", opt)
{{< /highlight >}}

## **Bir 3D sahneyi nokta bulutu olarak dışa aktarma**

Tüm bir sahne, `ObjSaveOptions` üzerindeki `point_cloud` özelliğiyle nokta bulutu olarak dışa aktarılabilir — her varlığın yüzeyi noktalara örneklenir:

{{< highlight "python" >}}
scene = Scene(Sphere())
opt = ObjSaveOptions()
opt.point_cloud = True
scene.save("ScenePointCloud.obj", opt)
{{< /highlight >}}

## **XYZ dosyalarından nokta bulutu içe aktarma**

XYZ formatı, nokta başına bir `x y z` satırı depolar — lazer taramaları için yaygın değişim formatıdır. Aspose.3D, bir XYZ dosyasını doğrudan bir `PointCloud` varlığına yükler ve birini geri kaydedebilir:

{{< highlight "python" >}}
from aspose import pycore

# Load a point cloud from an XYZ file
scene = Scene.from_file("cloud.xyz")
cloud = pycore.as_of(scene.root_node.child_nodes[0].entity, PointCloud)
print(len(cloud.control_points), "points loaded")

# Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.save("cloud-out.xyz", FileFormat.XYZ)
{{< /highlight >}}
