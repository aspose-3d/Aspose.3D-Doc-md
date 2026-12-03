---
title: Working with Materials
type: docs
weight: 40
url: /net/working-with-materials/
description: Aspose.3D for .NET lets you attach Lambert, Phong and physically based rendering (PBR) materials to scene nodes, convert legacy materials to PBR, and save them through PBR-capable formats like glTF 2.0.
---

# **Working with Materials**

A material defines how a surface reacts to light. Aspose.3D ships two classic shading materials — `LambertMaterial` (diffuse only) and `PhongMaterial` (adds specular highlights and shininess) — plus a physically based `PbrMaterial` used by modern formats such as glTF 2.0.

Materials are attached to the node that carries the geometry:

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

## **Physically Based Rendering Materials**

`PbrMaterial` follows the metallic-roughness model: an `Albedo` base color, a `MetallicFactor` (0 = dielectric, 1 = metal) and a `RoughnessFactor` (0 = mirror, 1 = fully rough). Each of the well-known PBR texture slots — albedo, normal, occlusion, emissive, metallic-roughness — is exposed as a property:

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

The exported glTF file carries the standard `pbrMetallicRoughness` material definition, so the scene renders identically in any glTF-compatible viewer.

## **Convert a Legacy Material to PBR**

`PbrMaterial.FromMaterial` converts a classic material into a PBR material — the diffuse color becomes the albedo:

{{< highlight "csharp" >}}
var lambert = new LambertMaterial();
lambert.DiffuseColor = new Vector3(0.8, 0.4, 0.2);

PbrMaterial converted = PbrMaterial.FromMaterial(lambert);
Console.WriteLine("converted albedo: {0}", converted.Albedo); // (0.8 0.4 0.2)
{{< /highlight >}}

{{% alert color="primary" %}}

When exporting a scene that still uses legacy materials to glTF 2.0, the exporter can convert them for you — see [customize non-PBR to PBR materials conversion](/3d/net/customize-non-pbr-to-pbr-materials-conversion-before-saving-3d-scenes-to-gltf-2-0-format/).

{{% /alert %}}
