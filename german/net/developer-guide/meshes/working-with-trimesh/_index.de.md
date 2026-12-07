---
title: Arbeiten mit TriMesh
type: docs
weight: 60
url: /de/net/working-with-trimesh/
description: "TriMesh ist ein speichereffizientes Dreiecks-Mesh mit festem Vertex-Layout — wandeln Sie ein Mesh in ein TriMesh um, definieren Sie Ihre eigene Vertex-Deklaration, lesen Sie Vertices zurück oder geben Sie sie in einen Stream aus."
---

# **Arbeiten mit TriMesh**

Ein `Mesh` speichert Kontrollpunkte und Polygonlisten — flexibel, aber mit aufwendigen Allokationen. `TriMesh` ist die Alternative für rein dreieckige Geometrie: Die Vertices liegen in einem **Byte-Puffer mit festem Layout**, beschrieben durch eine `VertexDeclaration`, ohne Vertex-Objekte und ohne Re-Allokation beim Wachstum. Die richtige Struktur für große statische Meshes und zum Streamen von Geometrie in Rendering- oder Netzwerkcode.

## **Ein Mesh in ein TriMesh umwandeln**

`TriMesh.FromMesh` trianguliert das Quell-Mesh in einen flachen Vertex-Puffer. Mit `useFloat` werden die Positionen als 32-Bit-Floats gespeichert:

{{< highlight "csharp" >}}
Mesh srcMesh = new Box().ToMesh();
TriMesh tri = TriMesh.FromMesh(srcMesh, true);
Console.WriteLine("{0} vertices, {1} indices, {2} bytes per vertex",
    tri.VerticesCount, tri.IndicesCount, tri.VerticesSizeInBytes);
{{< /highlight >}}

## **Vertices zurücklesen**

Vertices werden feldweise gelesen. Das Feld wird über seine Semantik in der `VertexDeclaration` gesucht:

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

## **Eigenes Vertex-Layout definieren**

Eine `VertexDeclaration` lässt sich manuell mit `AddField` aufbauen oder deklarativ aus einem C#-`struct` ableiten, dessen Felder ein `SemanticAttribute` tragen. Eine struct-basierte Deklaration passt zum generischen `TriMesh<T>`, der die Vertices als stark typisierte Werte zurückgibt:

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

`TriMesh` ist nach dem Aufbau unveränderlich — es kann nicht wie `Mesh` wachsen. Verwenden Sie es, sobald die Geometrie fertig ist (typischerweise direkt vor Export oder Render), und behalten Sie `Mesh`, solange Sie noch die Topologie bearbeiten.

{{% /alert %}}

## **Aus Rohpuffern wieder aufbauen**

`WriteVerticesTo` und `IndicesToArray` exportieren die Rohpuffer eines TriMesh; `TriMesh.FromRawData` baut es aus diesen Puffern und einer Vertex-Deklaration wieder auf — der schnelle Weg, Geometrie zu streamen oder zu cachen, ohne die Klasse `Mesh` zu berühren:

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
