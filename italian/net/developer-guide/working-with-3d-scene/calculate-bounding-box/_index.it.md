---
title: Calcolare il bounding box
type: docs
weight: 30
url: /it/net/calculate-bounding-box/
description: "Aspose.3D for .NET consente di calcolare il bounding box di un nodo o di un'entità — l'estensione allineata agli assi che incornicia la geometria, utile per inquadrare le telecamere, il culling e la misurazione dei modelli."
---

# **Calcolare il bounding box**

Un bounding box è l'estensione allineata agli assi che incornicia una geometria. Aspose.3D lo calcola dalla geometria reale dell'entità con `GetBoundingBox`, esposto da `Entity` e `Node` — utile per l'inquadratura automatica delle telecamere, il culling e la misurazione dei modelli:

{{< highlight "csharp" >}}
var scene = new Scene(new Box(4, 6, 8).ToMesh());
var node = scene.RootNode.ChildNodes[0];

BoundingBox bbox = node.GetBoundingBox();
Console.WriteLine("minimum : {0}", bbox.Minimum);
Console.WriteLine("maximum : {0}", bbox.Maximum);
Console.WriteLine("center  : {0}", bbox.Center);
Console.WriteLine("size    : {0}", bbox.Size);
{{< /highlight >}}

`GetBoundingBox` su un `Node` include la valutazione della trasformazione propria del nodo — scalare o traslare un nodo sposta di conseguenza il suo box — chiamarlo sul nodo radice della scena fornisce l'estensione dell'intera scena:

{{< highlight "csharp" >}}
BoundingBox sceneBox = scene.RootNode.GetBoundingBox();
Console.WriteLine("scene center: {0}, scene size: {1}", sceneBox.Center, sceneBox.Size);
{{< /highlight >}}

La struttura `BoundingBox` espone anche `Scale` — il valore di coordinata assoluto più grande di qualsiasi punto contenuto — e il flag `Extent`, che indica se il box è `Null` (nessuna geometria) o `Infinite`.
