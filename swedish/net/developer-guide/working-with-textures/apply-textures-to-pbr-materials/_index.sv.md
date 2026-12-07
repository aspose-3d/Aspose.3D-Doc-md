---
title: Applicera texturer på PBR-material
type: docs
weight: 12
url: /sv/net/apply-textures-to-pbr-materials/
description: "Aspose.3D for .NET låter dig binda hela uppsättningen PBR-texturplatser — albedo, normal, metallic-roughness, occlusion och emissive — på ett PbrMaterial, sparat via glTF 2.0."
---

# **Applicera texturer på PBR-material**

Ett fysiskt baserat `PbrMaterial` bär en väldefinerad uppsättning texturplatser som moderna format som glTF 2.0 lagrar nativt: **albedo** (basfärg), **normal** (ytperturbationer), **metallic-roughness** (den packade ORM-liknande kartan), **occlusion** (omgivningsskuggning) och **emissive** (självbelysning). Varje plats är en direkt egenskap hos materialet:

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

Den exporterade GLB:n innehåller standardmaterialdefinitionen glTF 2.0 — `baseColorTexture`, `normalTexture`, `occlusionTexture`, `emissiveTexture` och `metallicRoughness` alla närvarande — alla glTF-kompatibla visare renderar materialet som det är designat.

{{% alert color="primary" %}}

glTF 2.0:s metallic-roughness-arbetsflöde packar metallicitet och grovhet i **G- och B-kanalerna** på `MetallicRoughness`-texturen — skapa den kartan därefter istället för som separata gråskalebilder.

{{% /alert %}}

## **Läsa tillbaka de bundna textureerna**

Som vilket material som helst kan ett `PbrMaterial` itereras för att inspektera de faktiskt bundna texturplatserna (se [Applicera texturer på 3D-objekt](/3d/sv/apply-textures-to-3d-objects/)) — eller platserna läses direkt via egenskap:

{{< highlight "csharp" >}}
PbrMaterial readBack = (PbrMaterial)box.Material;
Console.WriteLine("albedo texture: {0}", readBack.AlbedoTexture.FileName);
Console.WriteLine("normal texture: {0}", readBack.NormalTexture.FileName);
{{< /highlight >}}
