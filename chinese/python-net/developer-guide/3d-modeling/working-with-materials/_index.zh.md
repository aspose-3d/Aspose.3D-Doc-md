---
title: 使用材质
type: docs
weight: 40
url: /zh/python-net/working-with-materials/
description: "Aspose.3D for Python via .NET 允许您为场景节点附加 Lambert、Phong 和基于物理的渲染(PBR)材质,将传统材质转换为 PBR,并通过支持 PBR 的格式(如 glTF 2.0)保存。"
---

# **使用材质**

材质定义表面如何对光照作出反应。Aspose.3D 提供两种经典着色材质——`LambertMaterial`(仅漫反射)和 `PhongMaterial`(增加高光和光泽度)——以及现代格式(如 glTF 2.0)使用的基于物理的 `PbrMaterial`。

材质附加到承载几何体的节点上:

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

## **基于物理的渲染材质**

`PbrMaterial` 遵循金属度-粗糙度模型:`albedo` 基色、`metallic_factor`(0 = 电介质,1 = 金属)和 `roughness_factor`(0 = 镜面,1 = 完全粗糙)。每个知名的 PBR 纹理槽——albedo、normal、occlusion、emissive、metallic-roughness——都以属性形式暴露:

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

导出的 glTF 文件携带标准的 `pbrMetallicRoughness` 材质定义,因此在任何 glTF 兼容的查看器中场景的渲染效果都相同。

## **将传统材质转换为 PBR**

`PbrMaterial.from_material` 将经典材质转换为 PBR 材质——漫反射颜色成为基色:

{{< highlight "python" >}}
from aspose.threed.shading import LambertMaterial, PbrMaterial

lambert = LambertMaterial()
lambert.diffuse_color = Vector3(0.8, 0.4, 0.2)

converted = PbrMaterial.from_material(lambert)
albedo = converted.albedo
print("converted albedo:", albedo.x, albedo.y, albedo.z)  # 0.8 0.4 0.2
{{< /highlight >}}
