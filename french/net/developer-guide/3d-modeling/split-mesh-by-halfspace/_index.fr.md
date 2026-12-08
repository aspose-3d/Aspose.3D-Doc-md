---
title: "Comment diviser un maillage par HalfSpace dans Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Apprenez à diviser des maillages 3D à l'aide de plans HalfSpace dans Aspose.3D"
url: /fr/net/split-mesh-by-halfspace/
weight: 10
---

# Diviser des maillages par HalfSpace dans Aspose.3D

Ce didacticiel montre comment utiliser Aspose.3D pour effectuer des opérations de division de maillage à l'aide de plans HalfSpace. Cette technique est utile pour extraire des parties spécifiques d'un modèle 3D selon des critères spatiaux.

## Comprendre les opérations HalfSpace

Un HalfSpace (demi-espace) représente un espace infini divisé par un plan. Combiné aux opérations booléennes d'Aspose.3D, il permet d'extraire les parties d'un maillage situées d'un côté du plan défini.

### Concepts clés :
- **HalfSpace** : représente un espace infini divisé par un plan, défini par sa `Normal` (normale) et une `Position` sur le plan
- **Opérations booléennes** : utilisées pour extraire les parties du maillage par rapport au HalfSpace
- **Côté positif** : la partie de l'espace vers laquelle pointe la normale du plan

{{% alert color="primary" %}}

Les opérations booléennes sont une fonctionnalité sous licence — sans licence valide, l'opération lève une `TrialException`. Voir [Licences](https://docs.aspose.com/3d/net/licensing/).

{{% /alert %}}

## Exemple de code : diviser un maillage avec HalfSpace

Le code C# suivant montre comment créer un maillage de boîte simple et le diviser à l'aide d'un plan HalfSpace :

{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;
using Aspose.ThreeD.Utilities;

// Create a new 3D scene
Scene scene = new Scene();

// Create a box mesh
Mesh boxMesh = new Box(2, 2, 2).ToMesh();
Node boxNode = scene.RootNode.CreateChildNode("Box", boxMesh);

// Create a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));

// Cut the box with the half space, this keeps the part of the box
// on the positive side of the plane — the part above z = 0.5
BooleanOperator op = new BooleanOperator();
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();

// Add the result to the scene and save
scene.RootNode.CreateChildNode("SplitResult", splitResult);
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);

Console.WriteLine("Mesh split using HalfSpace completed successfully.");
{{< /highlight >}}

## Explication du code

### Exigences d'espaces de noms
{{< highlight "csharp" >}}
using Aspose.ThreeD;
using Aspose.ThreeD.Entities;  // Contains HalfSpace and BooleanOperator classes
using Aspose.ThreeD.Utilities; // Contains Vector3 utilities
{{< /highlight >}}

### Définition du plan de coupe
1. **Définition du HalfSpace** :
   {{< highlight "csharp" >}}
   HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));
   {{< /highlight >}}
   - Le premier paramètre est la normale du plan, `(0, 0, 1)` pointe vers +Z
   - Le second paramètre est un point du plan, le plan est donc `z = 0.5`
   - Le côté positif du plan est la région où `z > 0.5`

### Exécution de l'opération
{{< highlight "csharp" >}}
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh splitResult = op.ToMesh();
{{< /highlight >}}
- L'opération `Sub` avec un opérande `HalfSpace` renvoie la partie du maillage située du côté positif du plan
- Seul le fragment conservé est renvoyé sous forme de nouveau maillage, le maillage d'origine n'est pas modifié

### Enregistrement du résultat
{{< highlight "csharp" >}}
scene.Save("halfspace_split_result.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}
- Les formats pris en charge incluent OBJ, STL, FBX, glTF et plus encore

## Utilisation avancée

### Obtenir l'autre côté de la coupe
{{< highlight "csharp" >}}
// Flip the plane normal to keep the part below z = 0.5 instead
HalfSpace halfSpace = new HalfSpace(new Vector3(0, 0, -1), new Vector3(0, 0, 0.5));
{{< /highlight >}}

### Ajustement du plan de coupe
{{< highlight "csharp" >}}
// Different orientation - angled cut at 45 degrees in the XZ plane
HalfSpace halfSpace = new HalfSpace(new Vector3(0.7071, 0, 0.7071), new Vector3(0, 0, 1));
{{< /highlight >}}

Cette implémentation démontre la fonctionnalité principale des capacités de division de maillage d'Aspose.3D à l'aide de plans HalfSpace, permettant une extraction précise de la géométrie 3D selon des critères spatiaux.
