---
title: Generate UV
type: docs
weight: 12
url: /nodejs-java/generate-uv/
description: Aspose.3D offers PolygonModifier class which exposes generateUV method, with which you can manually generate UV and associate it with the mesh. Following code snippet shows complete functionality to generate and associate it.
---

# **Generate UV**
Aspose.3D offers the `PolygonModifier` class which exposes the `generateUV` method, with which you can manually generate UV and associate it with the mesh. Following code snippet shows complete functionality to generate and associate it:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

var scene = new aspose.threed.Scene();
// since all primitive entities in Aspose.3D have built-in UV generation
// here we manually remove it to assume we have a mesh without UV data
var mesh = new aspose.threed.Box().toMesh();
mesh.getVertexElements().remove(mesh.getElement(aspose.threed.VertexElementType.UV));
// then we can manually generate UV for it
var uv = aspose.threed.PolygonModifier.generateUV(mesh);
// generated UV data is not associated with the mesh, we should manually do this
mesh.addElement(uv);
// put it to the scene
var node = scene.getRootNode().createChildNode(mesh);
// then save it
scene.save("Aspose.obj");
{{< /highlight >}}
