---
title: "Utilisation de TriMesh"
type: docs
weight: 60
url: /fr/python-net/working-with-trimesh/
description: "TriMesh est un maillage triangulaire économe en mémoire avec une disposition de sommets fixe — convertissez un Mesh en TriMesh, relisez les sommets ou déversez-les dans un flux."
---

# **Utilisation de TriMesh**

Un `Mesh` stocke des points de contrôle et des listes de polygones — flexible, mais avec une gestion gourmande en allocations. `TriMesh` est l'alternative pour la géométrie triangulaire pure : les sommets vivent dans un **tampon d'octets à disposition fixe** décrit par une `VertexDeclaration`, sans objets par sommet ni réallocation à l'agrandissement. C'est la structure adaptée aux grands maillages statiques et au streaming de géométrie vers du code de rendu ou réseau.

## **Convertir un Mesh en TriMesh**

`TriMesh.from_mesh` triangule le maillage source dans un tampon de sommets plat. Avec `use_float`, les positions sont stockées en flottants 32 bits :

{{< highlight "python" >}}
from aspose.threed.entities import Box, TriMesh

src_mesh = Box().to_mesh()
tri = TriMesh.from_mesh(src_mesh, True)
print(tri.vertices_count, "vertices,", tri.indices_count, "indices,", tri.vertices_size_in_bytes, "bytes per vertex")
{{< /highlight >}}

## **Relire les sommets**

Les sommets sont lus champ par champ. Le champ est recherché dans la `vertex_declaration` par sa sémantique :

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

`TriMesh` est immuable une fois construit — il ne peut pas croître comme `Mesh`. Utilisez-le une fois votre géométrie finalisée (généralement juste avant l'export ou le rendu), et conservez `Mesh` tant que vous modifiez la topologie.

{{% /alert %}}

## **Reconstruire à partir de tampons bruts**

`write_vertices_to` et `indices_to_array` exportent les tampons bruts d'un TriMesh ; `TriMesh.from_raw_data` en reconstruit un à partir de ces tampons et d'une déclaration de sommets — le chemin rapide pour streamer ou mettre en cache de la géométrie sans toucher à la classe `Mesh` :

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
