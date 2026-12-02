---
title: Opérations booléennes sur les maillages
type: docs
weight: 20
url: /fr/net/boolean-operations-on-meshes/
description: "Aspose.3D for .NET peut effectuer des opérations booléennes sur les maillages — union, intersection et soustraction — et couper des maillages avec des demi-espaces."
---

{% alert color="primary" %}

Cette fonctionnalité est prise en charge à partir de la version 25.3.

{% /alert %}
# **Opérations booléennes sur les maillages**
Aspose.3D for .NET permet d'appliquer des opérations booléennes aux maillages via la classe `BooleanOperator`. Les types d'opérations pris en charge sont définis par l'énumération `BooleanOperation` :

- `ADD` — union de deux maillages
- `INTERSECT` — le volume commun des deux maillages
- `SUB` — le premier maillage moins le second

Chaque opérande d'une opération booléenne peut être une instance de `Node`, toute entité implémentant `IMeshConvertible` (comme `Mesh`) ou un `HalfSpace`. Pour deux maillages simples, la méthode statique `Mesh.DoBoolean` applique l'opération directement, en acceptant une matrice de transformation pour chaque opérande.

{% alert color="primary" %}

Les opérations booléennes exigent des maillages variétés (manifold). Vous pouvez vérifier un maillage avec la méthode `Mesh.IsManifold()` avant d'appliquer une opération, voir [valider et optimiser les maillages](/3d/fr/net/validate-and-optimize-meshes/).

{% /alert %}
# **Union de deux maillages qui se chevauchent**
Cet exemple de code calcule l'union de deux maillages de boîtes qui se chevauchent :

{{< highlight "csharp" >}}
// Create two overlapping box meshes
var a = new Box(1, 1, 1).ToMesh();
var b = new Box(1, 1, 1).ToMesh();
// Translate the second box by (0.25, 0, 0) so the two boxes overlap
var transform = new Matrix4(
    1, 0, 0, 0,
    0, 1, 0, 0,
    0, 0, 1, 0,
    0.25, 0, 0, 1);
// Union of the two boxes
var union = Mesh.DoBoolean(BooleanOperation.Add, a, transform, b, null);
Console.WriteLine("The union mesh has {0} polygons", union.PolygonCount);
{{< /highlight >}}

# **Couper un maillage avec un demi-espace**
Un `HalfSpace` représente un espace infini divisé par un plan, défini par sa `Normal` et une `Position` sur le plan. Couper un maillage avec un demi-espace conserve la partie du maillage du côté positif du plan — le côté vers lequel pointe la normale. Utilisez l'opération `BooleanOperation.Sub` avec un opérande `HalfSpace` :

{{< highlight "csharp" >}}
// Create a scene with a box mesh
var scene = new Scene();
var boxNode = scene.RootNode.CreateChildNode("box", new Box(2, 2, 2).ToMesh());
// Define a half space whose plane passes through (0, 0, 0.5)
// and whose normal points to +Z
var halfSpace = new HalfSpace(new Vector3(0, 0, 1), new Vector3(0, 0, 0.5));
// Cut the box, this keeps the part of the box above z = 0.5
var op = new BooleanOperator();
op.Operator = BooleanOperation.Sub;
op.First = BooleanOperand.Of(boxNode);
op.Second = BooleanOperand.Of(halfSpace);
Mesh cut = op.ToMesh();
Console.WriteLine("The cut mesh has {0} polygons", cut.PolygonCount);
{{< /highlight >}}
