---
title: Calculer une boîte englobante
type: docs
weight: 30
url: /fr/net/calculate-bounding-box/
description: "Aspose.3D for .NET permet de calculer la boîte englobante d'un nœud ou d'une entité — l'étendue alignée sur les axes qui encadre la géométrie, utile pour cadrer les caméras, l'élimination et la mesure de modèles."
---

# **Calculer une boîte englobante**

Une boîte englobante est l'étendue alignée sur les axes qui encadre une géométrie. Aspose.3D la calcule à partir de la géométrie réelle de l'entité avec `GetBoundingBox`, exposée par `Entity` et `Node` — pratique pour le cadrage automatique des caméras, l'élimination ou la mesure d'un modèle :

{{< highlight "csharp" >}}
var scene = new Scene(new Box(4, 6, 8).ToMesh());
var node = scene.RootNode.ChildNodes[0];

BoundingBox bbox = node.GetBoundingBox();
Console.WriteLine("minimum : {0}", bbox.Minimum);
Console.WriteLine("maximum : {0}", bbox.Maximum);
Console.WriteLine("center  : {0}", bbox.Center);
Console.WriteLine("size    : {0}", bbox.Size);
{{< /highlight >}}

`GetBoundingBox` sur un `Node` inclut l'évaluation de la transformation propre du nœud : un redimensionnement ou une translation du nœud déplace donc sa boîte en conséquence — l'appeler sur le nœud racine de la scène donne l'étendue de toute la scène :

{{< highlight "csharp" >}}
BoundingBox sceneBox = scene.RootNode.GetBoundingBox();
Console.WriteLine("scene center: {0}, scene size: {1}", sceneBox.Center, sceneBox.Size);
{{< /highlight >}}

La structure `BoundingBox` expose aussi `Scale` — la plus grande valeur de coordonnée absolue de tout point contenu — et l'indicateur `Extent`, qui indique si la boîte est `Null` (aucune géométrie) ou `Infinite`.
