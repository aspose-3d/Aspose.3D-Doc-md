---
title: Tillämpa en morph target-deformerare på ett mesh
type: docs
weight: 20
url: /sv/net/apply-morph-target-deformer-to-mesh/
description: "Aspose.3D for .NET låter dig lägga till morph targets till ett mesh med en MorphTargetDeformer: fördefinierade måttformer blandas på meshet efter vikt, vilket möjliggör effekter som ansiktsuttryck."
---

# **Tillämpa en morph target-deformerare på ett mesh**
En morph target-deformerare blandar en eller flera fördefinierade måttformer på ett mesh, styrt av en vikt per mål. Detta är standardmekanismen för effekter som ansiktsuttryck eller formnyckelanimation.

`MorphTargetDeformer` innehåller en eller flera `MorphTargetChannel`. Varje kanal har en lista av måttformer — `Shape`-instanser byggda med samma vertexlayout som basmeshet — och en lista av vikter, en per mål.

# **Lägga till en morph target**
Detta kodeexempel skapar ett box-mesh och lägger till en enda morph target vars positioner fördubblas, blandad med vikten 0.7:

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

# **Anmärkningar om filformat**
Morph targets fungerar i båda riktningarna via FBX, där deformeraren skrivs som en `BlendShape` med en `BlendShapeChannel` per kanal.
