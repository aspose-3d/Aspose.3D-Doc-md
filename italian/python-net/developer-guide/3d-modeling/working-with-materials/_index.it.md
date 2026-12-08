---
title: "Lavorare con i materiali"
type: docs
weight: 40
url: /it/python-net/working-with-materials/
description: "Aspose.3D for Python via .NET consente di collegare ai nodi della scena materiali Lambert, Phong e a rendering fisico (PBR), di convertire materiali classici in PBR e di salvarli in formati che supportano il PBR come glTF 2.0."
---

# **Lavorare con i materiali**

Un materiale definisce come una superficie reagisce alla luce. Aspose.3D fornisce due materiali di shading classici — `LambertMaterial` (solo diffusione) e `PhongMaterial` (aggiunge riflessi speculari e lucentezza) — oltre a un materiale fisico `PbrMaterial` usato dai formati moderni come glTF 2.0.

I materiali vengono collegati al nodo che porta la geometria:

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

## **Materiali a rendering fisico (PBR)**

`PbrMaterial` segue il modello metallic-roughness: un colore di base `albedo`, un `metallic_factor` (0 = dielettrico, 1 = metallo) e un `roughness_factor` (0 = specchio, 1 = completamente ruvido). Ognuno dei noti slot di texture PBR — albedo, normal, occlusion, emissive, metallic-roughness — è esposto come proprietà:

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

Il file glTF esportato contiene la definizione di materiale standard `pbrMetallicRoughness`, quindi la scena viene renderizzata in modo identico in qualsiasi viewer compatibile glTF.

## **Convertire un materiale classico in PBR**

`PbrMaterial.from_material` converte un materiale classico in un materiale PBR — il colore di diffusione diventa l'albedo:

{{< highlight "python" >}}
from aspose.threed.shading import LambertMaterial, PbrMaterial

lambert = LambertMaterial()
lambert.diffuse_color = Vector3(0.8, 0.4, 0.2)

converted = PbrMaterial.from_material(lambert)
albedo = converted.albedo
print("converted albedo:", albedo.x, albedo.y, albedo.z)  # 0.8 0.4 0.2
{{< /highlight >}}
