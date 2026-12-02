---
title: Einen Morph-Target-Deformer auf ein Mesh anwenden
type: docs
weight: 20
url: /de/net/apply-morph-target-deformer-to-mesh/
description: "Aspose.3D for .NET ermöglicht das Hinzufügen von Morph Targets zu einem Mesh mit einem MorphTargetDeformer — vordefinierte Zielformen werden gewichtet in das Mesh eingeblendet und ermöglichen Effekte wie Gesichtsausdrücke."
---

# **Einen Morph-Target-Deformer auf ein Mesh anwenden**
Ein Morph-Target-Deformer blendet eine oder mehrere vordefinierte Zielformen in ein Mesh ein, gesteuert durch ein Gewicht pro Ziel. Dies ist der Standardmechanismus für Effekte wie Gesichtsausdrücke oder Shape-Key-Animation.

Der `MorphTargetDeformer` enthält einen oder mehrere `MorphTargetChannel`. Jeder Kanal besitzt eine Liste von Zielformen — `Shape`-Instanzen mit demselben Vertex-Layout wie das Basismesh — und eine Liste von Gewichten, eines pro Ziel.

# **Einen Morph Target hinzufügen**
Dieses Codebeispiel erstellt ein Box-Mesh und fügt einen einzelnen Morph Target hinzu, dessen Positionen verdoppelt und mit dem Gewicht 0.7 eingeblendet werden:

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

# **Hinweise zu Dateiformaten**
Morph Targets funktionieren in beiden Richtungen über FBX, wobei der Deformer als `BlendShape` mit einem `BlendShapeChannel` pro Kanal geschrieben wird.
