---
title: "Trabajar con materiales"
type: docs
weight: 40
url: /es/python-net/working-with-materials/
description: "Aspose.3D for Python via .NET permite adjuntar a los nodos de la escena materiales Lambert, Phong y de renderizado físico (PBR), convertir materiales clásicos a PBR y guardarlos en formatos compatibles con PBR como glTF 2.0."
---

# **Trabajar con materiales**

Un material define cómo reacciona una superficie a la luz. Aspose.3D incluye dos materiales de sombreado clásicos — `LambertMaterial` (solo difusa) y `PhongMaterial` (añade brillos especulares y brillo) — además de un material físico `PbrMaterial` usado por formatos modernos como glTF 2.0.

Los materiales se adjuntan al nodo que porta la geometría:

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

## **Materiales de renderizado físico (PBR)**

`PbrMaterial` sigue el modelo metallic-roughness: un color base `albedo`, un `metallic_factor` (0 = dieléctrico, 1 = metal) y un `roughness_factor` (0 = espejo, 1 = totalmente rugoso). Cada una de las conocidas ranuras de texturas PBR — albedo, normal, occlusion, emissive, metallic-roughness — se expone como propiedad:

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

El archivo glTF exportado contiene la definición de material estándar `pbrMetallicRoughness`, por lo que la escena se renderiza de forma idéntica en cualquier visor compatible con glTF.

## **Convertir un material clásico a PBR**

`PbrMaterial.from_material` convierte un material clásico en un material PBR: el color difuso se convierte en el albedo:

{{< highlight "python" >}}
from aspose.threed.shading import LambertMaterial, PbrMaterial

lambert = LambertMaterial()
lambert.diffuse_color = Vector3(0.8, 0.4, 0.2)

converted = PbrMaterial.from_material(lambert)
albedo = converted.albedo
print("converted albedo:", albedo.x, albedo.y, albedo.z)  # 0.8 0.4 0.2
{{< /highlight >}}
