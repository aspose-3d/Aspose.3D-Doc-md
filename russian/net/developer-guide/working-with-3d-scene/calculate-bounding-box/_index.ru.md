---
title: Вычисление ограничивающего параллелепипеда
type: docs
weight: 30
url: /ru/net/calculate-bounding-box/
description: "Aspose.3D for .NET позволяет вычислить ограничивающий параллелепипед узла или сущности — выровненную по осям область, охватывающую геометрию; полезно для наведения камер, отсечения и измерения моделей."
---

# **Вычисление ограничивающего параллелепипеда**

Ограничивающий параллелепипед — это выровненная по осям область, охватывающая геометрию. Aspose.3D вычисляет её по реальной геометрии сущности методом `GetBoundingBox`, доступным и у `Entity`, и у `Node` — это удобно для автоматического наведения камер, отсечения по виду или измерения модели:

{{< highlight "csharp" >}}
var scene = new Scene(new Box(4, 6, 8).ToMesh());
var node = scene.RootNode.ChildNodes[0];

BoundingBox bbox = node.GetBoundingBox();
Console.WriteLine("minimum : {0}", bbox.Minimum);
Console.WriteLine("maximum : {0}", bbox.Maximum);
Console.WriteLine("center  : {0}", bbox.Center);
Console.WriteLine("size    : {0}", bbox.Size);
{{< /highlight >}}

`GetBoundingBox` на `Node` учитывает собственное преобразование узла, поэтому масштабирование или перемещение узла соответственно сдвигает его параллелепипед — вызов на корневом узле сцены даёт область всей сцены:

{{< highlight "csharp" >}}
BoundingBox sceneBox = scene.RootNode.GetBoundingBox();
Console.WriteLine("scene center: {0}, scene size: {1}", sceneBox.Center, sceneBox.Size);
{{< /highlight >}}

Структура `BoundingBox` также предоставляет `Scale` — абсолютное наибольшее координатное значение любой содержащейся точки — и флаг `Extent`, сообщающий, является ли область `Null` (нет геометрии) или `Infinite`.
