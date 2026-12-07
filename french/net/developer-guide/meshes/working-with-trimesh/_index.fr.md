---
title: Travailler avec TriMesh
type: docs
weight: 60
url: /fr/net/working-with-trimesh/
description: "TriMesh est un maillage triangulaire économe en mémoire à disposition de sommets fixe — convertissez un Mesh en TriMesh, définissez votre propre déclaration de sommets, relisez les sommets ou déversez-les dans un flux."
---

# **Travailler avec TriMesh**

Un `Mesh` stocke des points de contrôle et des listes de polygones — flexible, mais avec des allocations coûteuses. `TriMesh` est l'alternative pour la géométrie triangulaire pure : les sommets vivent dans un **tampon d'octets à disposition fixe** décrit par une `VertexDeclaration`, sans objets par sommet ni réallocation à l'agrandissement. C'est la bonne structure pour les grands maillages statiques et pour diffuser de la géométrie vers le rendu ou le réseau.

## **Convertir un Mesh en TriMesh**

`TriMesh.FromMesh` triangule le maillage source dans un tampon de sommets plat. Avec `useFloat`, les positions sont stockées en flottants 32 bits :

{{< highlight "csharp" >}}
Mesh srcMesh = new Box().ToMesh();
TriMesh tri = TriMesh.FromMesh(srcMesh, true);
Console.WriteLine("{0} vertices, {1} indices, {2} bytes per vertex",
    tri.VerticesCount, tri.IndicesCount, tri.VerticesSizeInBytes);
{{< /highlight >}}

## **Relire les sommets**

Les sommets se lisent champ par champ. Le champ se recherche dans la `VertexDeclaration` par sa sémantique :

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

## **Définir votre propre disposition de sommets**

Une `VertexDeclaration` se construit à la main avec `AddField`, ou de façon déclarative depuis une `struct` C# dont les champs portent une `SemanticAttribute`. Une déclaration basée sur struct s'utilise avec le `TriMesh<T>` générique, qui restitue les sommets en valeurs fortement typées :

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

`TriMesh` est immuable une fois construit — il ne peut pas croître comme `Mesh`. Utilisez-le une fois la géométrie finalisée (typiquement juste avant l'export ou le rendu), et gardez `Mesh` tant que vous modifiez la topologie.

{{% /alert %}}

## **Reconstruire depuis des tampons bruts**

`WriteVerticesTo` et `IndicesToArray` exportent les tampons bruts d'un TriMesh ; `TriMesh.FromRawData` en reconstruit un à partir de ces tampons et d'une déclaration de sommets — la voie rapide pour diffuser ou mettre en cache la géométrie sans toucher à la classe `Mesh` :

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
