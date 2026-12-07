---
title: Apply Textures to PBR Materials
type: docs
weight: 12
url: /java/apply-textures-to-pbr-materials/
description: Aspose.3D for Java lets you bind the full set of PBR texture slots - albedo, normal, metallic-roughness, occlusion and emissive - on a PbrMaterial, saved through glTF 2.0.
---

# **Apply Textures to PBR Materials**

A physically based `PbrMaterial` carries a set of well-defined texture slots that modern formats like glTF 2.0 store natively: the **albedo** (base color), **normal** (surface perturbations), **metallic-roughness** (the packed ORM-style map), **occlusion** (ambient shadowing) and **emissive** (self-illumination) textures. Each slot is a direct property of the material:

{{< highlight "java" >}}
Scene scene = new Scene();
Node box = scene.getRootNode().createChildNode("box", new Box());

PbrMaterial pbr = new PbrMaterial();
pbr.setAlbedo(new Vector3(1, 0.549, 0.039));
Texture albedo = new Texture();
albedo.setFileName("albedo.png");
pbr.setAlbedoTexture(albedo);
Texture normal = new Texture();
normal.setFileName("normal.png");
pbr.setNormalTexture(normal);
Texture mr = new Texture();
mr.setFileName("metallic-roughness.png");
pbr.setMetallicRoughness(mr);
Texture occ = new Texture();
occ.setFileName("occlusion.png");
pbr.setOcclusionTexture(occ);
Texture emis = new Texture();
emis.setFileName("emissive.png");
pbr.setEmissiveTexture(emis);
pbr.setEmissiveColor(new Vector3(0.1, 0.1, 0.1));

box.setMaterial(pbr);
// glTF 2.0 stores every PBR slot natively
scene.save("pbr-textured.glb", FileFormat.GLTF2);
{{< /highlight >}}

The exported GLB contains the standard glTF 2.0 material definition — `baseColorTexture`, `normalTexture`, `occlusionTexture`, `emissiveTexture` and `metallicRoughness` all present — so any glTF-compatible viewer renders the material as authored.

{{% alert color="primary" %}}

The glTF 2.0 metallic-roughness workflow packs metallic and roughness into the **G and B channels** of the `MetallicRoughness` texture — author that map accordingly rather than as separate grayscale images.

{{% /alert %}}

## **Read the Bound Textures Back**

Like any material, a `PbrMaterial` can be enumerated to inspect the texture slots actually bound (see [Apply Textures to 3D Objects](/3d/java/apply-textures-to-3d-objects/)) — or the slots can be read directly by property:

{{< highlight "java" >}}
PbrMaterial readBack = (PbrMaterial) box.getMaterial();
System.out.println("albedo texture: " + readBack.getAlbedoTexture().getFileName());
System.out.println("normal texture: " + readBack.getNormalTexture().getFileName());
{{< /highlight >}}
