---
title: "Utilisation des matériaux"
type: docs
weight: 40
url: /fr/python-net/working-with-materials/
description: "Aspose.3D for Python via .NET permet d'attacher aux nœuds de scène des matériaux Lambert, Phong et à rendu physique (PBR), de convertir des matériaux classiques en PBR et de les enregistrer dans des formats prenant en charge le PBR comme glTF 2.0."
---

# **Utilisation des matériaux**

Un matériau définit la manière dont une surface réagit à la lumière. Aspose.3D fournit deux matériaux d'ombrage classiques — `LambertMaterial` (diffus uniquement) et `PhongMaterial` (ajoute des reflets spéculaires et la brillance) — ainsi qu'un matériau physique `PbrMaterial` utilisé par les formats modernes tels que glTF 2.0.

Les matériaux sont attachés au nœud qui porte la géométrie :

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

## **Matériaux à rendu physique (PBR)**

`PbrMaterial` suit le modèle metallic-roughness : une couleur de base `albedo`, un `metallic_factor` (0 = diélectrique, 1 = métal) et un `roughness_factor` (0 = miroir, 1 = entièrement rugueux). Chacun des emplacements de textures PBR bien connus — albedo, normal, occlusion, emissive, metallic-roughness — est exposé sous forme de propriété :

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

Le fichier glTF exporté contient la définition de matériau standard `pbrMetallicRoughness`, la scène s'affiche donc de manière identique dans toute visionneuse compatible glTF.

## **Convertir un matériau classique en PBR**

`PbrMaterial.from_material` convertit un matériau classique en matériau PBR — la couleur diffuse devient l'albedo :

{{< highlight "python" >}}
from aspose.threed.shading import LambertMaterial, PbrMaterial

lambert = LambertMaterial()
lambert.diffuse_color = Vector3(0.8, 0.4, 0.2)

converted = PbrMaterial.from_material(lambert)
albedo = converted.albedo
print("converted albedo:", albedo.x, albedo.y, albedo.z)  # 0.8 0.4 0.2
{{< /highlight >}}
