---
title: Применение текстур к PBR-материалам
type: docs
weight: 12
url: /ru/net/apply-textures-to-pbr-materials/
description: "Aspose.3D for .NET позволяет привязать полный набор слотов текстур PBR — albedo, normal, metallic-roughness, occlusion и emissive — на PbrMaterial с сохранением через glTF 2.0."
---

# **Применение текстур к PBR-материалам**

Физически корректный `PbrMaterial` несёт набор чётко определённых слотов текстур, которые современные форматы вроде glTF 2.0 хранят нативно: **albedo** (базовый цвет), **normal** (возмущения поверхности), **metallic-roughness** (упакованная карта в стиле ORM), **occlusion** ( ambient-затенение) и **emissive** (самосвечение). Каждый слот — прямое свойство материала:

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

Экспортированный GLB содержит стандартное определение материала glTF 2.0 — `baseColorTexture`, `normalTexture`, `occlusionTexture`, `emissiveTexture` и `metallicRoughness` все присутствуют — любой glTF-совместимый просмотрщик отобразит материал как задумано.

{{% alert color="primary" %}}

Рабочий процесс metallic-roughness glTF 2.0 упаковывает металличность и шероховатость в **каналы G и B** текстуры `MetallicRoughness` — создавайте эту карту соответствующим образом, а не отдельными изображениями в градациях серого.

{{% /alert %}}

## **Чтение привязанных текстур**

Как и любой материал, `PbrMaterial` можно перечислить, чтобы проверить фактически привязанные слоты текстур (см. [Применение текстур к 3D-объектам](/3d/net/apply-textures-to-3d-objects/)) — или слоты читаются напрямую по свойству:

{{< highlight "csharp" >}}
PbrMaterial readBack = (PbrMaterial)box.Material;
Console.WriteLine("albedo texture: {0}", readBack.AlbedoTexture.FileName);
Console.WriteLine("normal texture: {0}", readBack.NormalTexture.FileName);
{{< /highlight >}}
