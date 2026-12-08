---
title: 使用 TriMesh
type: docs
weight: 60
url: /zh/python-net/working-with-trimesh/
description: "TriMesh 是具有固定顶点布局的高效内存三角形网格——将 Mesh 转换为 TriMesh、读回顶点或将它们转储到流中。"
---

# **使用 TriMesh**

`Mesh` 存储控制点和多边形列表——灵活,但内存分配开销大。`TriMesh` 是纯三角形几何的替代方案:顶点存放在由 `VertexDeclaration` 描述的**固定布局字节缓冲区**中,没有逐顶点对象,也没有扩容时的重新分配。它适合大型静态网格以及向渲染或网络代码流式传输几何体。

## **将 Mesh 转换为 TriMesh**

`TriMesh.from_mesh` 将源网格三角化后写入平面顶点缓冲区。`use_float` 表示位置以 32 位浮点数存储:

{{< highlight "python" >}}
from aspose.threed.entities import Box, TriMesh

src_mesh = Box().to_mesh()
tri = TriMesh.from_mesh(src_mesh, True)
print(tri.vertices_count, "vertices,", tri.indices_count, "indices,", tri.vertices_size_in_bytes, "bytes per vertex")
{{< /highlight >}}

## **读回顶点**

顶点按字段逐个读取。字段通过语义在 `vertex_declaration` 中查找:

{{< highlight "python" >}}
from aspose.threed.utilities import VertexFieldSemantic

position_field = None
for field in tri.vertex_declaration:
    if field.semantic == VertexFieldSemantic.POSITION:
        position_field = field
        break

for vtx in tri:
    position = vtx.read_vector4(position_field)
    print("vertex at", position)
    break  # read the first vertex only in this example

# or dump the raw vertex buffer into any stream
import io

buf = io.BytesIO()
tri.write_vertices_to(buf)
print(len(buf.getvalue()), "raw bytes")
{{< /highlight >}}

{{% alert color="primary" %}}

`TriMesh` 一旦构建便不可变——不能像 `Mesh` 那样增长。在几何体定稿后使用它(通常在导出或渲染之前),编辑拓扑阶段仍使用 `Mesh`。

{{% /alert %}}

## **从原始缓冲区重建**

`write_vertices_to` 和 `indices_to_array` 导出 TriMesh 的原始缓冲区;`TriMesh.from_raw_data` 使用顶点声明从这些缓冲区重建——这是流式传输或缓存几何体时绕开 `Mesh` 类的快速路径:

{{< highlight "python" >}}
import io
from aspose.threed import Scene

# Tessellate a box into a TriMesh
tri = TriMesh.from_mesh(Box().to_mesh(), True)

# Export the raw vertex and index buffers
buf = io.BytesIO()
tri.write_vertices_to(buf)
vertices = buf.getvalue()
holder = []
tri.indices_to_array(holder)
indices = list(holder[0])
print(len(vertices), "vertex bytes,", len(indices), "indices")

# Rebuild the TriMesh from the raw buffers, using the same vertex declaration
rebuilt = TriMesh.from_raw_data(tri.vertex_declaration, vertices, indices, False)
print("rebuilt:", rebuilt.vertices_count, "vertices,", rebuilt.indices_count, "indices")
# rebuilt: 24 vertices, 36 indices

# The rebuilt mesh is a full entity - it saves like any other
Scene(rebuilt).save("rebuilt.obj")
{{< /highlight >}}
