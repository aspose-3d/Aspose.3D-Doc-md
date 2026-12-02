---
title: Valider et optimiser les maillages
type: docs
weight: 30
url: /fr/net/validate-and-optimize-meshes/
description: "Aspose.3D for .NET peut vérifier si un maillage est variété (manifold) et optimiser l'utilisation mémoire du maillage en éliminant les points de contrôle dupliqués."
---

# **Vérifier si un maillage est variété (manifold)**
Un maillage est variété (manifold) lorsque chaque arête est partagée par exactement deux polygones — le maillage forme une surface fermée et étanche. Plusieurs opérations, comme les opérations booléennes, exigent des maillages manifold comme opérandes. La méthode `Mesh.IsManifold()` le vérifie ; le résultat n'est pas mis en cache, chaque appel le recalcule :

{{< highlight "csharp" >}}
// Check if a mesh is manifold
var box = new Box(1, 1, 1).ToMesh();
Console.WriteLine("The box mesh is manifold: {0}", box.IsManifold());
{{< /highlight >}}

# **Optimiser l'utilisation mémoire du maillage**
Les modèles réels exportés depuis des outils CAD ou DCC contiennent souvent des points de contrôle dupliqués — des positions de sommets identiques stockées plusieurs fois. La méthode `Mesh.Optimize()` élimine les points de contrôle dupliqués pour réduire l'utilisation mémoire du maillage :

{{< highlight "csharp" >}}
var box = new Box(1, 1, 1).ToMesh();
// Eliminate duplicated control points to reduce memory usage
var optimized = box.Optimize(true);
Console.WriteLine("The optimized mesh is manifold: {0}", optimized.IsManifold());

// Fine-tune the tolerances used when comparing control points
var fineTuned = box.Optimize(true, 1e-8f, 1e-9f, 1e-8f);
Console.WriteLine("Control points: {0}", fineTuned.ControlPoints.Count);
{{< /highlight >}}

La surcharge à quatre paramètres permet de spécifier les tolérances utilisées lors de la comparaison des points de contrôle, des normales et des coordonnées UV — les sommets plus proches que la tolérance sont considérés comme identiques et fusionnés.
