---
title: Applicare un morph target deformer a una mesh
type: docs
weight: 20
url: /it/net/apply-morph-target-deformer-to-mesh/
description: "Aspose.3D for .NET consente di aggiungere morph target a una mesh con un MorphTargetDeformer: le forme obiettivo predefinite vengono miscelate sulla mesh per peso, abilitando effetti come le espressioni facciali."
---

# **Applicare un morph target deformer a una mesh**
Un morph target deformer miscela una o più forme obiettivo predefinite su una mesh, controllate da un peso per obiettivo. Questo è il meccanismo standard per effetti come le espressioni facciali o l'animazione a forme.

Il `MorphTargetDeformer` contiene uno o più `MorphTargetChannel`. Ogni canale ha una lista di forme obiettivo — istanze di `Shape` costruite con lo stesso layout di vertici della mesh di base — e una lista di pesi, uno per obiettivo.

# **Aggiungere un morph target**
Questo esempio di codice crea una mesh di box e aggiunge un singolo morph target le cui posizioni sono raddoppiate, miscelato con peso 0.7:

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

# **Note sui formati di file**
I morph target funzionano in entrambe le direzioni tramite FBX, dove il deformer viene scritto come `BlendShape` con un `BlendShapeChannel` per canale.
