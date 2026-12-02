---
title: تطبيق مشوه التسليك على شبكة
type: docs
weight: 10
url: /ar/net/apply-skin-deformer-to-mesh/
description: "يتيح Aspose.3D for .NET ربط الشبكة بهيكل عظمي باستخدام SkinDeformer — كل عظمة تتحكم في مجموعة فرعية من نقاط تحكم الشبكة من خلال أوزان المزج مما يتيح الحركة الهيكلية."
---

# **تطبيق مشوه التسليك على شبكة**
تعمل الحركة الهيكلية بإرفاق الشبكة بهيكل عظمي: يربط `SkinDeformer` نقاط تحكم الشبكة بعظمة واحدة أو أكثر، وتحريك عقد العظام يزيح أجزاء الشبكة التي تؤثر بها.

كل عظمة `Bone` في المشوه مرتبطة بعقدة `Node` في المشهد — عقدة العظمة — من خلال خاصية `Node`. يمكن ربط كل نقطة تحكم في الهندسة بأكثر من عظمة؛ وأوزان المزج لكل نقطة تحكم تحدد مدى تأثير كل عظمة على تلك النقطة.

# **إنشاء شبكة مسلَّكة**
ينشئ مثال الكود هذا شبكة صندوق طويلة، ويبني هيكلًا من عظمتين، ويربط النصف السفلي من الشبكة بالعظمة الأولى والنصف العلوي بالعظمة الثانية:

{{< highlight "csharp" >}}
using Aspose.ThreeD.Deformers;
// Create a scene with a tall box mesh
var scene = new Scene();
var mesh = new Box(1, 8, 1).ToMesh();

// Skeleton: bone1 at the root, bone2 as its child
var bone1Node = scene.RootNode.CreateChildNode("bone1");
var bone2Node = bone1Node.CreateChildNode("bone2");

// Create the skin deformer, each bone is linked to a skeleton node
var skin = new SkinDeformer("skin");
var bone1 = new Bone("bone1");
bone1.Node = bone1Node;
var bone2 = new Bone("bone2");
bone2.Node = bone2Node;
skin.Bones.Add(bone1);
skin.Bones.Add(bone2);

// Blend weights per control point: lower half follows bone1, upper half follows bone2
for (int i = 0; i < mesh.ControlPoints.Count; i++)
{
    var cp = mesh.ControlPoints[i];
    double weight = cp.Y >= 0 ? 1.0 : 0.0;
    bone1.SetWeight(i, 1.0 - weight);
    bone2.SetWeight(i, weight);
}

// Attach the deformer to the mesh and add the mesh to the scene
mesh.Deformers.Add(skin);
scene.RootNode.CreateChildNode("skinned-box", mesh);

// Save to FBX, the skin and its bones are written as deformer clusters
scene.Save("skinned.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

# **تحريك العظام**
العظام عقد مشهد عادية، لذا يمكن تحريكها بحركة الإطارات المفتاحية كأي عقدة أخرى — تحريك تحويلة عقدة العظمة يشوه الشبكة المسلَّكة، انظر [إضافة خاصية حركة وإعداد كاميرا هدف في مستند ثلاثي الأبعاد](/3d/ar/net/add-animation-property-and-setup-target-camera-in-3d-document/).

# **ملاحظات حول صيغ الملفات**
التسليك يدعم الحفظ والتحميل عبر FBX حيث تُكتب كل عظمة كعنقود مشوه.

{% alert color="primary" %}

مصدِّر glTF 2.0 لا يكتب التسليك حاليًا — المشهد الذي يحتوي على `SkinDeformer` المحفوظ بصيغة glTF 2.0 يحتفظ بالهندسة فقط دون تحذير. إذا كنت بحاجة إلى الهيكل العظمي في glTF، صدِّر إلى FBX وحوِّل باستخدام أداة خارجية في الوقت الحالي.

{% /alert %}
