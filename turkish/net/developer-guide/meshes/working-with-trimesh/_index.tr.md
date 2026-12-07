---
title: TriMesh ile çalışma
type: docs
weight: 60
url: /tr/net/working-with-trimesh/
description: "TriMesh, sabit vertex düzenine sahip bellek açısından verimli bir üçgen ağdır — bir Mesh'i TriMesh'e dönüştürün, kendi vertex bildiriminizi tanımlayın, köşeleri geri okuyun veya bir akışa dökün."
---

# **TriMesh ile çalışma**

Bir `Mesh`, kontrol noktalarını ve çokgen listelerini depolar — esnektir, ancak tahsis maliyeti yüksektir. `TriMesh`, yalnızca üçgen geometri için alternatiftir: köşeler, bir `VertexDeclaration` ile tanımlanan **sabit düzenli bir bayt tamponunda** yaşar; köşe başına nesne yoktur ve büyüme halinde yeniden tahsis yoktur. Büyük statik ağlar ve geometriyi render veya ağ koduna akıtma için doğru yapıdır.

## **Bir Mesh'i TriMesh'e dönüştürme**

`TriMesh.FromMesh`, kaynak ağı düz bir köşe tamponuna üçgenler. `useFloat` ile konumlar 32-bit float olarak depolanır:

{{< highlight "csharp" >}}
Mesh srcMesh = new Box().ToMesh();
TriMesh tri = TriMesh.FromMesh(srcMesh, true);
Console.WriteLine("{0} vertices, {1} indices, {2} bytes per vertex",
    tri.VerticesCount, tri.IndicesCount, tri.VerticesSizeInBytes);
{{< /highlight >}}

## **Köşeleri geri okuma**

Köşeler alan alan okunur. Alan, `VertexDeclaration` içinde semantiğine göre aranır:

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

## **Kendi vertex düzeninizi tanımlama**

Bir `VertexDeclaration`, `AddField` ile elle veya alanları `SemanticAttribute` taşıyan bir C# `struct`'ından bildirimsel olarak oluşturulabilir. Struct tabanlı bir bildirim, köşeleri güçlü tipli değerler olarak döndüren genel `TriMesh<T>` ile eşleşir:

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

`TriMesh` bir kez oluşturulduktan sonra değişmezdir — `Mesh` gibi büyüyemez. Geometriniz kesinleştiğinde kullanın (tipik olarak dışa aktarma veya render'dan hemen önce) ve topolojiyi hâlâ düzenlerken `Mesh` ile devam edin.

{{% /alert %}}

## **Ham tamponlardan yeniden inşa etme**

`WriteVerticesTo` ve `IndicesToArray`, bir TriMesh'in ham tamponlarını dışa aktarır; `TriMesh.FromRawData`, aynı vertex bildirimiyle bu tamponlardan birini yeniden inşa eder — `Mesh` sınıfına dokunmadan geometriyi akıtmanın veya önbelleklemenin hızlı yoludur:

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
