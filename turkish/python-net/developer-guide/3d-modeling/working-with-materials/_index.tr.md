---
title: "Materyallerle Çalışma"
type: docs
weight: 40
url: /tr/python-net/working-with-materials/
description: "Aspose.3D for Python via .NET, sahne düğümlerine Lambert, Phong ve fiziksel tabanlı (PBR) materyaller eklemenize, klasik materyalleri PBR'ye dönüştürmenize ve bunları glTF 2.0 gibi PBR destekli formatlarla kaydetmenize olanak tanır."
---

# **Materyallerle Çalışma**

Bir materyal, bir yüzeyin ışığa nasıl tepki verdiğini tanımlar. Aspose.3D, iki klasik gölgeleme materyali sunar — `LambertMaterial` (yalnızca difüz) ve `PhongMaterial` (speküler parlamalar ve parlaklık ekler) — ayrıca glTF 2.0 gibi modern formatların kullandığı fiziksel tabanlı bir `PbrMaterial` sağlar.

Materyaller, geometriyi taşıyan düğüme eklenir:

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

## **Fiziksel Tabanlı Render Materyalleri (PBR)**

`PbrMaterial` metalness-roughness modelini izler: bir `albedo` temel rengi, bir `metallic_factor` (0 = dielektrik, 1 = metal) ve bir `roughness_factor` (0 = ayna, 1 = tamamen pürüzlü). Bilinen her PBR doku yuvası — albedo, normal, occlusion, emissive, metallic-roughness — bir özellik olarak sunulur:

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

Dışa aktarılan glTF dosyası standart `pbrMetallicRoughness` materyal tanımını taşır, böylece sahne her glTF uyumlu görüntüleyicide aynı şekilde render edilir.

## **Klasik Bir Materyali PBR'ye Dönüştürme**

`PbrMaterial.from_material`, klasik bir materyali PBR materyaline dönüştürür — difüz renk albedo'ya dönüşür:

{{< highlight "python" >}}
from aspose.threed.shading import LambertMaterial, PbrMaterial

lambert = LambertMaterial()
lambert.diffuse_color = Vector3(0.8, 0.4, 0.2)

converted = PbrMaterial.from_material(lambert)
albedo = converted.albedo
print("converted albedo:", albedo.x, albedo.y, albedo.z)  # 0.8 0.4 0.2
{{< /highlight >}}
