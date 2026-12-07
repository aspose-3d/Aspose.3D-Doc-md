---
title: Работа с материалами
type: docs
weight: 40
url: /ru/net/working-with-materials/
description: "Aspose.3D for .NET позволяет присоединять к узлам сцены материалы Lambert, Phong и физически корректные (PBR) материалы, преобразовывать классические материалы в PBR и сохранять их через форматы с поддержкой PBR, например glTF 2.0."
---

# **Работа с материалами**

Материал определяет, как поверхность реагирует на свет. Aspose.3D предоставляет два классических материала затенения — `LambertMaterial` (только диффузный) и `PhongMaterial` (добавляет блики и блеск) — а также физически корректный `PbrMaterial`, используемый современными форматами вроде glTF 2.0.

Материалы присоединяются к узлу, несущему геометрию:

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

## **Физически корректные материалы**

`PbrMaterial` следует модели metallic-roughness: базовый цвет `Albedo`, `MetallicFactor` (0 = диэлектрик, 1 = металл) и `RoughnessFactor` (0 = зеркало, 1 = полностью шероховатый). Каждый из известных слотов текстур PBR — albedo, normal, occlusion, emissive, metallic-roughness — представлен свойством:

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

Экспортированный glTF-файл содержит стандартное определение материала `pbrMetallicRoughness`, поэтому любой glTF-совместимый просмотрщик отобразит материал так, как он был задан.

## **Преобразование классического материала в PBR**

`PbrMaterial.FromMaterial` преобразует классический материал в PBR — диффузный цвет становится albedo:

{{< highlight "csharp" >}}
var lambert = new LambertMaterial();
lambert.DiffuseColor = new Vector3(0.8, 0.4, 0.2);

PbrMaterial converted = PbrMaterial.FromMaterial(lambert);
Console.WriteLine("converted albedo: {0}", converted.Albedo); // (0.8 0.4 0.2)
{{< /highlight >}}

{{% alert color="primary" %}}

При экспорте сцены, всё ещё использующей классические материалы, в glTF 2.0 экспортёр может выполнить преобразование за вас — см. [настройку преобразования не-PBR материалов в PBR](/3d/net/customize-non-pbr-to-pbr-materials-conversion-before-saving-3d-scenes-to-gltf-2-0-format/).

{{% /alert %}}
