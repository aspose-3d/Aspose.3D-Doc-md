---
title: Working with Materials
type: docs
weight: 40
url: /nodejs-java/working-with-materials/
description: Aspose.3D lets you attach Lambert, Phong and physically based rendering (PBR) materials to scene nodes, convert legacy materials to PBR, and save them through PBR-capable formats like glTF 2.0.
---

# **Working with Materials**

A material defines how a surface reacts to light. Aspose.3D ships two classic shading materials — `LambertMaterial` (diffuse only) and `PhongMaterial` (adds specular highlights and shininess) — plus a physically based `PbrMaterial` used by modern formats such as glTF 2.0.

Materials are attached to the node that carries the geometry:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

var scene = new aspose.threed.Scene();
var box = scene.getRootNode().createChildNode("box", new aspose.threed.Box());

// A Phong material, the diffuse color components are in the 0..1 range
var phong = new aspose.threed.PhongMaterial();
phong.setDiffuseColor(new aspose.threed.Vector3(1.0, 0.549, 0.039));
phong.setSpecularColor(new aspose.threed.Vector3(0.2, 0.2, 0.2));
phong.setShininess(32.0);
box.setMaterial(phong);

scene.save("phong.fbx", aspose.threed.FileFormat.FBX7400ASCII);
{{< /highlight >}}

## **Physically Based Rendering Materials**

`PbrMaterial` follows the metallic-roughness model: an `albedo` base color, a `metallicFactor` (0 = dielectric, 1 = metal) and a `roughnessFactor` (0 = mirror, 1 = fully rough). Each of the well-known PBR texture slots — albedo, normal, occlusion, emissive, metallic-roughness — is exposed as a property:

{{< highlight "java" >}}
var scene = new aspose.threed.Scene();
var box = scene.getRootNode().createChildNode("box", new aspose.threed.Box());

var pbr = new aspose.threed.PbrMaterial();
pbr.setAlbedo(new aspose.threed.Vector3(1.0, 0.549, 0.039));
pbr.setMetallicFactor(0.2);
pbr.setRoughnessFactor(0.6);

box.setMaterial(pbr);
// glTF 2.0 is the native format for PBR materials
scene.save("pbr.glb", aspose.threed.FileFormat.GLTF2);
{{< /highlight >}}

The exported glTF file carries the standard `pbrMetallicRoughness` material definition, so the scene renders identically in any glTF-compatible viewer.

## **Convert a Legacy Material to PBR**

`PbrMaterial.fromMaterial` converts a classic material into a PBR material — the diffuse color becomes the albedo:

{{< highlight "java" >}}
var lambert = new aspose.threed.LambertMaterial();
lambert.setDiffuseColor(new aspose.threed.Vector3(0.8, 0.4, 0.2));

var converted = aspose.threed.PbrMaterial.fromMaterial(lambert);
var albedo = converted.getAlbedo();
console.log("converted albedo: " + albedo.x + " " + albedo.y + " " + albedo.z); // 0.8 0.4 0.2
{{< /highlight >}}
