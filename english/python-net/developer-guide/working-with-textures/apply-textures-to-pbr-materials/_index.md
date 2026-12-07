---
title: Apply Textures to PBR Materials
type: docs
weight: 12
url: /python-net/apply-textures-to-pbr-materials/
description: Aspose.3D for Python via .NET lets you bind the full set of PBR texture slots - albedo, normal, metallic-roughness, occlusion and emissive - on a PbrMaterial, saved through glTF 2.0.
---

# **Apply Textures to PBR Materials**

A physically based `PbrMaterial` carries a set of well-defined texture slots that modern formats like glTF 2.0 store natively: the **albedo** (base color), **normal** (surface perturbations), **metallic-roughness** (the packed ORM-style map), **occlusion** (ambient shadowing) and **emissive** (self-illumination) textures. Each slot is a direct property of the material:

{{< highlight "python" >}}
from aspose.threed import Scene, FileFormat
from aspose.threed.entities import Box
from aspose.threed.shading import PbrMaterial, Texture
from aspose.threed.utilities import Vector3

scene = Scene()
box = scene.root_node.create_child_node("box", Box())

pbr = PbrMaterial()
pbr.albedo = Vector3(1.0, 0.549, 0.039)
albedo = Texture()
albedo.file_name = "albedo.png"
pbr.albedo_texture = albedo
normal = Texture()
normal.file_name = "normal.png"
pbr.normal_texture = normal
mr = Texture()
mr.file_name = "metallic-roughness.png"
pbr.metallic_roughness = mr
occ = Texture()
occ.file_name = "occlusion.png"
pbr.occlusion_texture = occ
emis = Texture()
emis.file_name = "emissive.png"
pbr.emissive_texture = emis
pbr.emissive_color = Vector3(0.1, 0.1, 0.1)

box.material = pbr
# glTF 2.0 stores every PBR slot natively
scene.save("pbr-textured.glb", FileFormat.GLTF2)
{{< /highlight >}}

The exported GLB contains the standard glTF 2.0 material definition — `baseColorTexture`, `normalTexture`, `occlusionTexture`, `emissiveTexture` and `metallicRoughness` all present — so any glTF-compatible viewer renders the material as authored.

{{% alert color="primary" %}}

The glTF 2.0 metallic-roughness workflow packs metallic and roughness into the **G and B channels** of the `MetallicRoughness` texture — author that map accordingly rather than as separate grayscale images.

{{% /alert %}}

## **Read the Bound Textures Back**

Like any material, a `PbrMaterial` can be enumerated to inspect the texture slots actually bound (see [Apply Textures to 3D Objects](/3d/python-net/apply-textures-to-3d-objects/)) — or the slots can be read directly by property:

{{< highlight "python" >}}
from aspose import pycore
from aspose.threed.shading import Texture

# the material and its texture slots are base-typed - cast to reach the subclass members
read_back = pycore.as_of(box.material, PbrMaterial)
albedo_tex = pycore.as_of(read_back.albedo_texture, Texture)
print("albedo texture:", albedo_tex.file_name)
{{< /highlight >}}
