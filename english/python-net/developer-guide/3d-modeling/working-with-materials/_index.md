---
title: Working with Materials
type: docs
weight: 40
url: /python-net/working-with-materials/
description: Aspose.3D for Python via .NET lets you attach Lambert, Phong and physically based rendering (PBR) materials to scene nodes, convert legacy materials to PBR, and save them through PBR-capable formats like glTF 2.0.
---

# **Working with Materials**

A material defines how a surface reacts to light. Aspose.3D ships two classic shading materials — `LambertMaterial` (diffuse only) and `PhongMaterial` (adds specular highlights and shininess) — plus a physically based `PbrMaterial` used by modern formats such as glTF 2.0.

Materials are attached to the node that carries the geometry:

{{< highlight "python" >}}
from aspose.threed import Scene, FileFormat
from aspose.threed.entities import Box
from aspose.threed.shading import PhongMaterial
from aspose.threed.utilities import Vector3

scene = Scene()
box = scene.root_node.create_child_node("box", Box())

# A Phong material, the diffuse color components are in the 0..1 range
phong = PhongMaterial()
phong.diffuse_color = Vector3(1.0, 0.549, 0.039)
phong.specular_color = Vector3(0.2, 0.2, 0.2)
phong.shininess = 32.0
box.material = phong

scene.save("phong.fbx", FileFormat.FBX7400ASCII)
{{< /highlight >}}

## **Physically Based Rendering Materials**

`PbrMaterial` follows the metallic-roughness model: an `albedo` base color, a `metallic_factor` (0 = dielectric, 1 = metal) and a `roughness_factor` (0 = mirror, 1 = fully rough). Each of the well-known PBR texture slots — albedo, normal, occlusion, emissive, metallic-roughness — is exposed as a property:

{{< highlight "python" >}}
from aspose.threed import Scene, FileFormat
from aspose.threed.entities import Box
from aspose.threed.shading import PbrMaterial
from aspose.threed.utilities import Vector3

scene = Scene()
box = scene.root_node.create_child_node("box", Box())

pbr = PbrMaterial()
pbr.albedo = Vector3(1.0, 0.549, 0.039)
pbr.metallic_factor = 0.2
pbr.roughness_factor = 0.6

box.material = pbr
# glTF 2.0 is the native format for PBR materials
scene.save("pbr.glb", FileFormat.GLTF2)
{{< /highlight >}}

The exported glTF file carries the standard `pbrMetallicRoughness` material definition, so the scene renders identically in any glTF-compatible viewer.

## **Convert a Legacy Material to PBR**

`PbrMaterial.from_material` converts a classic material into a PBR material — the diffuse color becomes the albedo:

{{< highlight "python" >}}
from aspose.threed.shading import LambertMaterial, PbrMaterial

lambert = LambertMaterial()
lambert.diffuse_color = Vector3(0.8, 0.4, 0.2)

converted = PbrMaterial.from_material(lambert)
albedo = converted.albedo
print("converted albedo:", albedo.x, albedo.y, albedo.z)  # 0.8 0.4 0.2
{{< /highlight >}}
