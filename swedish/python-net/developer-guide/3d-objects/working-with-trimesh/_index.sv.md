---
title: "Arbeta med TriMesh"
type: docs
weight: 60
url: /sv/python-net/working-with-trimesh/
description: "TriMesh är en minneseffektiv triangelmesh med fast vertexlayout – konvertera en Mesh till en TriMesh, läs tillbaka vertices eller töm dem i en ström."
---

# **Arbeta med TriMesh**

En `Mesh` lagrar kontrollpunkter och polygonlistor — flexibelt, men med allokeringstung bokföring. `TriMesh` är alternativet för ren triangeld geometri: vertices lever i en **bytebuffert med fast layout** som beskrivs av en `VertexDeclaration`, utan per-vertex-objekt och utan omallokering vid tillväxt. Det är rätt struktur för stora statiska meshar och för att strömma geometri till renderings- eller nätverkskod.

## **Konvertera en Mesh till en TriMesh**

`TriMesh.from_mesh` triangulerar källmeshen till en platt vertexbuffert. Med `use_float` lagras positionerna som 32-bitars flyttal:

{{< highlight "python" >}}
from aspose.threed.entities import Box, TriMesh

src_mesh = Box().to_mesh()
tri = TriMesh.from_mesh(src_mesh, True)
print(tri.vertices_count, "vertices,", tri.indices_count, "indices,", tri.vertices_size_in_bytes, "bytes per vertex")
{{< /highlight >}}

## **Läsa tillbaka vertices**

Vertices läses fält för fält. Fältet slås upp i `vertex_declaration` via dess semantik:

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

`TriMesh` är oföränderlig när den väl är byggd — den kan inte växa som `Mesh`. Använd den när din geometri är klar (vanligtvis precis före export eller rendering), och behåll `Mesh` medan du fortfarande redigerar topologin.

{{% /alert %}}

## **Bygga om från råa buffertar**

`write_vertices_to` och `indices_to_array` exporterar en TriMesh:s råa buffertar; `TriMesh.from_raw_data` byggs om från dessa buffertar och en vertexdeklaration — den snabba vägen för att strömma eller cacha geometri utan att röra klassen `Mesh`:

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
