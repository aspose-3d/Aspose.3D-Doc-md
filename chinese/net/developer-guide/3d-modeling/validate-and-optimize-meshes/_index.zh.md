---
title: 验证和优化网格
type: docs
weight: 30
url: /zh/net/validate-and-optimize-meshes/
description: "Aspose.3D for .NET 可以检查网格是否为流形网格，并通过消除重复控制点来优化网格的内存使用。"
---

# **检查网格是否为流形**
当每条边恰好被两个多边形共享时，网格是流形的——网格形成封闭、水密的曲面。若干操作（如布尔运算）要求操作数为流形网格。`Mesh.IsManifold()` 方法用于检查这一点，结果不会缓存，每次调用都会重新计算：

{{< highlight "csharp" >}}
// Check if a mesh is manifold
var box = new Box(1, 1, 1).ToMesh();
Console.WriteLine("The box mesh is manifold: {0}", box.IsManifold());
{{< /highlight >}}

# **优化网格的内存使用**
从 CAD 或 DCC 工具导出的真实模型通常包含重复的控制点——相同的顶点位置被存储多次。`Mesh.Optimize()` 方法消除重复控制点以减少网格的内存使用：

{{< highlight "csharp" >}}
var box = new Box(1, 1, 1).ToMesh();
// Eliminate duplicated control points to reduce memory usage
var optimized = box.Optimize(true);
Console.WriteLine("The optimized mesh is manifold: {0}", optimized.IsManifold());

// Fine-tune the tolerances used when comparing control points
var fineTuned = box.Optimize(true, 1e-8f, 1e-9f, 1e-8f);
Console.WriteLine("Control points: {0}", fineTuned.ControlPoints.Count);
{{< /highlight >}}

带四个参数的重载允许您指定比较控制点、法线和 UV 坐标时使用的容差——距离小于容差的顶点被视为相同并被合并。
