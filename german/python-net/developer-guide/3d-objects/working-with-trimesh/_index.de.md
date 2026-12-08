---
title: "Arbeiten mit TriMesh"
type: docs
weight: 60
url: /de/python-net/working-with-trimesh/
description: "TriMesh ist ein speichereffizientes Dreiecks-Mesh mit festem Vertex-Layout – konvertieren Sie ein Mesh in ein TriMesh, lesen Sie Vertices zurück oder geben Sie sie in einen Stream aus."
---

# **Arbeiten mit TriMesh**

Ein `Mesh` speichert Kontrollpunkte und Polygonlisten — flexibel, aber mit allokationsintensiver Buchhaltung. `TriMesh` ist die Alternative für rein Dreiecks-Geometrie: Die Vertices liegen in einem **Byte-Buffer mit festem Layout**, beschrieben durch eine `VertexDeclaration`, ohne Vertex-Objekte und ohne Re-Allokation beim Wachstum. Sie ist die richtige Struktur für große statische Meshes und zum Streamen von Geometrie in Rendering- oder Netzwerk-Code.

## **Ein Mesh in ein TriMesh konvertieren**

`TriMesh.from_mesh` trianguliert das Quell-Mesh in einen flachen Vertex-Buffer. Mit `use_float` werden die Positionen als 32-Bit-Floats gespeichert:

{{< highlight "python" >}}
from aspose.threed.entities import Box, TriMesh

src_mesh = Box().to_mesh()
tri = TriMesh.from_mesh(src_mesh, True)
print(tri.vertices_count, "vertices,", tri.indices_count, "indices,", tri.vertices_size_in_bytes, "bytes per vertex")
{{< /highlight >}}

## **Vertices zurücklesen**

Vertices werden Feld für Feld gelesen. Das Feld wird über seine Semantik in der `vertex_declaration` nachgeschlagen:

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

`TriMesh` ist nach dem Aufbau unveränderlich — es kann nicht wie `Mesh` wachsen. Verwenden Sie es, wenn Ihre Geometrie fertig ist (typischerweise direkt vor Export oder Rendering), und behalten Sie `Mesh`, solange Sie noch die Topologie bearbeiten.

{{% /alert %}}

## **Aus Roh-Buffern neu aufbauen**

`write_vertices_to` und `indices_to_array` exportieren die Roh-Buffer eines TriMesh; `TriMesh.from_raw_data` baut es aus diesen Buffern und einer Vertex-Deklaration wieder auf — der schnelle Weg, Geometrie zu streamen oder zu cachen, ohne die `Mesh`-Klasse zu berühren:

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
