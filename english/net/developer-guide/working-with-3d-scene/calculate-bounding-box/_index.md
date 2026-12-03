---
title: Calculate a Bounding Box
type: docs
weight: 30
url: /net/calculate-bounding-box/
description: Aspose.3D for .NET lets you calculate the bounding box of a node or an entity - the axis-aligned extent that frames the geometry, useful for framing cameras, culling and measuring models.
---

# **Calculate a Bounding Box**

A bounding box is the axis-aligned extent that frames a piece of geometry. Aspose.3D computes it from the entity's real geometry with `GetBoundingBox`, exposed by both `Entity` and `Node` — handy for auto-framing cameras, view culling or measuring a model:

{{< highlight "csharp" >}}
var scene = new Scene(new Box(4, 6, 8).ToMesh());
var node = scene.RootNode.ChildNodes[0];

BoundingBox bbox = node.GetBoundingBox();
Console.WriteLine("minimum : {0}", bbox.Minimum);
Console.WriteLine("maximum : {0}", bbox.Maximum);
Console.WriteLine("center  : {0}", bbox.Center);
Console.WriteLine("size    : {0}", bbox.Size);
{{< /highlight >}}

`GetBoundingBox` on a `Node` includes the node's own transform evaluation, so scaling or translating a node moves its box accordingly — calling it on the scene's root node gives you the extent of the whole scene:

{{< highlight "csharp" >}}
BoundingBox sceneBox = scene.RootNode.GetBoundingBox();
Console.WriteLine("scene center: {0}, scene size: {1}", sceneBox.Center, sceneBox.Size);
{{< /highlight >}}

The `BoundingBox` struct also exposes `Scale` — the absolute largest coordinate value of any contained point — and the `Extent` flag, which reports whether the box is `Null` (no geometry) or `Infinite`.
