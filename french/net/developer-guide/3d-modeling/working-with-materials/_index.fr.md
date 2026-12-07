---
title: Travailler avec les matériaux
type: docs
weight: 40
url: /fr/net/working-with-materials/
description: "Aspose.3D for .NET permet d'attacher des matériaux Lambert, Phong et à rendu physique (PBR) aux nœuds de scène, de convertir des matériaux classiques en PBR et de les enregistrer via des formats compatibles PBR comme glTF 2.0."
---

# **Travailler avec les matériaux**

Un matériau définit comment une surface réagit à la lumière. Aspose.3D fournit deux matériaux d'ombrage classiques — `LambertMaterial` (diffus uniquement) et `PhongMaterial` (ajoute reflets spéculaires et brillance) — ainsi qu'un `PbrMaterial` physique utilisé par les formats modernes comme glTF 2.0.

Les matériaux sont attachés au nœud portant la géométrie :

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

## **Matériaux à rendu physique**

`PbrMaterial` suit le modèle metallic-roughness : une couleur de base `Albedo`, un `MetallicFactor` (0 = diélectrique, 1 = métal) et un `RoughnessFactor` (0 = miroir, 1 = entièrement rugueux). Chacun des emplacements de texture PBR bien connus — albedo, normal, occlusion, emissive, metallic-roughness — est exposé en tant que propriété :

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

Le fichier glTF exporté contient la définition de matériau standard `pbrMetallicRoughness` — tout visualisateur compatible glTF rend donc le matériau tel qu'il a été conçu.

## **Convertir un matériau classique en PBR**

`PbrMaterial.FromMaterial` convertit un matériau classique en matériau PBR — la couleur diffuse devient l'albedo :

{{< highlight "csharp" >}}
var lambert = new LambertMaterial();
lambert.DiffuseColor = new Vector3(0.8, 0.4, 0.2);

PbrMaterial converted = PbrMaterial.FromMaterial(lambert);
Console.WriteLine("converted albedo: {0}", converted.Albedo); // (0.8 0.4 0.2)
{{< /highlight >}}

{{% alert color="primary" %}}

Lors de l'export d'une scène utilisant encore des matériaux classiques vers glTF 2.0, l'exportateur peut effectuer la conversion pour vous — voir [personnaliser la conversion des matériaux non-PBR en PBR](/3d/net/customize-non-pbr-to-pbr-materials-conversion-before-saving-3d-scenes-to-gltf-2-0-format/).

{{% /alert %}}
