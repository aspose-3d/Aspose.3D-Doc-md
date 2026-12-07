---
title: Working with TriMesh
type: docs
weight: 60
url: /python-net/working-with-trimesh/
description: TriMesh is a memory-efficient triangle mesh with a fixed vertex layout - convert a Mesh into a TriMesh, read vertices back or dump them into a stream.
---

# **Working with TriMesh**

A `Mesh` stores control points and polygon lists — flexible, but with allocation-heavy bookkeeping. `TriMesh` is the alternative for triangle-only geometry: vertices live in a **fixed-layout byte buffer** described by a `VertexDeclaration`, with no per-vertex objects and no growth reallocation. It is the right structure for large static meshes and for streaming geometry into rendering or networking code.

## **Convert a Mesh to a TriMesh**

`TriMesh.from_mesh` triangulates the source mesh into a flat vertex buffer. With `use_float` the positions are stored as 32-bit floats:

{{< highlight "python" >}}
from aspose.threed.entities import Box, TriMesh

src_mesh = Box().to_mesh()
tri = TriMesh.from_mesh(src_mesh, True)
print(tri.vertices_count, "vertices,", tri.indices_count, "indices,", tri.vertices_size_in_bytes, "bytes per vertex")
{{< /highlight >}}

## **Read Vertices Back**

Vertices are read field by field. The field is looked up in the `vertex_declaration` by its semantic:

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

`TriMesh` is immutable once built — it cannot grow like `Mesh`. Use it after your geometry is final (typically right before export or render), and keep `Mesh` while you are still editing topology.

{{% /alert %}}

## **Rebuild from Raw Buffers**

`write_vertices_to` and `indices_to_array` export a TriMesh's raw buffers; `TriMesh.from_raw_data` reconstructs one from those buffers and a vertex declaration — the fast path for streaming or caching geometry without touching the `Mesh` class:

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
