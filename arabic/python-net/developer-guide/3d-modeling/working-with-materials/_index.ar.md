---
title: "العمل مع المواد"
type: docs
weight: 40
url: /ar/python-net/working-with-materials/
description: "يتيح Aspose.3D for Python via .NET إرفاق مواد Lambert وPhong ومواد الرسم المادي (PBR) بعُقد المشهد، وتحويل المواد التقليدية إلى PBR، وحفظها عبر الصيغ الداعمة لـ PBR مثل glTF 2.0."
---

# **العمل مع المواد**

تحدد المادة كيفية تفاعل السطح مع الضوء. يوفر Aspose.3D مادتين كلاسيكيتين للتظليل — `LambertMaterial` (انتشار فقط) و`PhongMaterial` (يضيف الإبرازات المرآوية واللمعان) — بالإضافة إلى مادة مادية `PbrMaterial` تستخدمها الصيغ الحديثة مثل glTF 2.0.

تُرفق المواد بالعقدة التي تحمل الهندسة:

{{< highlight "python" >}}
from aspose.threed import Scene, FileFormat
from aspose.threed.entities import Box
from aspose.threed.shading import PhongMaterial
from aspose.threed.utilities import Vector3

scene = Scene()
box = scene.root_node.create_child_node("box", Box())

# A Phong material, the diffuse color components are in the 0..1 range
phong = PhongMaterial()
phong.diffuse_color = Vector3(1.0, 0.549, 0.039)
phong.specular_color = Vector3(0.2, 0.2, 0.2)
phong.shininess = 32.0
box.material = phong

scene.save("phong.fbx", FileFormat.FBX7400ASCII)
{{< /highlight >}}

## **مواد الرسم المادي (PBR)**

تتبع `PbrMaterial` نموذج metalness-roughness: لون أساس `albedo`، و`metallic_factor` (0 = عازل، 1 = معدن)، و`roughness_factor` (0 = مرآة، 1 = خشن تمامًا). كل خانة نصوص PBR معروفة — albedo وnormal وocclusion وemissive وmetallic-roughness — مكشوفة كخاصية:

{{< highlight "python" >}}
from aspose.threed import Scene, FileFormat
from aspose.threed.entities import Box
from aspose.threed.shading import PbrMaterial
from aspose.threed.utilities import Vector3

scene = Scene()
box = scene.root_node.create_child_node("box", Box())

pbr = PbrMaterial()
pbr.albedo = Vector3(1.0, 0.549, 0.039)
pbr.metallic_factor = 0.2
pbr.roughness_factor = 0.6

box.material = pbr
# glTF 2.0 is the native format for PBR materials
scene.save("pbr.glb", FileFormat.GLTF2)
{{< /highlight >}}

يحمل ملف glTF المُصدَّر تعريف المادة القياسي `pbrMetallicRoughness`، لذا تُعرض المشهد بشكل متطابق في أي عارض متوافق مع glTF.

## **تحويل مادة تقليدية إلى PBR**

يحوّل `PbrMaterial.from_material` مادة كلاسيكية إلى مادة PBR — يصبح لون الانتشار هو قيمة albedo:

{{< highlight "python" >}}
from aspose.threed.shading import LambertMaterial, PbrMaterial

lambert = LambertMaterial()
lambert.diffuse_color = Vector3(0.8, 0.4, 0.2)

converted = PbrMaterial.from_material(lambert)
albedo = converted.albedo
print("converted albedo:", albedo.x, albedo.y, albedo.z)  # 0.8 0.4 0.2
{{< /highlight >}}
