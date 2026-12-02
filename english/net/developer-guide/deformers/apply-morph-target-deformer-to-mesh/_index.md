---
title: Apply Morph Target Deformer to Mesh
type: docs
weight: 20
url: /net/apply-morph-target-deformer-to-mesh/
description: Aspose.3D for .NET lets you add morph targets to a mesh with a MorphTargetDeformer — pre-defined target shapes are blended onto the mesh by weight, enabling effects like facial expressions.
---

# **Apply Morph Target Deformer to Mesh**

A morph target deformer blends one or more pre-defined target shapes onto a mesh, controlled by a weight per target. This is the standard mechanism for effects like facial expressions or shape key animation.

The `MorphTargetDeformer` holds one or more `MorphTargetChannel`s. Each channel has a list of target shapes — `Shape` instances built from the same vertex layout as the base mesh — and a list of weights, one per target.

## **Adding a Morph Target**

This code example creates a box mesh and adds a single morph target whose positions are scaled by two, blended at weight 0.7:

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

## **Notes on File Formats**

Morph targets roundtrip through FBX, where the deformer is written as a `BlendShape` with a `BlendShapeChannel` per channel.
