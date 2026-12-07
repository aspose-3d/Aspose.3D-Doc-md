---
title: Arbeta med material
type: docs
weight: 40
url: /sv/net/working-with-materials/
description: "Aspose.3D for .NET låter dig fästa Lambert-, Phong- och fysiskt baserade (PBR-)material på scennoder, konvertera klassiska material till PBR och spara dem via PBR-kapabla format som glTF 2.0."
---

# **Arbeta med material**

Ett material definierar hur en yta reagerar på ljus. Aspose.3D har två klassiska skuggningsmaterial — `LambertMaterial` (endast diffus) och `PhongMaterial` (lägger till spekularhöjdpunkter och glans) — plus ett fysiskt baserat `PbrMaterial` som moderna format som glTF 2.0 använder.

Material fästs på noden som bär geometrin:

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

## **Fysiskt baserade material**

`PbrMaterial` följer metallic-roughness-modellen: en `Albedo`-basfärg, en `MetallicFactor` (0 = dielektrikum, 1 = metall) och en `RoughnessFactor` (0 = spegel, 1 = helt grov). Var och en av de välkända PBR-texturplatserna — albedo, normal, occlusion, emissive, metallic-roughness — exponeras som en egenskap:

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

Den exporterade glTF-filen innehåller standardmaterialdefinitionen `pbrMetallicRoughness` — så alla glTF-kompatibla visare renderar materialet som det är designat.

## **Konvertera ett klassiskt material till PBR**

`PbrMaterial.FromMaterial` konverterar ett klassiskt material till ett PBR-material — den diffusa färgen blir albedon:

{{< highlight "csharp" >}}
var lambert = new LambertMaterial();
lambert.DiffuseColor = new Vector3(0.8, 0.4, 0.2);

PbrMaterial converted = PbrMaterial.FromMaterial(lambert);
Console.WriteLine("converted albedo: {0}", converted.Albedo); // (0.8 0.4 0.2)
{{< /highlight >}}

{{% alert color="primary" %}}

Vid export av en scen som fortfarande använder klassiska material till glTF 2.0 kan exportören göra konverteringen åt dig — se [anpassa konverteringen från icke-PBR-material till PBR](/3d/net/customize-non-pbr-to-pbr-materials-conversion-before-saving-3d-scenes-to-gltf-2-0-format/).

{{% /alert %}}
