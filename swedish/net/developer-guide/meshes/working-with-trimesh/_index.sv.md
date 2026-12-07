---
title: Arbeta med TriMesh
type: docs
weight: 60
url: /sv/net/working-with-trimesh/
description: "TriMesh är ett minneseffektivt triangelmesh med fast vertexlayout — konvertera en Mesh till ett TriMesh, definiera din egen vertexdeklaration, läs tillbaka hörnen eller töm dem i en ström."
---

# **Arbeta med TriMesh**

En `Mesh` lagrar kontrollpunkter och polygonlistor — flexibelt, men med kostsamma allokeringar. `TriMesh` är alternativet för ren triangelgeometri: hörnen ligger i en **bytebuffert med fast layout** som beskrivs av en `VertexDeclaration`, utan per-hörn-objekt och utan omallokering vid tillväxt. Det är rätt struktur för stora statiska meshar och för att strömma geometri till renderings- eller nätverkskod.

## **Konvertera en Mesh till ett TriMesh**

`TriMesh.FromMesh` triangulerar källmeshen till en platt vertexbuffert. Med `useFloat` lagras positionerna som 32-bitars flyttal:

{{< highlight "csharp" >}}
Mesh srcMesh = new Box().ToMesh();
TriMesh tri = TriMesh.FromMesh(srcMesh, true);
Console.WriteLine("{0} vertices, {1} indices, {2} bytes per vertex",
    tri.VerticesCount, tri.IndicesCount, tri.VerticesSizeInBytes);
{{< /highlight >}}

## **Läsa tillbaka hörnen**

Hörnen läses fält för fält. Fältet slås upp i `VertexDeclaration` via dess semantik:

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

## **Definiera din egen vertexlayout**

En `VertexDeclaration` byggs för hand med `AddField` eller deklarativt från en C#-`struct` vars fält bär en `SemanticAttribute`. En struct-baserad deklaration paras med generiska `TriMesh<T>`, som returnerar hörnen som starkt typade värden:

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

`TriMesh` är oföränderlig när den väl byggts — den kan inte växa som `Mesh`. Använd den när geometrin är slutgiltig (typiskt precis före export eller render) och behåll `Mesh` medan du fortfarande redigerar topologin.

{{% /alert %}}

## **Bygga om från råa buffertar**

`WriteVerticesTo` och `IndicesToArray` exporterar en TriMesh:s råa buffertar; `TriMesh.FromRawData` bygger om en från dessa buffertar och en vertexdeklaration — den snabba vägen för att strömma eller cacha geometri utan att röra klassen `Mesh`:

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
