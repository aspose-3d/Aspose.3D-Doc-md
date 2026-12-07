---
title: Работа с TriMesh
type: docs
weight: 60
url: /ru/net/working-with-trimesh/
description: "TriMesh — эффективный по памяти треугольный меш с фиксированной вершинной компоновкой: преобразуйте Mesh в TriMesh, определите собственную декларацию вершин, читайте вершины обратно или выгружайте их в поток."
---

# **Работа с TriMesh**

`Mesh` хранит контрольные точки и списки полигонов — гибко, но с затратами на аллокации. `TriMesh` — альтернатива для чисто треугольной геометрии: вершины лежат в **байтовом буфере фиксированной компоновки**, описываемом `VertexDeclaration`, без по-вершинных объектов и перевыделений при росте. Это правильный выбор для больших статических мешей и потоковой передачи геометрии в рендеринг или сетевой код.

## **Преобразование Mesh в TriMesh**

`TriMesh.FromMesh` триангулирует исходный меш в плоский вершинный буфер. При `useFloat` позиции хранятся 32-битными float:

{{< highlight "csharp" >}}
Mesh srcMesh = new Box().ToMesh();
TriMesh tri = TriMesh.FromMesh(srcMesh, true);
Console.WriteLine("{0} vertices, {1} indices, {2} bytes per vertex",
    tri.VerticesCount, tri.IndicesCount, tri.VerticesSizeInBytes);
{{< /highlight >}}

## **Чтение вершин обратно**

Вершины читаются по полям. Поле ищется в `VertexDeclaration` по семантике:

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

## **Определение собственной вершинной компоновки**

`VertexDeclaration` можно построить вручную через `AddField` или декларативно из C#-`struct` с полями, помеченными `SemanticAttribute`. Объявление на основе структуры работает в паре с обобщённым `TriMesh<T>`, который возвращает вершины в строго типизированном виде:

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

`TriMesh` после построения неизменяем — он не может расти, как `Mesh`. Используйте его, когда геометрия финализирована (обычно прямо перед экспортом или рендером), а `Mesh` — пока вы всё ещё правите топологию.

{{% /alert %}}

## **Перестроение из сырых буферов**

`WriteVerticesTo` и `IndicesToArray` выгружают сырые буферы TriMesh; `TriMesh.FromRawData` восстанавливает его из этих буферов и декларации вершин — быстрый путь для стриминга или кэширования геометрии без обращения к классу `Mesh`:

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
