---
title: Appliquer des textures aux matériaux PBR
type: docs
weight: 12
url: /fr/net/apply-textures-to-pbr-materials/
description: "Aspose.3D for .NET permet de lier l'ensemble complet des emplacements de textures PBR — albedo, normal, metallic-roughness, occlusion et emissive — sur un PbrMaterial, enregistré via glTF 2.0."
---

# **Appliquer des textures aux matériaux PBR**

Un `PbrMaterial` physique transporte un ensemble bien défini d'emplacements de textures que les formats modernes comme glTF 2.0 stockent nativement : **albedo** (couleur de base), **normal** (perturbations de surface), **metallic-roughness** (carte packée de style ORM), **occlusion** (occlusion ambiante) et **emissive** (auto-éclairage). Chaque emplacement est une propriété directe du matériau :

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

Le GLB exporté contient la définition de matériau standard glTF 2.0 — `baseColorTexture`, `normalTexture`, `occlusionTexture`, `emissiveTexture` et `metallicRoughness` tous présents — tout visualisateur compatible glTF rend le matériau tel que conçu.

{{% alert color="primary" %}}

Le workflow metallic-roughness de glTF 2.0 packe la métallité et la rugosité dans les **canaux G et B** de la texture `MetallicRoughness` — conçois cette carte en conséquence plutôt qu'en images en niveaux de gris séparées.

{{% /alert %}}

## **Relire les textures liées**

Comme tout matériau, un `PbrMaterial` peut être énuméré pour inspecter les emplacements de texture réellement liés (voir [Appliquer des textures aux objets 3D](/3d/net/apply-textures-to-3d-objects/)) — ou les emplacements se lisent directement par propriété :

{{< highlight "csharp" >}}
PbrMaterial readBack = (PbrMaterial)box.Material;
Console.WriteLine("albedo texture: {0}", readBack.AlbedoTexture.FileName);
Console.WriteLine("normal texture: {0}", readBack.NormalTexture.FileName);
{{< /highlight >}}
