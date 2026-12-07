---
title: Working with TriMesh
type: docs
weight: 60
url: /net/working-with-trimesh/
description: TriMesh is a memory-efficient triangle mesh with a fixed vertex layout - convert a Mesh into a TriMesh, define your own vertex declaration, read vertices back or dump them into a stream.
---

# **Working with TriMesh**

A `Mesh` stores control points and polygon lists — flexible, but with allocation-heavy bookkeeping. `TriMesh` is the alternative for triangle-only geometry: vertices live in a **fixed-layout byte buffer** described by a `VertexDeclaration`, with no per-vertex objects and no growth reallocation. It is the right structure for large static meshes and for streaming geometry into rendering or networking code.

## **Convert a Mesh to a TriMesh**

`TriMesh.FromMesh` triangulates the source mesh into a flat vertex buffer. With `useFloat` the positions are stored as 32-bit floats:

{{< highlight "csharp" >}}
using Aspose.ThreeD.Entities;

Mesh srcMesh = new Box().ToMesh();
TriMesh tri = TriMesh.FromMesh(srcMesh, true);
Console.WriteLine("{0} vertices, {1} indices, {2} bytes per vertex",
    tri.VerticesCount, tri.IndicesCount, tri.VerticesSizeInBytes);
{{< /highlight >}}

## **Read Vertices Back**

Vertices are read field by field. The field is looked up in the `VertexDeclaration` by its semantic:

{{< highlight "csharp" >}}
using System.Linq;
using Aspose.ThreeD.Utilities;

foreach (var vtx in tri)
{
    var position = vtx.ReadVector4(
        tri.VertexDeclaration.First(f => f.Semantic == VertexFieldSemantic.Position));
    Console.WriteLine("vertex at {0}", position);
    break; // read the first vertex only in this example
}

// or dump the raw vertex buffer into any stream
using (var ms = new System.IO.MemoryStream())
{
    tri.WriteVerticesTo(ms);
    Console.WriteLine("{0} raw bytes", ms.Length);
}
{{< /highlight >}}

## **Define Your Own Vertex Layout**

`VertexDeclaration` can be built by hand with `AddField`, or declaratively from a C# `struct` whose fields carry a `SemanticAttribute`. A struct-based declaration pairs with the generic `TriMesh<T>`, which can hand you the vertices back as strongly typed values:

{{< highlight "csharp" >}}
using Aspose.ThreeD.Entities;
using Aspose.ThreeD.Utilities;

var mesh = new Box().ToMesh();

// TriMesh<T> derives the vertex declaration from the struct's fields
TriMesh<MyVertex> typed = TriMesh<MyVertex>.FromMesh(mesh);
Console.WriteLine("{0} fields, declaration size {1} bytes",
    typed.VertexDeclaration.Count, typed.VertexDeclaration.Size);

MyVertex[] vertices = typed.VerticesToTypedArray();
Console.WriteLine("first vertex position: {0}", vertices[0].position);

struct MyVertex
{
    [SemanticAttribute(VertexFieldSemantic.Position)]
    public FVector3 position;
    [SemanticAttribute(VertexFieldSemantic.Normal)]
    public FVector3 normal;
}
{{< /highlight >}}

{{% alert color="primary" %}}

`TriMesh` is immutable once built — it cannot grow like `Mesh`. Use it after your geometry is final (typically right before export or render), and keep `Mesh` while you are still editing topology.

{{% /alert %}}

## **Rebuild from Raw Buffers**

`WriteVerticesTo` and `IndicesToArray` export a TriMesh's raw buffers; `TriMesh.FromRawData` reconstructs one from those buffers and a vertex declaration — the fast path for streaming or caching geometry without touching the `Mesh` class:

{{< highlight "csharp" >}}
// Tessellate a box into a TriMesh
var tri = TriMesh.FromMesh(new Box().ToMesh(), true);

// Export the raw vertex and index buffers
byte[] vertices;
using (var ms = new System.IO.MemoryStream())
{
    tri.WriteVerticesTo(ms);
    vertices = ms.ToArray();
}
tri.IndicesToArray(out int[] indices);
Console.WriteLine("raw buffers: {0} vertex bytes, {1} indices", vertices.Length, indices.Length);

// Rebuild the TriMesh from the raw buffers, using the same vertex declaration
var rebuilt = TriMesh.FromRawData(tri.VertexDeclaration, vertices, indices, false);
Console.WriteLine("rebuilt: {0} vertices, {1} indices", rebuilt.VerticesCount, rebuilt.IndicesCount);
// rebuilt: 24 vertices, 36 indices

// The rebuilt mesh is a full entity - it saves like any other
new Scene(rebuilt).Save("rebuilt.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}
