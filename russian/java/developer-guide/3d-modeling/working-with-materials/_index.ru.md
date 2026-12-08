---
title: "Работа с материалами"
type: docs
weight: 40
url: /ru/java/working-with-materials/
description: "Aspose.3D for Java позволяет прикреплять к узлам сцены материалы Lambert, Phong и физически корректные (PBR), преобразовывать классические материалы в PBR и сохранять их в форматы с поддержкой PBR, такие как glTF 2.0."
---

# **Работа с материалами**

Материал определяет, как поверхность реагирует на свет. Aspose.3D поставляет два классических затенющих материала — `LambertMaterial` (только рассеивание) и `PhongMaterial` (добавляет зеркальные блики и блеск) — а также физически корректный `PbrMaterial`, используемый современными форматами, такими как glTF 2.0.

Материалы прикрепляются к узлу, который несет геометрию:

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

## **Физически корректные материалы (PBR)**

`PbrMaterial` следует модели metalness-roughness: базовый цвет `Albedo`, `MetallicFactor` (0 = диэлектрик, 1 = металл) и `RoughnessFactor` (0 = зеркало, 1 = полностью шероховатый). Каждый из известных слотов PBR-текстур — albedo, normal, occlusion, emissive, metallic-roughness — доступен как свойство:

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

Экспортированный glTF-файл несет стандартное определение материала `pbrMetallicRoughness`, поэтому сцена выглядит одинаково в любом glTF-совместимом просмотрщике.

## **Преобразование классического материала в PBR**

`PbrMaterial.fromMaterial` преобразует классический материал в PBR-материал — рассеянный цвет становится альбедо:

{{< highlight "java" >}}
LambertMaterial lambert = new LambertMaterial();
lambert.setDiffuseColor(new Vector3(0.8, 0.4, 0.2));

PbrMaterial converted = PbrMaterial.fromMaterial(lambert);
Vector3 albedo = converted.getAlbedo();
System.out.println("converted albedo: " + albedo.x + " " + albedo.y + " " + albedo.z); // 0.8 0.4 0.2
{{< /highlight >}}
