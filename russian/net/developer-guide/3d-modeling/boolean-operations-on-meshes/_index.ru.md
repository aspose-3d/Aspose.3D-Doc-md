---
title: Булевы операции над мешами
type: docs
weight: 20
url: /ru/net/boolean-operations-on-meshes/
description: "Aspose.3D for .NET может выполнять булевы операции над мешами — объединение, пересечение и вычитание — а также разрезать меши полупространством."
---

{% alert color="primary" %}

Эта функция поддерживается в версии 25.3 или новее.

{% /alert %}
# **Булевы операции над мешами**
Aspose.3D for .NET позволяет применять булевы операции к мешам через класс `BooleanOperator`. Поддерживаемые виды операций определяются перечислением `BooleanOperation`:

- `ADD` — объединение двух мешей
- `INTERSECT` — общий объём двух мешей
- `SUB` — первый меш минус второй меш

Каждый операнд булевой операции может быть экземпляром `Node`, любой сущности, реализующей `IMeshConvertible` (например `Mesh`), или `HalfSpace`. Для двух обычных мешей статический метод `Mesh.DoBoolean` применяет операцию напрямую, принимая матрицу преобразования для каждого операнда.

{% alert color="primary" %}

Булевы операции требуют многообразных (manifold) мешей. Проверить меш можно методом `Mesh.IsManifold()` перед выполнением операции, см. [проверка и оптимизация мешей](/3d/ru/net/validate-and-optimize-meshes/).

{% /alert %}
# **Объединение двух пересекающихся мешей**
Этот пример кода вычисляет объединение двух пересекающихся мешей-параллелепипедов:

{{< highlight "csharp" >}}
// Create two overlapping box meshes
var a = new Box(1, 1, 1).ToMesh();
var b = new Box(1, 1, 1).ToMesh();
// Translate the second box by (0.25, 0, 0) so the two boxes overlap
var transform = new Matrix4(
    1, 0, 0, 0,
    0, 1, 0, 0,
    0, 0, 1, 0,
    0.25, 0, 0, 1);
// Union of the two boxes
var union = Mesh.DoBoolean(BooleanOperation.Add, a, transform, b, null);
Console.WriteLine("The union mesh has {0} polygons", union.PolygonCount);
{{< /highlight >}}

# **Разрез меша полупространством**
`HalfSpace` представляет бесконечное пространство, разделённое плоскостью, и определяется его `Normal` и `Position` на плоскости. Разрез меша полупространством сохраняет часть меша на положительной стороне плоскости — той, куда указывает нормаль. Используйте операцию `BooleanOperation.Sub` с операндом `HalfSpace`:

{{< highlight "csharp" >}}
// Create a scene with a box mesh
var scene = new Scene();
var boxNode = scene.RootNode.CreateChildNode("box", new Box(2, 2, 2).ToMesh());
// Define a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
var halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));
// Cut the box, this keeps the part of the box above z = 0.5
var op = new BooleanOperator();
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh cut = op.ToMesh();
Console.WriteLine("The cut mesh has {0} polygons", cut.PolygonCount);
{{< /highlight >}}
