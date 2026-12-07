---
title: Working with TriMesh
type: docs
weight: 30
url: /java/working-with-trimesh/
description: TriMesh is a memory-efficient triangle mesh with a fixed vertex layout - convert a Mesh into a TriMesh, read vertices back or dump them into a stream.
---

# **Working with TriMesh**

A `Mesh` stores control points and polygon lists — flexible, but with allocation-heavy bookkeeping. `TriMesh` is the alternative for triangle-only geometry: vertices live in a **fixed-layout byte buffer** described by a `VertexDeclaration`, with no per-vertex objects and no growth reallocation. It is the right structure for large static meshes and for streaming geometry into rendering or networking code.

## **Convert a Mesh to a TriMesh**

`TriMesh.fromMesh` triangulates the source mesh into a flat vertex buffer. With `useFloat` the positions are stored as 32-bit floats:

{{< highlight "java" >}}
Mesh srcMesh = new Box().toMesh();
TriMesh tri = TriMesh.fromMesh(srcMesh, true);
System.out.println(tri.getVerticesCount() + " vertices, " + tri.getIndicesCount()
        + " indices, " + tri.getVerticesSizeInBytes() + " bytes per vertex");
{{< /highlight >}}

## **Read Vertices Back**

Vertices are read field by field. The field is looked up in the `VertexDeclaration` by its semantic:

{{< highlight "java" >}}
VertexField positionField = null;
for (VertexField field : tri.getVertexDeclaration()) {
    if (field.getSemantic() == VertexFieldSemantic.POSITION) {
        positionField = field;
        break;
    }
}

for (var vtx : tri) {
    Vector4 position = vtx.readVector4(positionField);
    System.out.println("vertex at " + position);
    break; // read the first vertex only in this example
}

// or dump the raw vertex buffer into any stream
try (ByteArrayOutputStream out = new ByteArrayOutputStream()) {
    tri.writeVerticesTo(out);
    System.out.println(out.size() + " raw bytes");
}
{{< /highlight >}}

{{% alert color="primary" %}}

`TriMesh` is immutable once built — it cannot grow like `Mesh`. Use it after your geometry is final (typically right before export or render), and keep `Mesh` while you are still editing topology.

{{% /alert %}}

## **Rebuild from Raw Buffers**

`writeVerticesTo` and `getIntIndices` export a TriMesh's raw buffers; `TriMesh.fromRawData` reconstructs one from those buffers and a vertex declaration — the fast path for streaming or caching geometry without touching the `Mesh` class:

{{< highlight "java" >}}
// Tessellate a box into a TriMesh
TriMesh tri = TriMesh.fromMesh(new Box().toMesh(), true);

// Export the raw vertex and index buffers
byte[] vertices;
try (ByteArrayOutputStream ms = new ByteArrayOutputStream()) {
    tri.writeVerticesTo(ms);
    vertices = ms.toByteArray();
}
int[] indices = tri.getIntIndices();
System.out.println(vertices.length + " vertex bytes, " + indices.length + " indices");

// Rebuild the TriMesh from the raw buffers, using the same vertex declaration
TriMesh rebuilt = TriMesh.fromRawData(tri.getVertexDeclaration(), vertices, indices, false);
System.out.println("rebuilt: " + rebuilt.getVerticesCount() + " vertices, " + rebuilt.getIndicesCount() + " indices");
// rebuilt: 24 vertices, 36 indices

// The rebuilt mesh is a full entity - it saves like any other
new Scene(rebuilt).save("rebuilt.obj", FileFormat.WAVEFRONTOBJ);
{{< /highlight >}}
