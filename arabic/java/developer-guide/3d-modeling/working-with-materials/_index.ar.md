---
title: "العمل مع المواد"
type: docs
weight: 40
url: /ar/java/working-with-materials/
description: "يتيح Aspose.3D for Java إرفاق مواد Lambert وPhong ومواد الرسم المادي (PBR) بعُقد المشهد، وتحويل المواد التقليدية إلى PBR، وحفظها عبر الصيغ الداعمة لـ PBR مثل glTF 2.0."
---

# **العمل مع المواد**

تحدد المادة كيفية تفاعل السطح مع الضوء. يوفر Aspose.3D مادتين كلاسيكيتين للتظليل — `LambertMaterial` (انتشار فقط) و`PhongMaterial` (يضيف الإبرازات المرآوية واللمعان) — بالإضافة إلى مادة مادية `PbrMaterial` تستخدمها الصيغ الحديثة مثل glTF 2.0.

تُرفق المواد بالعقدة التي تحمل الهندسة:

{{< highlight "java" >}}
Scene scene = new Scene();
Node box = scene.getRootNode().createChildNode("box", new Box());

// A Phong material, the diffuse color components are in the 0..1 range
PhongMaterial phong = new PhongMaterial();
phong.setDiffuseColor(new Vector3(1, 0.549, 0.039));
phong.setSpecularColor(new Vector3(0.2, 0.2, 0.2));
phong.setShininess(32);
box.setMaterial(phong);

scene.save("phong.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

## **مواد الرسم المادي (PBR)**

تتبع `PbrMaterial` نموذج metalness-roughness: لون أساس `Albedo`، و`MetallicFactor` (0 = عازل، 1 = معدن)، و`RoughnessFactor` (0 = مرآة، 1 = خشن تمامًا). كل خانة نصوص PBR معروفة — albedo وnormal وocclusion وemissive وmetallic-roughness — مكشوفة كخاصية:

{{< highlight "java" >}}
Scene scene = new Scene();
Node box = scene.getRootNode().createChildNode("box", new Box());

PbrMaterial pbr = new PbrMaterial();
pbr.setAlbedo(new Vector3(1, 0.549, 0.039));
pbr.setMetallicFactor(0.2);
pbr.setRoughnessFactor(0.6);

box.setMaterial(pbr);
// glTF 2.0 is the native format for PBR materials
scene.save("pbr.glb", FileFormat.GLTF2);
{{< /highlight >}}

يحمل ملف glTF المُصدَّر تعريف المادة القياسي `pbrMetallicRoughness`، لذا تُعرض المشهد بشكل متطابق في أي عارض متوافق مع glTF.

## **تحويل مادة تقليدية إلى PBR**

يحوّل `PbrMaterial.fromMaterial` مادة كلاسيكية إلى مادة PBR — يصبح لون الانتشار هو قيمة albedo:

{{< highlight "java" >}}
LambertMaterial lambert = new LambertMaterial();
lambert.setDiffuseColor(new Vector3(0.8, 0.4, 0.2));

PbrMaterial converted = PbrMaterial.fromMaterial(lambert);
Vector3 albedo = converted.getAlbedo();
System.out.println("converted albedo: " + albedo.x + " " + albedo.y + " " + albedo.z); // 0.8 0.4 0.2
{{< /highlight >}}
