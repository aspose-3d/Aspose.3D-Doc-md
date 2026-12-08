---
title: "Comment diviser un maillage par HalfSpace dans Aspose.3D"
type: docs
linkTitle: "Split Mesh by HalfSpace"
description: "Apprenez à diviser des maillages 3D à l'aide de plans HalfSpace dans Aspose.3D"
url: /fr/python-net/split-mesh-by-halfspace/
weight: 10
---

# Diviser des maillages par HalfSpace dans Aspose.3D

Ce didacticiel montre comment utiliser Aspose.3D pour effectuer des opérations de division de maillage à l'aide de plans HalfSpace. Cette technique est utile pour extraire des parties spécifiques d'un modèle 3D selon des critères spatiaux.

## Comprendre les opérations HalfSpace

Un HalfSpace (demi-espace) représente un espace infini divisé par un plan. Combiné aux opérations booléennes d'Aspose.3D, il permet d'extraire les parties d'un maillage situées d'un côté du plan défini.

### Concepts clés :
- **HalfSpace** : représente un espace infini divisé par un plan, défini par sa `normal` (normale) et une `position` sur le plan
- **Opérations booléennes** : utilisées pour extraire les parties du maillage par rapport au HalfSpace
- **Côté positif** : la partie de l'espace vers laquelle pointe la normale du plan

{{% alert color="primary" %}}

Les opérations booléennes sont une fonctionnalité sous licence — sans licence valide, l'opération lève une `TrialException`. Voir [Licences](https://docs.aspose.com/3d/python-net/licensing/).

{{% /alert %}}

## Exemple de code : diviser un maillage avec HalfSpace

Le code suivant montre comment créer un maillage de boîte simple et le diviser à l'aide d'un plan HalfSpace :

{{< highlight "python" >}}
from aspose.threed import License, Scene, FileFormat
from aspose.threed.entities import Box, HalfSpace, BooleanOperation, BooleanOperator, BooleanOperand
from aspose.threed.utilities import Vector3

scene = Scene()

# Create a box mesh
box_mesh = Box(2.0, 2.0, 2.0).to_mesh()
box_node = scene.root_node.create_child_node("Box", box_mesh)

# Create a half space whose plane passes through (0, 0, 0.5)
# and whose normal points to +Z
half_space = HalfSpace(Vector3(0.0, 0.0, 1.0), Vector3(0.0, 0.0, 0.5))

# Cut the box with the half space, this keeps the part of the box
# on the positive side of the plane - the part above z = 0.5
op = BooleanOperator()
op.operator = BooleanOperation.SUB
op.first = BooleanOperand.of(box_node)
op.second = BooleanOperand.of(half_space)
split_result = op.to_mesh()

# Add the result to the scene and save
scene.root_node.create_child_node("SplitResult", split_result)
scene.save("halfspace_split_result.obj", FileFormat.WAVEFRONT_OBJ)

print("Mesh split using HalfSpace completed successfully.")
{{< /highlight >}}

### Définition du plan de coupe
- La normale du plan, `(0, 0, 1)`, pointe vers +Z
- La position est un point du plan, le plan est donc `z = 0.5`
- Le côté positif du plan est la région où `z > 0.5`

### Exécution de l'opération
- L'opération `SUB` avec un opérande `HalfSpace` renvoie la partie du maillage située du côté positif du plan
- Seul le fragment conservé est renvoyé sous forme de nouveau maillage, le maillage d'origine n'est pas modifié

### Enregistrement du résultat
- Les formats pris en charge incluent OBJ, STL, FBX, glTF et plus encore

## Utilisation avancée

### Obtenir l'autre côté de la coupe

Inversez la normale du plan pour conserver la partie sous `z = 0.5` à la place :

{{< highlight "python" >}}
half_space.normal = Vector3(0.0, 0.0, -1.0)
{{< /highlight >}}

### Ajustement du plan de coupe

Une orientation différente — une coupe inclinée à 45 degrés dans le plan XZ :

{{< highlight "python" >}}
half_space.normal = Vector3(0.7071, 0.0, 0.7071)
half_space.position = Vector3(0.0, 0.0, 1.0)
{{< /highlight >}}

Cette implémentation démontre la fonctionnalité principale des capacités de division de maillage d'Aspose.3D à l'aide de plans HalfSpace, permettant une extraction précise de la géométrie 3D selon des critères spatiaux.
