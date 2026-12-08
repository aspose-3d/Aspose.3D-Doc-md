---
title: Работа с PointCloud
type: docs
weight: 150
url: /ru/python-net/working-with-pointcloud/
description: "Aspose.3D for Python via .NET позволяет кодировать и декодировать меши и облака точек с помощью Google Draco и PLY, преобразовывать меш в облако точек и экспортировать всю 3D-сцену как облако точек."
---

# **Работа с PointCloud**

Облако точек хранит 3D-позиции без какой-либо топологии — ни ребер, ни граней, только точки. Aspose.3D представляет их сущностью `PointCloud` (подкласс `Geometry`, хранящий только контрольные точки и вершинные элементы) и умеет и создавать, и читать их через форматы Google Draco и PLY.

`FileFormat.DRACO` и `FileFormat.PLY` работают непосредственно с сущностью, поэтому меш можно закодировать или декодировать без построения `Scene`.

## **Кодирование меша в файл Draco**

Этот пример кодирует меш сферы напрямую в файл Draco, без построения сцены:

{{< highlight "python" >}}
from aspose.threed import FileFormat
from aspose.threed.entities import Sphere
from aspose.threed.formats import DracoSaveOptions

FileFormat.DRACO.encode(Sphere(), "Sphere.drc", DracoSaveOptions())
{{< /highlight >}}

## **Декодирование меша из файла Draco**

Этот пример декодирует меш из файла Draco напрямую, без построения сцены:

{{< highlight "python" >}}
mesh = FileFormat.DRACO.decode("Sphere.drc")
{{< /highlight >}}

Декодирование всегда возвращает `Mesh` — в том числе для Draco-файлов, записанных как облака точек, поэтому не обрабатывайте результат как `PointCloud`.

## **Кодирование меша как облака точек в Draco**

Установите флаг `point_cloud` на `DracoSaveOptions`, чтобы сэмплировать поверхность сущности и записать результат как облако точек:

{{< highlight "python" >}}
opt = DracoSaveOptions()
opt.point_cloud = True
FileFormat.DRACO.encode(Sphere(), "SpherePointCloud.drc", opt)
{{< /highlight >}}

## **Кодирование меша в файл PLY**

{{< highlight "python" >}}
from aspose.threed.formats import PlySaveOptions

FileFormat.PLY.encode(Sphere(), "Sphere.ply", PlySaveOptions())
{{< /highlight >}}

## **Декодирование меша из файла PLY**

{{< highlight "python" >}}
mesh = FileFormat.PLY.decode("Sphere.ply")
{{< /highlight >}}

## **Экспорт меша в PLY как облако точек**

Установите флаг `point_cloud` на `PlySaveOptions`, чтобы записать сущность как облако точек, а не триангулированную поверхность:

{{< highlight "python" >}}
opt = PlySaveOptions()
opt.point_cloud = True
FileFormat.PLY.encode(Sphere(), "SpherePointCloud.ply", opt)
{{< /highlight >}}

## **Преобразование меша в облако точек**

Метод `PointCloud.from_geometry` создает `PointCloud` из любой геометрии. С аргументом плотности треугольники меша сэмплируются — плотность означает число точек, создаваемых на единичный треугольник, где единичный треугольник — это треугольник с наибольшей площадью в меше. Этот пример преобразует меш-коробку в облако из 84 сэмплированных точек и экспортирует его в OBJ как облако точек:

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

## **Экспорт 3D-сцены как облака точек**

Целую сцену можно экспортировать как облако точек через свойство `point_cloud` у `ObjSaveOptions` — поверхность каждой сущности сэмплируется в точки:

{{< highlight "python" >}}
scene = Scene(Sphere())
opt = ObjSaveOptions()
opt.point_cloud = True
scene.save("ScenePointCloud.obj", opt)
{{< /highlight >}}

## **Импорт облака точек из XYZ-файлов**

Формат XYZ хранит одну строку `x y z` на точку — это распространенный формат обмена для лазерных сканирований. Aspose.3D загружает XYZ-файл напрямую в сущность `PointCloud` и может сохранить ее обратно:

{{< highlight "python" >}}
from aspose import pycore

# Load a point cloud from an XYZ file
scene = Scene.from_file("cloud.xyz")
cloud = pycore.as_of(scene.root_node.child_nodes[0].entity, PointCloud)
print(len(cloud.control_points), "points loaded")

# Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.save("cloud-out.xyz", FileFormat.XYZ)
{{< /highlight >}}
