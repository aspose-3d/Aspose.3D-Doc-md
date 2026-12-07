---
title: العمل مع المواد
type: docs
weight: 40
url: /ar/net/working-with-materials/
description: "Aspose.3D for .NET يتيح إرفاق مواد Lambert و Phong ومواد التصيير الفيزيائي (PBR) بعقد المشهد، وتحويل المواد التقليدية إلى PBR، وحفظها عبر التنسيقات الداعمة لـ PBR مثل glTF 2.0."
---

# **العمل مع المواد**

تحدد المادة كيفية استجابة السطح للضوء. يوفر Aspose.3D مادتين تظليل كلاسيكيتين — `LambertMaterial` (انتشار فقط) و `PhongMaterial` (يضيف الإبرازات واللمعان) — بالإضافة إلى `PbrMaterial` الفيزيائي المستخدم في التنسيقات الحديثة مثل glTF 2.0.

تُرفق المواد بالعقدة التي تحمل الهندسة:

{{< highlight "csharp" >}}
var scene = new Scene();
var box = scene.RootNode.CreateChildNode("box", new Box());

// A Phong material, the diffuse color components are in the 0..1 range
var phong = new PhongMaterial();
phong.DiffuseColor = new Vector3(1, 0.549, 0.039);
phong.SpecularColor = new Vector3(0.2, 0.2, 0.2);
phong.Shininess = 32;
box.Material = phong;

scene.Save("phong.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

## **مواد التصيير الفيزيائي**

تتبع `PbrMaterial` نموذج المعدنية-الخشونة: اللون الأساسي `Albedo`، و `MetallicFactor` (0 = عازل، 1 = معدن)، و `RoughnessFactor` (0 = مرآة، 1 = خشن تماماً). كل خانة نصوص PBR معروفة — albedo و normal و occlusion و emissive و metallic-roughness — مكشوفة كخاصية:

{{< highlight "csharp" >}}
var scene = new Scene();
var box = scene.RootNode.CreateChildNode("box", new Box());

PbrMaterial pbr = new PbrMaterial();
pbr.Albedo = new Vector3(1, 0.549, 0.039);
pbr.MetallicFactor = 0.2;
pbr.RoughnessFactor = 0.6;

box.Material = pbr;
// glTF 2.0 is the native format for PBR materials
scene.Save("pbr.glb", FileFormat.GLTF2);
{{< /highlight >}}

يحتوي ملف glTF المصدَّر على تعريف المادة القياسي `pbrMetallicRoughness`، لذا يعرض أي عارض متوافق مع glTF المادة كما صُممت.

## **تحويل مادة تقليدية إلى PBR**

يحوِّل `PbrMaterial.FromMaterial` المادة الكلاسيكية إلى مادة PBR — يصبح لون الانتشار هو albedo:

{{< highlight "csharp" >}}
var lambert = new LambertMaterial();
lambert.DiffuseColor = new Vector3(0.8, 0.4, 0.2);

PbrMaterial converted = PbrMaterial.FromMaterial(lambert);
Console.WriteLine("converted albedo: {0}", converted.Albedo); // (0.8 0.4 0.2)
{{< /highlight >}}

{{% alert color="primary" %}}

عند تصدير مشهد لا يزال يستخدم مواد تقليدية إلى glTF 2.0، يمكن للمُصدِّر إجراء التحويل نيابةً عنك — راجع [تخصيص تحويل المواد غير PBR إلى PBR](/3d/net/customize-non-pbr-to-pbr-materials-conversion-before-saving-3d-scenes-to-gltf-2-0-format/).

{{% /alert %}}
