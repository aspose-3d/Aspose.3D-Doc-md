---
title: "Calculer une boîte englobante"
type: docs
weight: 45
url: /fr/java/calculate-bounding-box/
description: "Aspose.3D for Java permet de calculer la boîte englobante d'un nœud ou d'une entité — l'étendue alignée sur les axes qui cadre la géométrie ; utile pour cadrer les caméras, l'élimination et la mesure de modèles."
---

# **Calculer une boîte englobante**

Une boîte englobante (bounding box) est l'étendue alignée sur les axes qui cadre un morceau de géométrie. Aspose.3D la calcule à partir de la géométrie réelle de l'entité via `getBoundingBox`, exposée à la fois par `Entity` et `Node` — pratique pour cadrer automatiquement des caméras, l'élimination par le view-frustum ou mesurer un modèle :

{{< highlight "java" >}}
Scene scene = new Scene(new Box(4, 6, 8).toMesh());
Node node = scene.getRootNode().getChildNodes().get(0);

BoundingBox bbox = node.getBoundingBox();
System.out.println("minimum : " + bbox.getMinimum());
System.out.println("maximum : " + bbox.getMaximum());
System.out.println("center  : " + bbox.getCenter());
System.out.println("size    : " + bbox.getSize());
{{< /highlight >}}

L'appel de `getBoundingBox` sur un `Node` inclut l'évaluation de la transformation propre au nœud : redimensionner ou translater un nœud déplace donc sa boîte en conséquence — l'appeler sur le nœud racine de la scène donne l'étendue de toute la scène :

{{< highlight "java" >}}
BoundingBox sceneBox = scene.getRootNode().getBoundingBox();
System.out.println("scene center: " + sceneBox.getCenter() + ", scene size: " + sceneBox.getSize());
{{< /highlight >}}

La structure `BoundingBox` expose aussi `scale` — la plus grande valeur de coordonnée absolue de tout point contenu — et le drapeau `extent`, qui indique si la boîte est vide (aucune géométrie) ou infinie.
