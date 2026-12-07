---
title: Trabajar con TriMesh
type: docs
weight: 60
url: /es/net/working-with-trimesh/
description: "TriMesh es una malla triangular eficiente en memoria con un diseño de vértices fijo — convierta una Mesh en un TriMesh, defina su propia declaración de vértices, lea los vértices o expórtelos a un flujo."
---

# **Trabajar con TriMesh**

Una `Mesh` almacena puntos de control y listas de polígonos — flexible, pero con asignaciones costosas. `TriMesh` es la alternativa para geometría puramente triangular: los vértices viven en un **búfer de bytes de diseño fijo** descrito por una `VertexDeclaration`, sin objetos por vértice ni reasignaciones al crecer. Es la estructura adecuada para mallas estáticas grandes y para transmitir geometría al renderizado o al código de red.

## **Convertir una Mesh en un TriMesh**

`TriMesh.FromMesh` triangula la malla de origen en un búfer de vértices plano. Con `useFloat` las posiciones se almacenan como flotantes de 32 bits:

{{< highlight "csharp" >}}
Mesh srcMesh = new Box().ToMesh();
TriMesh tri = TriMesh.FromMesh(srcMesh, true);
Console.WriteLine("{0} vertices, {1} indices, {2} bytes per vertex",
    tri.VerticesCount, tri.IndicesCount, tri.VerticesSizeInBytes);
{{< /highlight >}}

## **Leer los vértices**

Los vértices se leen campo a campo. El campo se busca en la `VertexDeclaration` por su semántica:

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

## **Definir su propio diseño de vértices**

Una `VertexDeclaration` se construye a mano con `AddField` o de forma declarativa desde una `struct` de C# cuyos campos llevan un `SemanticAttribute`. Una declaración basada en struct se combina con el `TriMesh<T>` genérico, que devuelve los vértices como valores fuertemente tipados:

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

`TriMesh` es inmutable una vez construido — no puede crecer como `Mesh`. Úselo cuando la geometría esté finalizada (normalmente justo antes de exportar o renderizar) y conserve `Mesh` mientras siga editando la topología.

{{% /alert %}}

## **Reconstruir desde búferes crudos**

`WriteVerticesTo` e `IndicesToArray` exportan los búferes crudos de un TriMesh; `TriMesh.FromRawData` reconstruye uno a partir de esos búferes y una declaración de vértices — la vía rápida para transmitir o almacenar en caché la geometría sin tocar la clase `Mesh`:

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
