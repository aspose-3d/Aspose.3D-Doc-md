---
title: Économisez 3D Mailles dans un format binaire personnalisé
type: docs
weight: 20
url: /fr/python-net/save-3d-meshes-in-custom-binary-format/
description: En utilisant Aspose.3D for Python via .NET API, les développeurs peuvent ouvrir n'importe quel fichier 3D pris en charge, puis écrire des maillages dans le fichier binaire personnalisé.
---
{{% alert color="warning" %}}

**Limitation de la roue Python :** la sérialisation binaire de nœuds utilisée par cette fonctionnalité (`Node.accept`) n'est pas exposée dans la roue Python — les extraits ci-dessous ne peuvent donc pas s'exécuter depuis Python pour le moment — voir la documentation .NET/Java pour ce flux de travail.

{{% /alert %}}

{{% alert color="primary" %}}

En utilisant [Aspose.3D for Python via .NET API](https://products.aspose.com/3d/python-net/), les développeurs peuvent ouvrir n'importe quel fichier 3D pris en charge, puis écrire des maillages dans le fichier binaire.

{{% /alert %}}
##  **Charger 3D Fichier et écrire des maillages dans un exemple de programmation au format binaire personnalisé**
La méthode `accept` exposée par le membre `root_node` de la classe [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) permet de visiter chaque sous-nœud. L'extrait de code ci-dessous permet de convertir uniquement les maillages.

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Box
from aspose.threed.utilities import Vector3

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Load a 3D file into Aspose.3D
scene = Scene.from_file("document.fbx")
box = scene.root_node.create_child_node("box", Box())
box.transform.scaling = Vector3(12.0, 12.0, 12.0)
box.transform.translation = Vector3(10.0, 0.0, 0.0)
#  Serialize the node into binary file
with open("out" + "customData", "wb") as output:
    scene.root_node.accept(output, "3d")
{{< /highlight >}}
