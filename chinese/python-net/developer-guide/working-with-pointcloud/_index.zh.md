---
title: 使用点云
type: docs
weight: 150
url: /zh/python-net/working-with-pointcloud/
description: "Aspose.3D for Python via .NET 允许您通过 Google Draco 和 PLY 文件编码/解码网格和点云、把网格转换为点云,以及把整个 3D 场景导出为点云。"
---

# **使用点云**

点云只存储 3D 位置而不带任何拓扑——没有边或面,只有点。Aspose.3D 用 `PointCloud` 实体表示它(一个只持有控制点和顶点元素的 `Geometry` 子类),并可以通过 Google Draco 和 PLY 格式生成和读取点云。

`FileFormat.DRACO` 和 `FileFormat.PLY` 直接作用于实体,因此无需构建 `Scene` 即可编码或解码网格。

## **将网格编码为 Draco 文件**

此代码示例把球体网格直接编码为 Draco 文件,无需构建场景:

{{< highlight "python" >}}
from aspose.threed import FileFormat
from aspose.threed.entities import Sphere
from aspose.threed.formats import DracoSaveOptions

FileFormat.DRACO.encode(Sphere(), "Sphere.drc", DracoSaveOptions())
{{< /highlight >}}

## **从 Draco 文件解码网格**

此代码示例直接从 Draco 文件解码网格,无需构建场景:

{{< highlight "python" >}}
mesh = FileFormat.DRACO.decode("Sphere.drc")
{{< /highlight >}}

解码始终返回 `Mesh`——包括以点云形式写入的 Draco 文件,因此不要把结果当作 `PointCloud` 处理。

## **把网格作为点云编码到 Draco**

设置 `DracoSaveOptions` 上的 `point_cloud` 标志,对实体表面采样并把结果写为点云:

{{< highlight "python" >}}
opt = DracoSaveOptions()
opt.point_cloud = True
FileFormat.DRACO.encode(Sphere(), "SpherePointCloud.drc", opt)
{{< /highlight >}}

## **将网格编码为 PLY 文件**

{{< highlight "python" >}}
from aspose.threed.formats import PlySaveOptions

FileFormat.PLY.encode(Sphere(), "Sphere.ply", PlySaveOptions())
{{< /highlight >}}

## **从 PLY 文件解码网格**

{{< highlight "python" >}}
mesh = FileFormat.PLY.decode("Sphere.ply")
{{< /highlight >}}

## **把网格导出为 PLY 点云**

设置 `PlySaveOptions` 上的 `point_cloud` 标志,把实体写为点云而不是三角化表面:

{{< highlight "python" >}}
opt = PlySaveOptions()
opt.point_cloud = True
FileFormat.PLY.encode(Sphere(), "SpherePointCloud.ply", opt)
{{< /highlight >}}

## **把网格转换为点云**

`PointCloud.from_geometry` 方法从任意几何体创建 `PointCloud`。带密度参数时会对网格三角形采样——密度是每单位三角形生成的点数,单位三角形指网格中表面积最大的三角形。本示例把盒状网格转换为含 84 个采样点的点云,并导出为 OBJ 点云:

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

## **把 3D 场景导出为点云**

整个场景可通过 `ObjSaveOptions` 的 `point_cloud` 属性导出为点云——每个实体的表面都被采样为点:

{{< highlight "python" >}}
scene = Scene(Sphere())
opt = ObjSaveOptions()
opt.point_cloud = True
scene.save("ScenePointCloud.obj", opt)
{{< /highlight >}}

## **从 XYZ 文件导入点云**

XYZ 格式每个点存储一行 `x y z`——是激光扫描的常用交换格式。Aspose.3D 把 XYZ 文件直接加载为 `PointCloud` 实体,也可以保存回去:

{{< highlight "python" >}}
from aspose import pycore

# Load a point cloud from an XYZ file
scene = Scene.from_file("cloud.xyz")
cloud = pycore.as_of(scene.root_node.child_nodes[0].entity, PointCloud)
print(len(cloud.control_points), "points loaded")

# Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.save("cloud-out.xyz", FileFormat.XYZ)
{{< /highlight >}}
