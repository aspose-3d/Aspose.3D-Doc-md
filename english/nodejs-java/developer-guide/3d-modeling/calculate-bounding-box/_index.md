---
title: Calculate a Bounding Box
type: docs
weight: 45
url: /nodejs-java/calculate-bounding-box/
description: Aspose.3D lets you calculate the bounding box of a node or an entity - the axis-aligned extent that frames the geometry, useful for framing cameras, culling and measuring models.
---

# **Calculate a Bounding Box**

A bounding box is the axis-aligned extent that frames a piece of geometry. Aspose.3D computes it from the entity's real geometry with `getBoundingBox`, exposed by both entities and nodes — handy for auto-framing cameras, view culling or measuring a model:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

var scene = new aspose.threed.Scene(new aspose.threed.Box(4, 6, 8).toMesh());
var node = scene.getRootNode().getChildNodes().get(0);

var bbox = node.getBoundingBox();
console.log("minimum : " + bbox.getMinimum().toString());
console.log("maximum : " + bbox.getMaximum().toString());
console.log("center  : " + bbox.getCenter().toString());
console.log("size    : " + bbox.getSize().toString());
{{< /highlight >}}

`getBoundingBox` on a `Node` includes the node's own transform evaluation, so scaling or translating a node moves its box accordingly — calling it on the scene's root node gives you the extent of the whole scene:

{{< highlight "java" >}}
var sceneBox = scene.getRootNode().getBoundingBox();
console.log("scene center: " + sceneBox.getCenter().toString() + ", scene size: " + sceneBox.getSize().toString());
{{< /highlight >}}

The `BoundingBox` struct also exposes `scale` — the absolute largest coordinate value of any contained point — and the `extent` flag, which reports whether the box is null (no geometry) or infinite.
