---
title: Проверка и оптимизация мешей
type: docs
weight: 30
url: /ru/net/validate-and-optimize-meshes/
description: "Aspose.3D for .NET может проверять, является ли меш многообразным, и оптимизировать использование памяти меша, устраняя дублирующиеся контрольные точки."
---

# **Проверка, является ли меш многообразным**
Меш является многообразным (manifold), когда каждое ребро разделяется ровно двумя полигонами — меш образует замкнутую водонепроницаемую поверхность. Некоторые операции, например булевы, требуют многообразных мешей в качестве операндов. Метод `Mesh.IsManifold()` выполняет такую проверку; результат не кэшируется и пересчитывается при каждом вызове:

{{< highlight "csharp" >}}
// Check if a mesh is manifold
var box = new Box(1, 1, 1).ToMesh();
Console.WriteLine("The box mesh is manifold: {0}", box.IsManifold());
{{< /highlight >}}

# **Оптимизация использования памяти меша**
Реальные модели, экспортированные из CAD- или DCC-инструментов, часто содержат дублирующиеся контрольные точки — одинаковые позиции вершин, сохранённые несколько раз. Метод `Mesh.Optimize()` устраняет дублирующиеся контрольные точки, снижая использование памяти меша:

{{< highlight "csharp" >}}
var box = new Box(1, 1, 1).ToMesh();
// Eliminate duplicated control points to reduce memory usage
var optimized = box.Optimize(true);
Console.WriteLine("The optimized mesh is manifold: {0}", optimized.IsManifold());

// Fine-tune the tolerances used when comparing control points
var fineTuned = box.Optimize(true, 1e-8f, 1e-9f, 1e-8f);
Console.WriteLine("Control points: {0}", fineTuned.ControlPoints.Count);
{{< /highlight >}}

Перегрузка с четырьмя параметрами позволяет указать допуски, используемые при сравнении контрольных точек, нормалей и UV-координат — вершины, расположенные ближе допуска, считаются идентичными и объединяются.
