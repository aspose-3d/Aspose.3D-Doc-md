---
title: تطبيق النسيج على مواد PBR
type: docs
weight: 12
url: /ar/net/apply-textures-to-pbr-materials/
description: "Aspose.3D for .NET يتيح ربط المجموعة الكاملة من خانات نصوص PBR — albedo و normal و metallic-roughness و occlusion و emissive — على PbrMaterial مع الحفظ عبر glTF 2.0."
---

# **تطبيق النسيج على مواد PBR**

تحمل `PbrMaterial` الفيزيائية مجموعة محددة جيداً من خانات النسيج التي تخزنها التنسيقات الحديثة مثل glTF 2.0 أصلياً: **albedo** (اللون الأساسي) و **normal** (اضطرابات السطح) و **metallic-roughness** (الخريطة المعبأة على طراز ORM) و **occlusion** (التظليل المحيطي) و **emissive** (الإضاءة الذاتية). كل خانة خاصية مباشرة للمادة:

{{< highlight "csharp" >}}
Scene scene = new Scene();
var box = scene.RootNode.CreateChildNode("box", new Box());

PbrMaterial pbr = new PbrMaterial();
pbr.Albedo = new Vector3(1, 0.549, 0.039);
pbr.AlbedoTexture = new Texture() { FileName = "albedo.png" };
pbr.NormalTexture = new Texture() { FileName = "normal.png" };
pbr.MetallicRoughness = new Texture() { FileName = "metallic-roughness.png" };
pbr.OcclusionTexture = new Texture() { FileName = "occlusion.png" };
pbr.EmissiveTexture = new Texture() { FileName = "emissive.png" };
pbr.EmissiveColor = new Vector3(0.1, 0.1, 0.1);

box.Material = pbr;
// glTF 2.0 stores every PBR slot natively
scene.Save("pbr-textured.glb", FileFormat.GLTF2);
{{< /highlight >}}

يحتوي ملف GLB المصدَّر على تعريف المادة القياسي لـ glTF 2.0 — `baseColorTexture` و `normalTexture` و `occlusionTexture` و `emissiveTexture` و `metallicRoughness` كلها حاضرة — فيعرض أي عارض متوافق مع glTF المادة كما صُممت.

{{% alert color="primary" %}}

تعبئ سير عمل metallic-roughness في glTF 2.0 المعدنية والخشونة في **قناتي G و B** لنسيج `MetallicRoughness` — صمّم هذه الخريطة وفقاً لذلك وليس كصور رمادية منفصلة.

{{% /alert %}}

## **قراءة النسيج المرتبطة مرة أخرى**

مثل أي مادة، يمكن تعداد `PbrMaterial` لفحص خانات النسيج المرتبطة فعلياً (انظر [تطبيق النسيج على كائنات ثلاثية الأبعاد](/3d/net/apply-textures-to-3d-objects/)) — أو تُقرأ الخانات مباشرة بالخاصية:

{{< highlight "csharp" >}}
PbrMaterial readBack = (PbrMaterial)box.Material;
Console.WriteLine("albedo texture: {0}", readBack.AlbedoTexture.FileName);
Console.WriteLine("normal texture: {0}", readBack.NormalTexture.FileName);
{{< /highlight >}}
