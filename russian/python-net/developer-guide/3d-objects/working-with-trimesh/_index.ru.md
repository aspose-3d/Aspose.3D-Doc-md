---
title: "Работа с TriMesh"
type: docs
weight: 60
url: /ru/python-net/working-with-trimesh/
description: "TriMesh — это эффективный по памяти треугольный меш с фиксированной компоновкой вершин: преобразуйте Mesh в TriMesh, читайте вершины обратно или выгружайте их в поток."
---

# **Работа с TriMesh**

`Mesh` хранит контрольные точки и список полигонов — гибко, но с затратной по памяти бухгалтерией. `TriMesh` — альтернатива для чисто треугольной геометрии: вершины живут в **байтовом буфере с фиксированной компоновкой**, описываемом `VertexDeclaration`, без по-вершинных объектов и без перераспределения при росте. Это правильная структура для больших статических мешей и для потоковой передачи геометрии в код рендеринга или сети.

## **Преобразование Mesh в TriMesh**

`TriMesh.from_mesh` триангулирует исходный меш в плоский вершинный буфер. С `use_float` позиции хранятся как 32-битные числа с плавающей запятой:

{{< highlight "python" >}}
from aspose.threed.entities import Box, TriMesh

src_mesh = Box().to_mesh()
tri = TriMesh.from_mesh(src_mesh, True)
print(tri.vertices_count, "vertices,", tri.indices_count, "indices,", tri.vertices_size_in_bytes, "bytes per vertex")
{{< /highlight >}}

## **Чтение вершин обратно**

Вершины читаются поле за полем. Поле ищется в `vertex_declaration` по его семантике:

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

`TriMesh` неизменяем после построения — он не может расти, как `Mesh`. Используйте его, когда ваша геометрия finalized (обычно непосредственно перед экспортом или рендерингом), и оставайтесь с `Mesh`, пока вы все еще редактируете топологию.

{{% /alert %}}

## **Перестроение из необработанных буферов**

`write_vertices_to` и `indices_to_array` экспортируют необработанные буферы TriMesh; `TriMesh.from_raw_data` восстанавливает его из этих буферов и объявления вершин — быстрый путь для потоковой передачи или кэширования геометрии без обращения к классу `Mesh`:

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
