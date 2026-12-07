---
title: 计算包围盒
type: docs
weight: 30
url: /zh/net/calculate-bounding-box/
description: "Aspose.3D for .NET 允许您计算节点或实体的包围盒——框住几何体的轴对齐范围,可用于取景相机、剔除和测量模型。"
---

# **计算包围盒**

包围盒是框住一段几何体的轴对齐范围。Aspose.3D 通过 `GetBoundingBox` 从实体的真实几何体计算它,`Entity` 和 `Node` 都暴露了该方法——可用于相机自动取景、视锥剔除或测量模型:

{{< highlight "csharp" >}}
var scene = new Scene(new Box(4, 6, 8).ToMesh());
var node = scene.RootNode.ChildNodes[0];

BoundingBox bbox = node.GetBoundingBox();
Console.WriteLine("minimum : {0}", bbox.Minimum);
Console.WriteLine("maximum : {0}", bbox.Maximum);
Console.WriteLine("center  : {0}", bbox.Center);
Console.WriteLine("size    : {0}", bbox.Size);
{{< /highlight >}}

对 `Node` 调用 `GetBoundingBox` 会包含节点自身的变换评估,因此缩放或平移节点会相应移动其包围盒——对场景根节点调用则得到整个场景的范围:

{{< highlight "csharp" >}}
BoundingBox sceneBox = scene.RootNode.GetBoundingBox();
Console.WriteLine("scene center: {0}, scene size: {1}", sceneBox.Center, sceneBox.Size);
{{< /highlight >}}

`BoundingBox` 结构体还暴露 `Scale`(所包含点的绝对最大坐标值)和 `Extent` 标志,后者报告包围盒是 `Null`(无几何体)还是 `Infinite`。
