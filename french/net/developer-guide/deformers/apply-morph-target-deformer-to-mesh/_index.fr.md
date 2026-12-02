---
title: Appliquer un déformeur de cibles morphologiques à un maillage
type: docs
weight: 20
url: /fr/net/apply-morph-target-deformer-to-mesh/
description: "Aspose.3D for .NET permet d'ajouter des cibles morphologiques à un maillage avec un MorphTargetDeformer — les formes cibles prédéfinies sont mélangées au maillage par pondération, permettant des effets comme les expressions faciales."
---

# **Appliquer un déformeur de cibles morphologiques à un maillage**
Un déformeur de cibles morphologiques mélange une ou plusieurs formes cibles prédéfinies sur un maillage, contrôlées par un poids par cible. C'est le mécanisme standard pour des effets comme les expressions faciales ou l'animation par formes.

Le `MorphTargetDeformer` contient un ou plusieurs `MorphTargetChannel`. Chaque canal possède une liste de formes cibles — des instances de `Shape` construites avec la même disposition de sommets que le maillage de base — et une liste de poids, un par cible.

# **Ajouter une cible morphologique**
Cet exemple de code crée un maillage de boîte et ajoute une seule cible morphologique dont les positions sont doublées, mélangée avec un poids de 0.7 :

{{< highlight "csharp" >}}
using Aspose.ThreeD.Deformers;
// Create a scene with a box mesh
var scene = new Scene();
var mesh = new Box(1, 1, 1).ToMesh();

// Morph target: same vertex layout with positions scaled by 2, built as a Shape
var controlPoints = new Vector3[mesh.ControlPoints.Count];
for (int i = 0; i < mesh.ControlPoints.Count; i++)
{
    var cp = mesh.ControlPoints[i];
    controlPoints[i] = new Vector3(cp.X * 2, cp.Y * 2, cp.Z * 2);
}
var target = Shape.FromControlPoints(controlPoints);

// Create the morph target deformer with one channel
var deformer = new MorphTargetDeformer("morph");
var channel = new MorphTargetChannel("squeeze");
channel.Targets.Add(target);
channel.Weights.Add(0.7);
deformer.Channels.Add(channel);

// Attach the deformer to the mesh and add the mesh to the scene
mesh.Deformers.Add(deformer);
scene.RootNode.CreateChildNode("morph-box", mesh);

// Save to FBX, the morph target is written as a BlendShape deformer
scene.Save("morph.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

# **Remarques sur les formats de fichiers**
Les cibles morphologiques fonctionnent dans les deux sens via FBX, où le déformeur est écrit comme un `BlendShape` avec un `BlendShapeChannel` par canal.
