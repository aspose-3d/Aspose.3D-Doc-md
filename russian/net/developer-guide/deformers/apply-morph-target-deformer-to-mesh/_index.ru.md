---
title: Применение деформера морфинговых целей к мешу
type: docs
weight: 20
url: /ru/net/apply-morph-target-deformer-to-mesh/
description: "Aspose.3D for .NET позволяет добавлять морфинговые цели к мешу с помощью MorphTargetDeformer — заранее заданные целевые формы смешиваются с мешом по весу, что позволяет создавать такие эффекты, как мимика лица."
---

# **Применение деформера морфинговых целей к мешу**
Деформер морфинговых целей смешивает одну или несколько заранее заданных целевых форм с мешем, управляемое весом каждой цели. Это стандартный механизм для таких эффектов, как мимика лица или анимация по формам.

`MorphTargetDeformer` содержит один или несколько `MorphTargetChannel`. Каждый канал содержит список целевых форм — экземпляров `Shape`, построенных с той же вершинной компоновкой, что и базовый меш, — и список весов, по одному на цель.

# **Добавление морфинговой цели**
Этот пример кода создаёт меш-параллелепипед и добавляет одну морфинговую цель с позициями, увеличенными вдвое, смешанную с весом 0.7:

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

# **Замечания о файловых форматах**
Морфинговые цели корректно сохраняются через FBX, где деформер записывается как `BlendShape` с `BlendShapeChannel` на канал.
