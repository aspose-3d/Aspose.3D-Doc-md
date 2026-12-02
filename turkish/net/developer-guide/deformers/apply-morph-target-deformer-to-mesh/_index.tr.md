---
title: Bir mesh'e morph hedef deformer uygulamak
type: docs
weight: 20
url: /tr/net/apply-morph-target-deformer-to-mesh/
description: "Aspose.3D for .NET, bir MorphTargetDeformer ile mesh'e morph hedefleri eklemenizi sağlar: önceden tanımlanmış hedef şekiller ağırlığa göre mesh ile harmanlanır ve bu, yüz ifadeleri gibi etkinlikleri mümkün kılar."
---

# **Bir mesh'e morph hedef deformer uygulamak**
Bir morph hedef deformer, önceden tanımlanmış bir veya daha fazla hedef şekli bir mesh ile harmanlar ve her hedef için bir ağırlıkla denetlenir. Bu, yüz ifadeleri veya şekil anahtarı animasyonu gibi etkinlikler için standart mekanizmadır.

`MorphTargetDeformer`, bir veya daha fazla `MorphTargetChannel` içerir. Her kanal, temel mesh ile aynı vertex düzenine sahip `Shape` örneklerinden oluşan bir hedef şekil listesi ve her hedef için bir ağırlık içeren bir ağırlık listesi tutar.

# **Morph hedef eklemek**
Bu kod örneği bir kutu mesh oluşturur ve konumları iki katına çıkarılan, 0.7 ağırlığıyla harmanlanan tek bir morph hedefi ekler:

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

# **Dosya formatları hakkındaki notlar**
Morph hedefleri FBX üzerinden her iki yönde de çalışır; deformer, kanal başına bir `BlendShapeChannel` ile bir `BlendShape` olarak yazılır.
