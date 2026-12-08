---
title: "Работа с материалами"
type: docs
weight: 40
url: /ru/python-net/working-with-materials/
description: "Aspose.3D for Python via .NET позволяет прикреплять к узлам сцены материалы Lambert, Phong и физически корректные (PBR), преобразовывать классические материалы в PBR и сохранять их в форматы с поддержкой PBR, такие как glTF 2.0."
---

# **Работа с материалами**

Материал определяет, как поверхность реагирует на свет. Aspose.3D поставляет два классических затенющих материала — `LambertMaterial` (только рассеивание) и `PhongMaterial` (добавляет зеркальные блики и блеск) — а также физически корректный `PbrMaterial`, используемый современными форматами, такими как glTF 2.0.

Материалы прикрепляются к узлу, который несет геометрию:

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

## **Физически корректные материалы (PBR)**

`PbrMaterial` следует модели metalness-roughness: базовый цвет `albedo`, `metallic_factor` (0 = диэлектрик, 1 = металл) и `roughness_factor` (0 = зеркало, 1 = полностью шероховатый). Каждый из известных слотов PBR-текстур — albedo, normal, occlusion, emissive, metallic-roughness — доступен как свойство:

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

Экспортированный glTF-файл несет стандартное определение материала `pbrMetallicRoughness`, поэтому сцена выглядит одинаково в любом glTF-совместимом просмотрщике.

## **Преобразование классического материала в PBR**

`PbrMaterial.from_material` преобразует классический материал в PBR-материал — рассеянный цвет становится альбедо:

{{< highlight "python" >}}
from aspose.threed.shading import LambertMaterial, PbrMaterial

lambert = LambertMaterial()
lambert.diffuse_color = Vector3(0.8, 0.4, 0.2)

converted = PbrMaterial.from_material(lambert)
albedo = converted.albedo
print("converted albedo:", albedo.x, albedo.y, albedo.z)  # 0.8 0.4 0.2
{{< /highlight >}}
