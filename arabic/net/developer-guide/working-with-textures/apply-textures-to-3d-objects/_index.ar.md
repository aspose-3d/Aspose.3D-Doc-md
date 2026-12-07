---
title: تطبيق النسيج على كائنات ثلاثية الأبعاد
type: docs
weight: 10
url: /ar/net/apply-textures-to-3d-objects/
description: "Aspose.3D for .NET يتيح ربط صور النسيج بخانات المادة — يشير النسيج إلى ملف صورة خارجي، ويمكن لتصدير glTF 2.0 تضمين كل الأصول الخارجية في ملف واحد مكتفٍ ذاتياً."
---

# **تطبيق النسيج على كائنات ثلاثية الأبعاد**

تحدد المادة كيفية استجابة السطح للضوء، وتوفر النسيج المرتبط بخانات المادة الصور الفعلية — لون الانتشار والإبرازات وخرائط normals وما إلى ذلك. يمثل Aspose.3D نسيج الصورة بالصف `Texture`؛ يشير إلى ملف صورة خارجي، وتشير الهندسة إلى النسيج عبر المادة المرتبطة به.

## **تعيين نسيج الانتشار**

ينشئ مثال الكود هذا صندوقاً، ويعيّن له `LambertMaterial` بنسيج، ويحفظ المشهد بصيغة FBX:

{{< highlight "csharp" >}}
Scene scene = new Scene();
var box = scene.RootNode.CreateChildNode("box", new Box());

// Create the material and the texture, the texture references an external image file
LambertMaterial mat = new LambertMaterial();
Texture tex = new Texture();
tex.Name = "crate";
tex.FileName = "crate.png";
// Assign the texture to the diffuse slot of the material
mat.SetTexture(Material.MapDiffuse, tex);

// Bind the material to the node's entity
box.Material = mat;

// Save the scene, the FBX file references the image file
scene.Save("textured.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

`Material.MapDiffuse` أحد أسماء الخانات المعرَّفة مسبقاً — يعرف الصف أيضاً `MapSpecular` و `MapEmissive` و `MapAmbient` و `MapNormal`. الخانات التي لا يمثلها التنسيق أصلاً تُترجم أو تُسقط عند الحفظ.

## **قراءة خانات نسيج المادة**

يمكن تعداد `Material` لفحص خانات النسيج المرتبطة — كل `TextureSlot` يكشف اسم الخانة والنسيج:

{{< highlight "csharp" >}}
foreach (var slot in (LambertMaterial)box.Material)
{
    Console.WriteLine("Slot {0}: {1}", slot.SlotName, slot.Texture.Name);
}
{{< /highlight >}}

يطبع مثال المادة خانة الانتشار الخاصة به:

```
Slot DiffuseColor: crate
```

يعيد `Material.GetTexture(slotName)` نسيج خانة واحدة مباشرة.

## **تضمين النسيج في ملف glTF واحد**

يمكن لتصدير glTF 2.0 تضمين كل الأصول الخارجية كـ base64 data URI، مما ينتج ملفاً واحداً مكتفياً ذاتياً — اضبط `EmbedAssets` في `GltfSaveOptions`:

{{< highlight "csharp" >}}
var gltfOpt = new GltfSaveOptions(FileFormat.GLTF2);
gltfOpt.EmbedAssets = true;
scene.Save("textured.gltf", gltfOpt);
{{< /highlight >}}
