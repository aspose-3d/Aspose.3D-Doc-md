---
title: 使用 TriMesh
type: docs
weight: 60
url: /zh/net/working-with-trimesh/
description: "TriMesh 是具有固定顶点布局的高效内存三角形网格——将 Mesh 转换为 TriMesh、定义自己的顶点声明、读回顶点或将它们转储到流中。"
---

# **使用 TriMesh**

`Mesh` 存储控制点和多边形列表——灵活,但内存分配开销大。`TriMesh` 是纯三角形几何的替代方案:顶点存放在由 `VertexDeclaration` 描述的**固定布局字节缓冲区**中,没有逐顶点对象,也没有扩容时的重新分配。它适合大型静态网格以及向渲染或网络代码流式传输几何体。

## **将 Mesh 转换为 TriMesh**

`TriMesh.FromMesh` 将源网格三角化后写入平面顶点缓冲区。`useFloat` 表示位置以 32 位浮点数存储:

{{< highlight "csharp" >}}
Mesh srcMesh = new Box().ToMesh();
TriMesh tri = TriMesh.FromMesh(srcMesh, true);
Console.WriteLine("{0} vertices, {1} indices, {2} bytes per vertex",
    tri.VerticesCount, tri.IndicesCount, tri.VerticesSizeInBytes);
{{< /highlight >}}

## **读回顶点**

顶点按字段逐个读取。字段通过语义在 `VertexDeclaration` 中查找:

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

## **定义自己的顶点布局**

`VertexDeclaration` 可以用 `AddField` 手工构建,也可以从带 `SemanticAttribute` 标注的 C# `struct` 声明式生成。基于 struct 的声明与泛型 `TriMesh<T>` 搭配,能以强类型形式返回顶点:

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

`TriMesh` 一旦构建便不可变——不能像 `Mesh` 那样增长。在几何体定稿后使用它(通常在导出或渲染之前),编辑拓扑阶段仍使用 `Mesh`。

{{% /alert %}}

## **从原始缓冲区重建**

`WriteVerticesTo` 和 `IndicesToArray` 导出 TriMesh 的原始缓冲区;`TriMesh.FromRawData` 使用顶点声明从这些缓冲区重建——这是流式传输或缓存几何体时绕开 `Mesh` 类的快速路径:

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
