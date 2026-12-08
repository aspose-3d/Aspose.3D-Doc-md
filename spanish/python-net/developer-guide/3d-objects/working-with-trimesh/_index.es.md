---
title: "Trabajar con TriMesh"
type: docs
weight: 60
url: /es/python-net/working-with-trimesh/
description: "TriMesh es una malla triangular eficiente en memoria con un diseño de vértices fijo: convierta un Mesh en un TriMesh, lea los vértices o deposítelos en un flujo."
---

# **Trabajar con TriMesh**

Un `Mesh` almacena puntos de control y listas de polígonos — flexible, pero con una contabilidad costosa en asignaciones. `TriMesh` es la alternativa para geometría solo de triángulos: los vértices viven en un **búfer de bytes de diseño fijo** descrito por una `VertexDeclaration`, sin objetos por vértice ni reasignaciones al crecer. Es la estructura adecuada para mallas estáticas grandes y para transmitir geometría por flujo a código de renderizado o de red.

## **Convertir un Mesh en un TriMesh**

`TriMesh.from_mesh` triangulariza la malla de origen en un búfer de vértices plano. Con `use_float` las posiciones se almacenan como flotantes de 32 bits:

{{< highlight "python" >}}
from aspose.threed.entities import Box, TriMesh

src_mesh = Box().to_mesh()
tri = TriMesh.from_mesh(src_mesh, True)
print(tri.vertices_count, "vertices,", tri.indices_count, "indices,", tri.vertices_size_in_bytes, "bytes per vertex")
{{< /highlight >}}

## **Leer los vértices**

Los vértices se leen campo por campo. El campo se busca en la `vertex_declaration` por su semántica:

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

`TriMesh` es inmutable una vez construido — no puede crecer como `Mesh`. Úselo cuando su geometría esté finalizada (normalmente justo antes de exportar o renderizar), y mantenga `Mesh` mientras siga editando la topología.

{{% /alert %}}

## **Reconstruir desde búferes sin procesar**

`write_vertices_to` e `indices_to_array` exportan los búferes sin procesar de un TriMesh; `TriMesh.from_raw_data` reconstruye uno a partir de esos búferes y una declaración de vértices — la vía rápida para transmitir o almacenar en caché geometría sin tocar la clase `Mesh`:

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
