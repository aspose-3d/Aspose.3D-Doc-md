---
title: 使用点云
type: docs
weight: 110
url: /zh/net/working-with-pointcloud/
description: "Aspose.3D for .NET 允许您使用 Google Draco 和 PLY 文件对网格和点云进行编码与解码、将网格转换为点云，以及将整个 3D 场景导出为点云。"
---

# **使用点云**

点云只存储三维位置而不存储拓扑信息——没有边和面，只有点。Aspose.3D 使用 `PointCloud` 实体(一个只保存控制点和顶点元素的 `Geometry` 子类)来表示点云，并可以通过 Google Draco 和 PLY 格式生成或读取它们。

`DracoFormat` 和 `PlyFormat` 直接作用于实体，因此无需构建 `Scene` 即可对网格进行编码和解码。

## **将网格编码到 Draco 文件**

以下代码示例将球体网格直接编码为 Draco 文件，无需构建场景:

{{< highlight "csharp" >}}
FileFormat.Draco.Encode(new Sphere(), "Sphere.drc");
{{< /highlight >}}

## **从 Draco 文件解码网格**

以下代码示例直接从 Draco 文件解码网格，无需构建场景:

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.Draco.Decode("Sphere.drc");
{{< /highlight >}}

解码始终返回 `Mesh`——包括以点云形式写入的 Draco 文件，因此不要将结果强制转换为 `PointCloud`。

## **将网格以点云形式编码到 Draco**

设置 `DracoSaveOptions` 的 `PointCloud` 标志,对实体表面采样并将结果写成点云:

{{< highlight "csharp" >}}
DracoSaveOptions opt = new DracoSaveOptions();
opt.PointCloud = true;
FileFormat.Draco.Encode(new Sphere(), "SpherePointCloud.drc", opt);
{{< /highlight >}}

## **将网格编码到 PLY 文件**

{{< highlight "csharp" >}}
FileFormat.PLY.Encode(new Sphere(), "Sphere.ply");
{{< /highlight >}}

## **从 PLY 文件解码网格**

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.PLY.Decode("Sphere.ply");
{{< /highlight >}}

## **将网格以点云形式导出到 PLY**

设置 `PlySaveOptions` 的 `PointCloud` 标志,将实体写成点云而不是三角化曲面:

{{< highlight "csharp" >}}
PlySaveOptions opt = new PlySaveOptions();
opt.PointCloud = true;
FileFormat.PLY.Encode(new Sphere(), "SpherePointCloud.ply", opt);
{{< /highlight >}}

## **将网格转换为点云**

`PointCloud.FromGeometry` 方法可从任意几何体创建 `PointCloud`。带有 density 参数时会对网格三角形采样——density 表示每个单位三角形生成的点数,其中单位三角形指网格中面积最大的三角形。本示例将立方体网格转换为含 84 个采样点的点云,并导出为 OBJ 点云:

{{< highlight "csharp" >}}
PointCloud cloud = PointCloud.FromGeometry(new Box(1, 8, 1).ToMesh(), 10);
Console.WriteLine("Points: " + cloud.ControlPoints.Count); // 84

Scene scene = new Scene(cloud);
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("Cloud.obj", opt);
{{< /highlight >}}

## **将整个 3D 场景导出为点云**

使用 `ObjSaveOptions` 的 `PointCloud` 属性可以将整个场景导出为点云——每个实体的表面都被采样为点:

{{< highlight "csharp" >}}
Scene scene = new Scene(new Sphere());
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("ScenePointCloud.obj", opt);
{{< /highlight >}}

## **从 XYZ 文件导入点云**

XYZ 格式每行存储一个 `x y z` 点——是激光扫描常用的交换格式。Aspose.3D 可以将 XYZ 文件直接加载为 `PointCloud` 实体,也可以将点云保存回去:

{{< highlight "csharp" >}}
// Load a point cloud from an XYZ file
Scene scene = Scene.FromFile("cloud.xyz");
PointCloud cloud = (PointCloud)scene.RootNode.ChildNodes[0].Entity;
Console.WriteLine("{0} points loaded", cloud.ControlPoints.Count);

// Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.Save("cloud-out.xyz", FileFormat.Xyz);
{{< /highlight >}}
