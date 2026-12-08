---
title: "Arbeta med material"
type: docs
weight: 40
url: /sv/python-net/working-with-materials/
description: "Aspose.3D for Python via .NET låter dig bifoga Lambert-, Phong- och fysiskt baserade (PBR-)material till scenenser, konvertera klassiska material till PBR och spara dem i PBR-kapabla format som glTF 2.0."
---

# **Arbeta med material**

Ett material definierar hur en yta reagerar på ljus. Aspose.3D levererar två klassiska skuggningsmaterial — `LambertMaterial` (endast diffus) och `PhongMaterial` (lägger till spekulära högdagrar och glans) — samt ett fysiskt baserat `PbrMaterial` som används av moderna format som glTF 2.0.

Material bifogas till noden som bär geometrin:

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

## **Fysiskt baserade material (PBR)**

`PbrMaterial` följer metallic-roughness-modellen: en basfärg `albedo`, en `metallic_factor` (0 = dielektrikum, 1 = metall) och en `roughness_factor` (0 = spegel, 1 = helt grov). Var och en av de välkända PBR-texturplatserna — albedo, normal, occlusion, emissive, metallic-roughness — exponeras som en egenskap:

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

Den exporterade glTF-filen bär den standardiserade materialdefinitionen `pbrMetallicRoughness`, så scenen renderas identiskt i vilken glTF-kompatibel visare som helst.

## **Konvertera ett klassiskt material till PBR**

`PbrMaterial.from_material` konverterar ett klassiskt material till ett PBR-material — den diffusa färgen blir albedon:

{{< highlight "python" >}}
from aspose.threed.shading import LambertMaterial, PbrMaterial

lambert = LambertMaterial()
lambert.diffuse_color = Vector3(0.8, 0.4, 0.2)

converted = PbrMaterial.from_material(lambert)
albedo = converted.albedo
print("converted albedo:", albedo.x, albedo.y, albedo.z)  # 0.8 0.4 0.2
{{< /highlight >}}
