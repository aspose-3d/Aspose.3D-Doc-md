---
title: "TriMesh ile Çalışma"
type: docs
weight: 60
url: /tr/python-net/working-with-trimesh/
description: "TriMesh, sabit vertex düzenine sahip bellek açısından verimli bir üçgen mesh'tir — bir Mesh'i TriMesh'e dönüştürün, vertex'ları geri okuyun veya bir akışa dökün."
---

# **TriMesh ile Çalışma**

Bir `Mesh`, kontrol noktalarını ve poligon listelerini depolar — esnektir, ancak tahsis açısından maliyetli kayıt tutar. `TriMesh`, yalnızca üçgen geometri için alternatiftir: vertex'lar bir `VertexDeclaration` tarafından tanımlanan **sabit düzenli bayt tamponunda** yaşar; vertex başına nesne yoktur ve büyüme sırasında yeniden tahsis yoktur. Büyük statik mesh'ler ve geometrinin render veya ağ koduna akıtılması için doğru yapıdır.

## **Bir Mesh'i TriMesh'e dönüştürme**

`TriMesh.from_mesh`, kaynak mesh'i düz bir vertex tamponuna üçgenler. `use_float` ile konumlar 32 bit float olarak saklanır:

{{< highlight "python" >}}
from aspose.threed.entities import Box, TriMesh

src_mesh = Box().to_mesh()
tri = TriMesh.from_mesh(src_mesh, True)
print(tri.vertices_count, "vertices,", tri.indices_count, "indices,", tri.vertices_size_in_bytes, "bytes per vertex")
{{< /highlight >}}

## **Vertex'ları geri okuma**

Vertex'lar alan alan okunur. Alan, `vertex_declaration` içinde semantiğine göre aranır:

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

`TriMesh` bir kez oluşturulduğunda değişmezdir — `Mesh` gibi büyüyemez. Geometriniz kesinleştikten sonra kullanın (genellikle dışa aktarma veya render'dan hemen önce) ve topolojiyi düzenlerken `Mesh` ile devam edin.

{{% /alert %}}

## **Ham tamponlardan yeniden inşa etme**

`write_vertices_to` ve `indices_to_array`, bir TriMesh'in ham tamponlarını dışa aktarır; `TriMesh.from_raw_data` ise bu tamponlardan ve bir vertex bildiriminden yeniden inşa eder — `Mesh` sınıfına dokunmadan geometriyi akıtmak veya önbelleklemek için hızlı yol:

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
