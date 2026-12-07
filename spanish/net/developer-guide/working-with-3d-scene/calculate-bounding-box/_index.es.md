---
title: Calcular un cuadro delimitador
type: docs
weight: 30
url: /es/net/calculate-bounding-box/
description: "Aspose.3D for .NET permite calcular el cuadro delimitador de un nodo o una entidad — la extensión alineada con los ejes que enmarca la geometría, útil para encuadrar cámaras, descarte y medir modelos."
---

# **Calcular un cuadro delimitador**

Un cuadro delimitador es la extensión alineada con los ejes que enmarca una geometría. Aspose.3D lo calcula a partir de la geometría real de la entidad con `GetBoundingBox`, expuesto tanto por `Entity` como por `Node` — útil para encuadre automático de cámaras, descarte por visión y medición de modelos:

{{< highlight "csharp" >}}
var scene = new Scene(new Box(4, 6, 8).ToMesh());
var node = scene.RootNode.ChildNodes[0];

BoundingBox bbox = node.GetBoundingBox();
Console.WriteLine("minimum : {0}", bbox.Minimum);
Console.WriteLine("maximum : {0}", bbox.Maximum);
Console.WriteLine("center  : {0}", bbox.Center);
Console.WriteLine("size    : {0}", bbox.Size);
{{< /highlight >}}

`GetBoundingBox` en un `Node` incluye la evaluación de la propia transformación del nodo — escalar o trasladar un nodo mueve su cuadro en consecuencia — llamarlo en el nodo raíz de la escena da la extensión de toda la escena:

{{< highlight "csharp" >}}
BoundingBox sceneBox = scene.RootNode.GetBoundingBox();
Console.WriteLine("scene center: {0}, scene size: {1}", sceneBox.Center, sceneBox.Size);
{{< /highlight >}}

La estructura `BoundingBox` también expone `Scale` — el mayor valor de coordenada absoluta de cualquier punto contenido — y el indicador `Extent`, que informa si el cuadro es `Null` (sin geometría) o `Infinite`.
