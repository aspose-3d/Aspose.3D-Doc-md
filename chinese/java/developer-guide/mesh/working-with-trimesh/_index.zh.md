---
title: 使用 TriMesh
type: docs
weight: 30
url: /zh/java/working-with-trimesh/
description: "TriMesh 是具有固定顶点布局的高效内存三角形网格——将 Mesh 转换为 TriMesh、读回顶点或将它们转储到流中。"
---

# **使用 TriMesh**

`Mesh` 存储控制点和多边形列表——灵活,但内存分配开销大。`TriMesh` 是纯三角形几何的替代方案:顶点存放在由 `VertexDeclaration` 描述的**固定布局字节缓冲区**中,没有逐顶点对象,也没有扩容时的重新分配。它适合大型静态网格以及向渲染或网络代码流式传输几何体。

## **将 Mesh 转换为 TriMesh**

`TriMesh.fromMesh` 将源网格三角化后写入平面顶点缓冲区。`useFloat` 表示位置以 32 位浮点数存储:

{{< highlight "java" >}}
Mesh srcMesh = new Box().toMesh();
TriMesh tri = TriMesh.fromMesh(srcMesh, true);
System.out.println(tri.getVerticesCount() + " vertices, " + tri.getIndicesCount()
        + " indices, " + tri.getVerticesSizeInBytes() + " bytes per vertex");
{{< /highlight >}}

## **读回顶点**

顶点按字段逐个读取。字段通过语义在 `VertexDeclaration` 中查找:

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

`TriMesh` 一旦构建便不可变——不能像 `Mesh` 那样增长。在几何体定稿后使用它(通常在导出或渲染之前),编辑拓扑阶段仍使用 `Mesh`。

{{% /alert %}}

## **从原始缓冲区重建**

`writeVerticesTo` 和 `getIntIndices` 导出 TriMesh 的原始缓冲区;`TriMesh.fromRawData` 使用顶点声明从这些缓冲区重建——这是流式传输或缓存几何体时绕开 `Mesh` 类的快速路径:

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
