---
title: Bounding Box berechnen
type: docs
weight: 30
url: /de/net/calculate-bounding-box/
description: "Aspose.3D for .NET ermöglicht die Berechnung der Bounding Box eines Knotens oder einer Entität — die achsenausgerichtete Ausdehnung, die die Geometrie umschließt; nützlich für Kamera-Framing, Culling und Modellvermessung."
---

# **Bounding Box berechnen**

Eine Bounding Box ist die achsenausgerichtete Ausdehnung, die eine Geometrie umschließt. Aspose.3D berechnet sie aus der tatsächlichen Geometrie der Entität mit `GetBoundingBox`, das sowohl `Entity` als auch `Node` bereitstellen — praktisch für automatisches Kamera-Framing, View-Frustum-Culling oder Modellvermessung:

{{< highlight "csharp" >}}
var scene = new Scene(new Box(4, 6, 8).ToMesh());
var node = scene.RootNode.ChildNodes[0];

BoundingBox bbox = node.GetBoundingBox();
Console.WriteLine("minimum : {0}", bbox.Minimum);
Console.WriteLine("maximum : {0}", bbox.Maximum);
Console.WriteLine("center  : {0}", bbox.Center);
Console.WriteLine("size    : {0}", bbox.Size);
{{< /highlight >}}

`GetBoundingBox` auf einem `Node` bezieht die eigene Transformationsauswertung des Knotens ein — Skalierung oder Verschiebung eines Knotens verschiebt daher auch seine Box; der Aufruf auf dem Wurzelknoten der Szene liefert die Ausdehnung der gesamten Szene:

{{< highlight "csharp" >}}
BoundingBox sceneBox = scene.RootNode.GetBoundingBox();
Console.WriteLine("scene center: {0}, scene size: {1}", sceneBox.Center, sceneBox.Size);
{{< /highlight >}}

Die Struktur `BoundingBox` stellt außerdem `Scale` — den absolut größten Koordinatenwert eines enthaltenen Punktes — und das Flag `Extent` bereit, das angibt, ob die Box `Null` (keine Geometrie) oder `Infinite` ist.
