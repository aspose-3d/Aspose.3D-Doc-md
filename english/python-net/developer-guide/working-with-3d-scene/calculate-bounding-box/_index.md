---
title: Calculate a Bounding Box
type: docs
weight: 30
url: /python-net/calculate-bounding-box/
description: Aspose.3D for Python via .NET lets you calculate the bounding box of a node or an entity - the axis-aligned extent that frames the geometry, useful for framing cameras, culling and measuring models.
---

# **Calculate a Bounding Box**

A bounding box is the axis-aligned extent that frames a piece of geometry. Aspose.3D computes it from the entity's real geometry with `get_bounding_box`, exposed by both entities and nodes — handy for auto-framing cameras, view culling or measuring a model:

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Box

scene = Scene(Box(4.0, 6.0, 8.0).to_mesh())
node = scene.root_node.child_nodes[0]

bbox = node.get_bounding_box()
print("minimum :", bbox.minimum)
print("maximum :", bbox.maximum)
print("center  :", bbox.center)
print("size    :", bbox.size)
{{< /highlight >}}

`get_bounding_box` on a `Node` includes the node's own transform evaluation, so scaling or translating a node moves its box accordingly — calling it on the scene's root node gives you the extent of the whole scene:

{{< highlight "python" >}}
scene_box = scene.root_node.get_bounding_box()
print("scene center:", scene_box.center, ", scene size:", scene_box.size)
{{< /highlight >}}

The `BoundingBox` struct also exposes `scale` — the absolute largest coordinate value of any contained point — and the `extent` flag, which reports whether the box is null (no geometry) or infinite.
