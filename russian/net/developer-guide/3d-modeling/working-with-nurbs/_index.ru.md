---
title: Работа с NURBS
type: docs
weight: 46
url: /ru/net/working-with-nurbs/
description: "Aspose.3D for .NET позволяет строить NURBS-кривые и поверхности — неоднородные рациональные B-сплайны — и тесселлировать NURBS-поверхность в полигональный меш для экспорта."
---

# **Работа с NURBS**

NURBS (неоднородные рациональные B-сплайны) — стандартный способ представления криволинейной геометрии в CAD-системах. Aspose.3D моделирует их сущностями `NurbsCurve` и `NurbsSurface` — контрольные точки, узловой вектор и порядок на направление — и умеет тесселлировать NURBS-поверхность в полигональный меш для форматов, хранящих только треугольники.

## **Построение NURBS-поверхности**

Поверхности нужны два направления (`U` и `V`), каждое со степенью, количеством контрольных точек и узловым вектором, плюс сетка контрольных точек, хранящаяся по строкам. Этот пример строит сетку 3×3 с поднятой средней точкой, образующей холм:

{{< highlight "csharp" >}}
NurbsSurface surface = new NurbsSurface();
surface.U.Degree = 2;
surface.U.Count = 3;
foreach (var k in new double[] { 0, 0, 0, 1, 1, 1 }) surface.U.KnotVectors.Add(k);
surface.V.Degree = 2;
surface.V.Count = 3;
foreach (var k in new double[] { 0, 0, 0, 1, 1, 1 }) surface.V.KnotVectors.Add(k);

// The 3x3 control point grid, raised in the middle to form a hill
for (int i = 0; i < 3; i++)
    for (int j = 0; j < 3; j++)
        surface.ControlPoints.Add(new Vector4(i * 4 - 4, (i == 1 && j == 1) ? 3 : 0, j * 4 - 4, 1));
{{< /highlight >}}

{{% alert color="primary" %}}

Предоставляйте узловой вектор в **развёрнутой форме** (одна запись на повтор, длина = число контрольных точек + порядок). Форма «уникальный узел + кратность», используемая файлами STEP/IFC, сейчас приводит `ToMesh()` к сбою вместо автоматического разворота.

{{% /alert %}}

## **Тесселляция NURBS-поверхности в меш**

`ToMesh` сэмплирует поверхность по её валидному узловому домену и создаёт полигональный меш — результат экспортируется в любой полигональный формат:

{{< highlight "csharp" >}}
Mesh mesh = surface.ToMesh();
Console.WriteLine("mesh: {0} control points, {1} polygons", mesh.ControlPoints.Count, mesh.Polygons.Count);
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.Save("nurbs.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}

Сцена также сохраняет саму сущность `NurbsSurface` — форматы, понимающие NURBS (например FBX), хранят точную криволинейную поверхность.

## **NURBS-кривые**

`NurbsCurve` следует той же схеме для одномерной геометрии — контрольные точки, степень и узловой вектор. Кривые проходят цикл через FBX:

{{< highlight "csharp" >}}
NurbsCurve curve = new NurbsCurve();
curve.Degree = 2;
for (int i = 0; i < 4; i++)
    curve.ControlPoints.Add(new Vector4(i * 3, Math.Sin(i * Math.PI / 3), 0, 1));
foreach (var k in new double[] { 0, 0, 0, 1, 1, 1, 2, 2, 2 }) curve.KnotVectors.Add(k);

var scene = new Scene(curve);
scene.Save("nurbs-curve.fbx", FileFormat.FBX7400ASCII);

// the curve reloads as a NurbsCurve, not as a tessellated mesh
var back = Scene.FromFile("nurbs-curve.fbx");
Console.WriteLine(back.RootNode.ChildNodes[0].Entity.GetType().Name); // NurbsCurve
{{< /highlight >}}
