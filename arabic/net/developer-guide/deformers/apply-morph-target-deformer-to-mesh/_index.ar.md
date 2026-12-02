---
title: تطبيق مشوه أهداف التشكل على شبكة
type: docs
weight: 20
url: /ar/net/apply-morph-target-deformer-to-mesh/
description: "يتيح Aspose.3D for .NET إضافة أهداف تشكل إلى الشبكة باستخدام MorphTargetDeformer — الأشكال الهدفية المعرفة مسبقًا تمتزج بالشبكة حسب الوزن مما يتيح تأثيرات مثل تعابير الوجه."
---

# **تطبيق مشوه أهداف التشكل على شبكة**
يمزج مشوه أهداف التشكل شكلًا هدفًا واحدًا أو أكثر معرفة مسبقًا على الشبكة، بتحكم وزن لكل هدف. هذه هي الآلية القياسية لتأثيرات مثل تعابير الوجه أو الحركة بالأشكال.

يحتوي `MorphTargetDeformer` على قناة `MorphTargetChannel` واحدة أو أكثر. لكل قناة قائمة أشكال هدفية — نسخ `Shape` مبنية بنفس تخطيط الرؤوس للشبكة الأساسية — وقائمة أوزان، وزن لكل هدف.

# **إضافة هدف تشكل**
ينشئ مثال الكود هذا شبكة صندوق ويضيف هدف تشكل واحدًا تتضاعف مواضعه بنحو الضعف، يمتزج بوزن 0.7:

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

# **ملاحظات حول صيغ الملفات**
أهداف التشكل تدعم الحفظ والتحميل عبر FBX، حيث يُكتب المشوه كـ`BlendShape` مع `BlendShapeChannel` لكل قناة.
