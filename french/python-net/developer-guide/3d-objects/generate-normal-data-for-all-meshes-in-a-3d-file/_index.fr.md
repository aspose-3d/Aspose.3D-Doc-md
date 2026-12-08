---
title: Générer des données normales pour tous les maillages dans un fichier 3D
type: docs
weight: 70
url: /fr/python-net/generate-normal-data-for-all-meshes-in-a-3d-file/
description: En utilisant Aspose.3D for Python via .NET, les développeurs peuvent générer des données normales pour tous les maillages dans n'importe quel modèle 3D (sans les données normales).
---
{{% alert color="primary" %}}

En utilisant [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/), les développeurs peuvent générer des données normales pour tous les maillages dans n'importe quel modèle 3D (sans les données normales).

{{% /alert %}}
##  **Générer des données normales pour tous les maillages dans un fichier 3DS**
La méthode `generate_normal` exposée par la classe [`PolygonModifier`](https://reference.aspose.com/3d/net/aspose.threed.entities/polygonmodifier) peut être utilisée pour générer des données normales pour tous les maillages d'un fichier 3DS. Si l'élément `VertexElementSmoothingGroup` a été défini dans le maillage, les données normales générées seront lissées par le `VertexElementSmoothingGroup`.
###  **Échantillon de programmation**
Cet exemple de code charge un fichier 3DS, visite tous les nœuds et crée des données normales pour tous les maillages.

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
