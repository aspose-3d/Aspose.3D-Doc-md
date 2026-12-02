---
title: Aplicar un deformador de objetivos morfológicos a una malla
type: docs
weight: 20
url: /es/net/apply-morph-target-deformer-to-mesh/
description: "Aspose.3D for .NET permite añadir objetivos morfológicos a una malla con un MorphTargetDeformer: las formas objetivo predefinidas se mezclan en la malla por peso, lo que habilita efectos como expresiones faciales."
---

# **Aplicar un deformador de objetivos morfológicos a una malla**
Un deformador de objetivos morfológicos mezcla una o más formas objetivo predefinidas en una malla, controlado por un peso por objetivo. Este es el mecanismo estándar para efectos como expresiones faciales o animación por formas.

El `MorphTargetDeformer` contiene uno o más `MorphTargetChannel`. Cada canal tiene una lista de formas objetivo — instancias de `Shape` construidas con la misma disposición de vértices que la malla base — y una lista de pesos, uno por objetivo.

# **Añadir un objetivo morfológico**
Este ejemplo de código crea una malla de caja y añade un único objetivo morfológico cuyas posiciones se duplican, mezclado con peso 0.7:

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

# **Notas sobre los formatos de archivo**
Los objetivos morfológicos funcionan en ida y vuelta a través de FBX, donde el deformador se escribe como un `BlendShape` con un `BlendShapeChannel` por canal.
