---
title: Apply Textures to PBR Materials
type: docs
weight: 12
url: /net/apply-textures-to-pbr-materials/
description: Aspose.3D for .NET lets you bind the full set of PBR texture slots - albedo, normal, metallic-roughness, occlusion and emissive - on a PbrMaterial, saved through glTF 2.0.
---

# **Apply Textures to PBR Materials**

A physically based `PbrMaterial` carries a set of well-defined texture slots that modern formats like glTF 2.0 store natively: the **albedo** (base color), **normal** (surface perturbations), **metallic-roughness** (the packed ORM-style map), **occlusion** (ambient shadowing) and **emissive** (self-illumination) textures. Each slot is a direct property of the material:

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

The exported GLB contains the standard glTF 2.0 material definition — `baseColorTexture`, `normalTexture`, `occlusionTexture`, `emissiveTexture` and `metallicRoughness` all present — so any glTF-compatible viewer renders the material as authored.

{{% alert color="primary" %}}

The glTF 2.0 metallic-roughness workflow packs metallic and roughness into the **G and B channels** of the `MetallicRoughness` texture — author that map accordingly rather than as separate grayscale images.

{{% /alert %}}

## **Read the Bound Textures Back**

Like any material, a `PbrMaterial` can be enumerated to inspect the texture slots actually bound (see [Apply Textures to 3D Objects](/3d/net/apply-textures-to-3d-objects/)) — or the slots can be read directly by property:

{{< highlight "csharp" >}}
PbrMaterial readBack = (PbrMaterial)box.Material;
Console.WriteLine("albedo texture: {0}", readBack.AlbedoTexture.FileName);
Console.WriteLine("normal texture: {0}", readBack.NormalTexture.FileName);
{{< /highlight >}}
