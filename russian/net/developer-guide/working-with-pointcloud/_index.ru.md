---
title: Работа с облаком точек
type: docs
weight: 110
url: /ru/net/working-with-pointcloud/
description: "Aspose.3D for .NET позволяет кодировать и декодировать меши и облака точек с помощью файлов Google Draco и PLY, преобразовывать меш в облако точек и экспортировать всю 3D-сцену как облако точек."
---

# **Работа с облаком точек**

Облако точек хранит трёхмерные позиции без топологии — без рёбер и граней, только точки. Aspose.3D представляет их с помощью сущности `PointCloud` (подкласс `Geometry`, содержащий только контрольные точки и вершинные элементы) и умеет создавать и читать их через форматы Google Draco и PLY.

`DracoFormat` и `PlyFormat` работают напрямую с сущностью, поэтому меш можно кодировать и декодировать без построения `Scene`.

## **Кодирование меша в файл Draco**

Этот пример кода кодирует меш сферы напрямую в файл Draco без построения сцены:

{{< highlight "csharp" >}}
FileFormat.Draco.Encode(new Sphere(), "Sphere.drc");
{{< /highlight >}}

## **Декодирование меша из файла Draco**

Этот пример кода декодирует меш из файла Draco напрямую, без построения сцены:

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.Draco.Decode("Sphere.drc");
{{< /highlight >}}

Декодирование всегда возвращает `Mesh` — в том числе для файлов Draco, записанных как облако точек, поэтому не приводите результат к `PointCloud`.

## **Кодирование меша как облака точек в Draco**

Установите флаг `PointCloud` в `DracoSaveOptions`, чтобы sampler сэмплировал поверхность сущности и записал результат как облако точек:

{{< highlight "csharp" >}}
DracoSaveOptions opt = new DracoSaveOptions();
opt.PointCloud = true;
FileFormat.Draco.Encode(new Sphere(), "SpherePointCloud.drc", opt);
{{< /highlight >}}

## **Кодирование меша в файл PLY**

{{< highlight "csharp" >}}
FileFormat.PLY.Encode(new Sphere(), "Sphere.ply");
{{< /highlight >}}

## **Декодирование меша из файла PLY**

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.PLY.Decode("Sphere.ply");
{{< /highlight >}}

## **Экспорт меша в PLY как облако точек**

Установите флаг `PointCloud` в `PlySaveOptions`, чтобы записать сущность как облако точек вместо триангулированной поверхности:

{{< highlight "csharp" >}}
PlySaveOptions opt = new PlySaveOptions();
opt.PointCloud = true;
FileFormat.PLY.Encode(new Sphere(), "SpherePointCloud.ply", opt);
{{< /highlight >}}

## **Преобразование меша в облако точек**

Метод `PointCloud.FromGeometry` создаёт `PointCloud` из любой геометрии. С аргументом density треугольники меша сэмплируются — density означает количество точек на единичный треугольник, где единичный треугольник — это треугольник с наибольшей площадью в меше. Этот пример преобразует меш куба в облако из 84 точек и экспортирует его в OBJ как облако точек:

{{< highlight "csharp" >}}
PointCloud cloud = PointCloud.FromGeometry(new Box(1, 8, 1).ToMesh(), 10);
Console.WriteLine("Points: " + cloud.ControlPoints.Count); // 84

Scene scene = new Scene(cloud);
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("Cloud.obj", opt);
{{< /highlight >}}

## **Экспорт всей 3D-сцены как облака точек**

Всю сцену можно экспортировать как облако точек с помощью свойства `PointCloud` в `ObjSaveOptions` — поверхность каждой сущности сэмплируется в точки:

{{< highlight "csharp" >}}
Scene scene = new Scene(new Sphere());
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("ScenePointCloud.obj", opt);
{{< /highlight >}}

## **Импорт облака точек из файлов XYZ**

Формат XYZ хранит одну точку `x y z` в строке — это распространённый формат обмена для лазерного сканирования. Aspose.3D загружает XYZ-файл напрямую в сущность `PointCloud` и может сохранить её обратно:

{{< highlight "csharp" >}}
// Load a point cloud from an XYZ file
Scene scene = Scene.FromFile("cloud.xyz");
PointCloud cloud = (PointCloud)scene.RootNode.ChildNodes[0].Entity;
Console.WriteLine("{0} points loaded", cloud.ControlPoints.Count);

// Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.Save("cloud-out.xyz", FileFormat.Xyz);
{{< /highlight >}}
