---
title: Применение текстур к 3D-объектам
type: docs
weight: 10
url: /ru/net/apply-textures-to-3d-objects/
description: "Aspose.3D for .NET позволяет привязывать текстурные изображения к слотам материала — текстура ссылается на внешний файл изображения, а экспорт glTF 2.0 может встроить все внешние ресурсы в один автономный файл."
---

# **Применение текстур к 3D-объектам**

Материал определяет, как поверхность реагирует на свет, а текстуры, привязанные к слотам материала, поставляют сами изображения — диффузный цвет, блики, карты нормалей и так далее. Aspose.3D представляет текстуру изображения классом `Texture`; она ссылается на внешний файл изображения, а геометрия обращается к текстуре через материал, к которому она привязана.

## **Назначение диффузной текстуры**

Этот пример кода создаёт бокс, назначает ему текстурированный `LambertMaterial` и сохраняет сцену в FBX:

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

`Material.MapDiffuse` — одно из предопределённых имён слотов; класс также определяет `MapSpecular`, `MapEmissive`, `MapAmbient` и `MapNormal`. Слоты, для которых формат не имеет собственного представления, преобразуются или отбрасываются экспортёром при сохранении.

## **Чтение текстурных слотов материала**

`Material` можно перечислить, чтобы проверить привязанные текстурные слоты — каждый `TextureSlot` раскрывает имя слота и текстуру:

{{< highlight "csharp" >}}
foreach (var slot in (LambertMaterial)box.Material)
{
    Console.WriteLine("Slot {0}: {1}", slot.SlotName, slot.Texture.Name);
}
{{< /highlight >}}

Материал из примера печатает свой диффузный слот:

```
Slot DiffuseColor: crate
```

`Material.GetTexture(slotName)` возвращает текстуру одного слота напрямую.

## **Встраивание текстур в один glTF-файл**

Экспорт glTF 2.0 может встраивать все внешние ресурсы как base64 data URI, создавая один автономный файл — установите `EmbedAssets` в `GltfSaveOptions`:

{{< highlight "csharp" >}}
var gltfOpt = new GltfSaveOptions(FileFormat.GLTF2);
gltfOpt.EmbedAssets = true;
scene.Save("textured.gltf", gltfOpt);
{{< /highlight >}}
