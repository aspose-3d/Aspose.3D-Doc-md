---
title: "Lavorare con TriMesh"
type: docs
weight: 60
url: /it/python-net/working-with-trimesh/
description: "TriMesh è un mesh triangolare efficiente in memoria con un layout dei vertici fisso — converte un Mesh in un TriMesh, legge i vertici o li scrive in uno stream."
---

# **Lavorare con TriMesh**

Un `Mesh` memorizza punti di controllo e liste di poligoni — flessibile, ma con una contabilità onerosa in allocazioni. `TriMesh` è l'alternativa per la geometria a soli triangoli: i vertici vivono in un **buffer di byte a layout fisso** descritto da una `VertexDeclaration`, senza oggetti per vertice e senza riallocazioni in crescita. È la struttura giusta per mesh statiche grandi e per lo streaming della geometria verso codice di rendering o di rete.

## **Convertire un Mesh in un TriMesh**

`TriMesh.from_mesh` triangola il mesh sorgente in un buffer di vertici piatto. Con `use_float` le posizioni sono memorizzate come float a 32 bit:

{{< highlight "python" >}}
from aspose.threed.entities import Box, TriMesh

src_mesh = Box().to_mesh()
tri = TriMesh.from_mesh(src_mesh, True)
print(tri.vertices_count, "vertices,", tri.indices_count, "indices,", tri.vertices_size_in_bytes, "bytes per vertex")
{{< /highlight >}}

## **Leggere i vertici**

I vertici vengono letti campo per campo. Il campo viene cercato nella `vertex_declaration` per la sua semantica:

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

`TriMesh` è immutabile una volta costruito — non può crescere come `Mesh`. Usalo quando la geometria è definitiva (tipicamente subito prima dell'export o del rendering), e conserva `Mesh` finché stai ancora modificando la topologia.

{{% /alert %}}

## **Ricostruire da buffer grezzi**

`write_vertices_to` e `indices_to_array` esportano i buffer grezzi di un TriMesh; `TriMesh.from_raw_data` ne ricostruisce uno da quei buffer e da una dichiarazione di vertici — la via rapida per fare streaming o caching della geometria senza toccare la classe `Mesh`:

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
