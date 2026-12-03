---
title: Working with TriMesh
type: docs
weight: 70
url: /nodejs-java/working-with-trimesh/
description: TriMesh is a memory-efficient triangle mesh with a fixed vertex layout - convert a Mesh into a TriMesh, read vertices back or dump them into a stream.
---

# **Working with TriMesh**

A `Mesh` stores control points and polygon lists — flexible, but with allocation-heavy bookkeeping. `TriMesh` is the alternative for triangle-only geometry: vertices live in a **fixed-layout byte buffer** described by a `VertexDeclaration`, with no per-vertex objects and no growth reallocation. It is the right structure for large static meshes and for streaming geometry into rendering or networking code.

## **Convert a Mesh to a TriMesh**

`TriMesh.fromMesh` triangulates the source mesh into a flat vertex buffer. With `useFloat` the positions are stored as 32-bit floats:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

var srcMesh = new aspose.threed.Box().toMesh();
var tri = aspose.threed.TriMesh.fromMesh(srcMesh, true);
console.log(tri.getVerticesCount() + " vertices, " + tri.getIndicesCount()
        + " indices, " + tri.getVerticesSizeInBytes() + " bytes per vertex");
{{< /highlight >}}

## **Read Vertices Back**

Vertices are read field by field. The field is looked up in the `vertexDeclaration` by its semantic:

{{< highlight "java" >}}
var positionField = null;
var fields = tri.getVertexDeclaration().iterator();
while (fields.hasNext()) {
    var field = fields.next();
    if (field.getSemantic().equals(aspose.threed.VertexFieldSemantic.POSITION)) {
        positionField = field;
        break;
    }
}

var vertices = tri.iterator();
var vtx = vertices.next();
var position = vtx.readVector4(positionField);
console.log("vertex at " + position);
{{< /highlight >}}

{{% alert color="primary" %}}

`TriMesh` is immutable once built — it cannot grow like `Mesh`. Use it after your geometry is final (typically right before export or render), and keep `Mesh` while you are still editing topology.

{{% /alert %}}
