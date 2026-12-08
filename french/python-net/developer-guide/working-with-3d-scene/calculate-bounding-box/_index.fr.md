---
title: "Calculer une boîte englobante"
type: docs
weight: 30
url: /fr/python-net/calculate-bounding-box/
description: "Aspose.3D for Python via .NET permet de calculer la boîte englobante d'un nœud ou d'une entité — l'étendue alignée sur les axes qui cadre la géométrie ; utile pour cadrer les caméras, l'élimination et la mesure de modèles."
---

# **Calculer une boîte englobante**

Une boîte englobante (bounding box) est l'étendue alignée sur les axes qui cadre un morceau de géométrie. Aspose.3D la calcule à partir de la géométrie réelle de l'entité via `get_bounding_box`, exposée à la fois par les entités et les nœuds — pratique pour cadrer automatiquement des caméras, l'élimination par le view-frustum ou mesurer un modèle :

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Box

scene = Scene(Box(4.0, 6.0, 8.0).to_mesh())
node = scene.root_node.child_nodes[0]

bbox = node.get_bounding_box()
print("minimum :", bbox.minimum)
print("maximum :", bbox.maximum)
print("center  :", bbox.center)
print("size    :", bbox.size)
{{< /highlight >}}

L'appel de `get_bounding_box` sur un `Node` inclut l'évaluation de la transformation propre au nœud : redimensionner ou translater un nœud déplace donc sa boîte en conséquence — l'appeler sur le nœud racine de la scène donne l'étendue de toute la scène :

{{< highlight "python" >}}
scene_box = scene.root_node.get_bounding_box()
print("scene center:", scene_box.center, ", scene size:", scene_box.size)
{{< /highlight >}}

La structure `BoundingBox` expose aussi `scale` — la plus grande valeur de coordonnée absolue de tout point contenu — et le drapeau `extent`, qui indique si la boîte est vide (aucune géométrie) ou infinie.
