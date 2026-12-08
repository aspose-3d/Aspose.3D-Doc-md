---
title: Generare dati normali per tutte le maglie in un file 3D
type: docs
weight: 70
url: /it/python-net/generate-normal-data-for-all-meshes-in-a-3d-file/
description: Utilizzando Aspose.3D for Python via .NET, gli sviluppatori possono generare dati normali per tutte le mesh in qualsiasi modello 3D (senza i dati normali).
---
{{% alert color="primary" %}}

Utilizzando [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/), gli sviluppatori possono generare dati normali per tutte le mesh in qualsiasi modello 3D (senza i dati normali).

{{% /alert %}}
##  **Generare dati normali per tutte le maglie in un file 3DS**
Il metodo `generate_normal` esposto dalla classe [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier) può essere utilizzato per generare dati normali per tutte le mesh in un file 3DS. Se l'elemento `VertexElementSmoothingGroup` è stato definito nella mesh, i dati normali generati verranno smussati da `VertexElementSmoothingGroup`.
###  **Campione di programmazione**
Questo esempio di codice carica un file 3DS, visita tutti i nodi e crea dati normali per tutte le mesh.

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Mesh, PolygonModifier, VertexElementNormal

# Load a 3ds file, 3ds file doesn't have normal data, but it has smoothing group
s = Scene.from_file("camera.3ds")

def generate_normals(node):
    mesh = node.entity
    if isinstance(mesh, Mesh):
        normals = PolygonModifier.generate_normal(mesh)
        mesh.vertex_elements.add(normals)
    for child in node.child_nodes:
        generate_normals(child)

generate_normals(s.root_node)
{{< /highlight >}}
