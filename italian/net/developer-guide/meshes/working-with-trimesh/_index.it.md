---
title: Lavorare con TriMesh
type: docs
weight: 60
url: /it/net/working-with-trimesh/
description: "TriMesh è un mesh triangolare efficiente in memoria con un layout vertici fisso — converti una Mesh in un TriMesh, definisci la tua dichiarazione dei vertici, rileggi i vertici o scaricali in uno stream."
---

# **Lavorare con TriMesh**

Un `Mesh` memorizza punti di controllo e liste di poligoni — flessibile, ma con allocazioni onerose. `TriMesh` è l'alternativa per la geometria esclusivamente triangolare: i vertici vivono in un **buffer di byte a layout fisso** descritto da una `VertexDeclaration`, senza oggetti per vertice e senza riallocazioni in crescendo. È la struttura giusta per mesh statiche grandi e per lo streaming della geometria verso il rendering o il codice di rete.

## **Convertire una Mesh in un TriMesh**

`TriMesh.FromMesh` triangola la mesh sorgente in un buffer vertici piatto. Con `useFloat` le posizioni sono memorizzate come float a 32 bit:

{{< highlight "csharp" >}}
Mesh srcMesh = new Box().ToMesh();
TriMesh tri = TriMesh.FromMesh(srcMesh, true);
Console.WriteLine("{0} vertices, {1} indices, {2} bytes per vertex",
    tri.VerticesCount, tri.IndicesCount, tri.VerticesSizeInBytes);
{{< /highlight >}}

## **Rileggere i vertici**

I vertici si leggono campo per campo. Il campo si cerca nella `VertexDeclaration` per la sua semantica:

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

## **Definire il proprio layout dei vertici**

Una `VertexDeclaration` si costruisce a mano con `AddField` o in modo dichiarativo da uno `struct` C# i cui campi portano una `SemanticAttribute`. Una dichiarazione basata su struct si abbina al `TriMesh<T>` generico, che restituisce i vertici come valori fortemente tipizzati:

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

`TriMesh` è immutabile una volta costruito — non può crescere come `Mesh`. Usalo quando la geometria è definitiva (tipicamente subito prima dell'export o del render) e conserva `Mesh` finché modifichi la topologia.

{{% /alert %}}

## **Ricostruire dai buffer grezzi**

`WriteVerticesTo` e `IndicesToArray` esportano i buffer grezzi di un TriMesh; `TriMesh.FromRawData` ne ricostruisce uno da quei buffer e da una dichiarazione dei vertici — la via rapida per lo streaming o il caching della geometria senza toccare la classe `Mesh`:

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
