---
title: Beräkna en begränsningsruta
type: docs
weight: 30
url: /sv/net/calculate-bounding-box/
description: "Aspose.3D for .NET låter dig beräkna begränsningsrutan för en nod eller entitet — den axelorienterade utsträckning som ramar in geometrin, användbar för kamerabildning, culling och modellmätning."
---

# **Beräkna en begränsningsruta**

En begränsningsruta är den axelorienterade utsträckning som ramar in en geometri. Aspose.3D beräknar den från entitetens verkliga geometri med `GetBoundingBox`, exponerat av både `Entity` och `Node` — praktiskt för automatisk kamerabildning, frustum-culling och modellmätning:

{{< highlight "csharp" >}}
var scene = new Scene(new Box(4, 6, 8).ToMesh());
var node = scene.RootNode.ChildNodes[0];

BoundingBox bbox = node.GetBoundingBox();
Console.WriteLine("minimum : {0}", bbox.Minimum);
Console.WriteLine("maximum : {0}", bbox.Maximum);
Console.WriteLine("center  : {0}", bbox.Center);
Console.WriteLine("size    : {0}", bbox.Size);
{{< /highlight >}}

`GetBoundingBox` på en `Node` inkluderar nodens egen transformationsutvärdering — skalning eller förflyttning av en nod flyttar dess ruta därefter — anrop på scenens rot nod ger utsträckningen för hela scenen:

{{< highlight "csharp" >}}
BoundingBox sceneBox = scene.RootNode.GetBoundingBox();
Console.WriteLine("scene center: {0}, scene size: {1}", sceneBox.Center, sceneBox.Size);
{{< /highlight >}}

Strukturen `BoundingBox` exponerar också `Scale` — det absolut största koordinatvärdet för någon innehållen punkt — och flaggan `Extent`, som rapporterar om rutan är `Null` (ingen geometri) eller `Infinite`.
