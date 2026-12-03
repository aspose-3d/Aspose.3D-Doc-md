---
title: Calculate a Bounding Box
type: docs
weight: 45
url: /java/calculate-bounding-box/
description: Aspose.3D for Java lets you calculate the bounding box of a node or an entity - the axis-aligned extent that frames the geometry, useful for framing cameras, culling and measuring models.
---

# **Calculate a Bounding Box**

A bounding box is the axis-aligned extent that frames a piece of geometry. Aspose.3D computes it from the entity's real geometry with `getBoundingBox`, exposed by both `Entity` and `Node` — handy for auto-framing cameras, view culling or measuring a model:

{{< highlight "java" >}}
Scene scene = new Scene(new Box(4, 6, 8).toMesh());
Node node = scene.getRootNode().getChildNodes().get(0);

BoundingBox bbox = node.getBoundingBox();
System.out.println("minimum : " + bbox.getMinimum());
System.out.println("maximum : " + bbox.getMaximum());
System.out.println("center  : " + bbox.getCenter());
System.out.println("size    : " + bbox.getSize());
{{< /highlight >}}

`getBoundingBox` on a `Node` includes the node's own transform evaluation, so scaling or translating a node moves its box accordingly — calling it on the scene's root node gives you the extent of the whole scene:

{{< highlight "java" >}}
BoundingBox sceneBox = scene.getRootNode().getBoundingBox();
System.out.println("scene center: " + sceneBox.getCenter() + ", scene size: " + sceneBox.getSize());
{{< /highlight >}}

The `BoundingBox` struct also exposes `scale` — the absolute largest coordinate value of any contained point — and the `extent` flag, which reports whether the box is null (no geometry) or infinite.
