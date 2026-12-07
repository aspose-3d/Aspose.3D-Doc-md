---
title: Nokta bulutu ile çalışma
type: docs
weight: 110
url: /tr/net/working-with-pointcloud/
description: "Aspose.3D for .NET, Google Draco ve PLY dosyalarıyla ağ ve nokta bulutu kodlamanızı ve çözmenizi, bir ağı nokta bulutuna dönüştürmenizi ve tüm 3D sahneyi nokta bulutu olarak dışa aktarmanızı sağlar."
---

# **Nokta bulutu ile çalışma**

Bir nokta bulutu, herhangi bir topoloji olmadan 3B konumları depolar — kenar veya yüz yok, yalnızca noktalar. Aspose.3D bunları `PointCloud` varlığıyla (yalnızca kontrol noktalarını ve vertex öğelerini içeren bir `Geometry` alt sınıfı) temsil eder ve Google Draco ile PLY formatları aracılığıyla üretebilir ve tüketebilir.

`DracoFormat` ve `PlyFormat` doğrudan bir varlık üzerinde çalışır, bu nedenle bir `Scene` oluşturmadan bir ağ kodlanabilir ve çözülebilir.

## **Bir ağı Draco dosyasına kodlama**

Bu kod örneği, küre ağını sahne oluşturmadan doğrudan bir Draco dosyasına kodlar:

{{< highlight "csharp" >}}
FileFormat.Draco.Encode(new Sphere(), "Sphere.drc");
{{< /highlight >}}

## **Bir Draco dosyasından ağ çözme**

Bu kod örneği, sahne oluşturmadan doğrudan bir Draco dosyasından ağ çözer:

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.Draco.Decode("Sphere.drc");
{{< /highlight >}}

Çözme her zaman bir `Mesh` döndürür — bu, nokta bulutu olarak yazılmış Draco dosyalarını da kapsar, sonucu `PointCloud`'a dönüştürmeyin.

## **Bir ağı Draco içinde nokta bulutu olarak kodlama**

Varlığın yüzeyinden örnek alıp sonucu nokta bulutu olarak yazmak için `DracoSaveOptions` üzerindeki `PointCloud` bayrağını ayarlayın:

{{< highlight "csharp" >}}
DracoSaveOptions opt = new DracoSaveOptions();
opt.PointCloud = true;
FileFormat.Draco.Encode(new Sphere(), "SpherePointCloud.drc", opt);
{{< /highlight >}}

## **Bir ağı PLY dosyasına kodlama**

{{< highlight "csharp" >}}
FileFormat.PLY.Encode(new Sphere(), "Sphere.ply");
{{< /highlight >}}

## **Bir PLY dosyasından ağ çözme**

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.PLY.Decode("Sphere.ply");
{{< /highlight >}}

## **Bir ağı PLY'ye nokta bulutu olarak dışa aktarma**

Varlığı üçgenlenmiş bir yüzey yerine nokta bulutu olarak yazmak için `PlySaveOptions` üzerindeki `PointCloud` bayrağını ayarlayın:

{{< highlight "csharp" >}}
PlySaveOptions opt = new PlySaveOptions();
opt.PointCloud = true;
FileFormat.PLY.Encode(new Sphere(), "SpherePointCloud.ply", opt);
{{< /highlight >}}

## **Bir ağı nokta bulutuna dönüştürme**

`PointCloud.FromGeometry` yöntemi herhangi bir geometriden bir `PointCloud` oluşturur. Yoğunluk argümanı verildiğinde ağın üçgenlerinden örnekleme yapılır — yoğunluk, birim üçgen başına üretilen nokta sayısıdır; birim üçgen, ağdaki en büyük yüzeye sahip üçgendir. Bu örnek, bir kutu ağını 84 örneklenmiş noktadan oluşan bir nokta bulutuna dönüştürür ve OBJ'ye nokta bulutu olarak dışa aktarır:

{{< highlight "csharp" >}}
PointCloud cloud = PointCloud.FromGeometry(new Box(1, 8, 1).ToMesh(), 10);
Console.WriteLine("Points: " + cloud.ControlPoints.Count); // 84

Scene scene = new Scene(cloud);
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("Cloud.obj", opt);
{{< /highlight >}}

## **Tüm 3D sahneyi nokta bulutu olarak dışa aktarma**

Tüm bir sahne, `ObjSaveOptions` üzerindeki `PointCloud` özelliğiyle nokta bulutu olarak dışa aktarılabilir — her varlığın yüzeyi noktalara örneklenir:

{{< highlight "csharp" >}}
Scene scene = new Scene(new Sphere());
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("ScenePointCloud.obj", opt);
{{< /highlight >}}

## **XYZ dosyalarından nokta bulutu içe aktarma**

XYZ formatı her satıra bir `x y z` noktası depolar — lazer taramalarında yaygın kullanılan değişim formatıdır. Aspose.3D bir XYZ dosyasını doğrudan bir `PointCloud` varlığı olarak yükler ve geri kaydedebilir:

{{< highlight "csharp" >}}
// Load a point cloud from an XYZ file
Scene scene = Scene.FromFile("cloud.xyz");
PointCloud cloud = (PointCloud)scene.RootNode.ChildNodes[0].Entity;
Console.WriteLine("{0} points loaded", cloud.ControlPoints.Count);

// Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.Save("cloud-out.xyz", FileFormat.Xyz);
{{< /highlight >}}
