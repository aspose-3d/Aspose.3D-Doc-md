---
title: "Arbeiten mit Materialien"
type: docs
weight: 40
url: /de/python-net/working-with-materials/
description: "Aspose.3D for Python via .NET ermöglicht das Anfügen von Lambert-, Phong- und physikalisch basierten (PBR-)Materialien an Szenenknoten, die Umwandlung klassischer Materialien in PBR und das Speichern in PBR-fähigen Formaten wie glTF 2.0."
---

# **Arbeiten mit Materialien**

Ein Material definiert, wie eine Oberfläche auf Licht reagiert. Aspose.3D liefert zwei klassische Shading-Materialien — `LambertMaterial` (nur Diffus) und `PhongMaterial` (fügt Glanzlichter und Glanz hinzu) — sowie ein physikalisch basiertes `PbrMaterial`, das von modernen Formaten wie glTF 2.0 verwendet wird.

Materialien werden an den Knoten angefügt, der die Geometrie trägt:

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

## **Physikalisch basierte Materialien (PBR)**

`PbrMaterial` folgt dem Metallic-Roughness-Modell: einer `albedo`-Grundfarbe, einem `metallic_factor` (0 = Dielektrikum, 1 = Metall) und einem `roughness_factor` (0 = Spiegel, 1 = vollständig rau). Jeder der bekannten PBR-Textur-Slots — albedo, normal, occlusion, emissive, metallic-roughness — ist als Eigenschaft verfügbar:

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

Die exportierte glTF-Datei trägt die standardmäßige Materialdefinition `pbrMetallicRoughness`, sodass die Szene in jedem glTF-kompatiblen Viewer identisch dargestellt wird.

## **Ein klassisches Material in PBR umwandeln**

`PbrMaterial.from_material` wandelt ein klassisches Material in ein PBR-Material um — die Diffusfarbe wird zur Albedo:

{{< highlight "python" >}}
from aspose.threed.shading import LambertMaterial, PbrMaterial

lambert = LambertMaterial()
lambert.diffuse_color = Vector3(0.8, 0.4, 0.2)

converted = PbrMaterial.from_material(lambert)
albedo = converted.albedo
print("converted albedo:", albedo.x, albedo.y, albedo.z)  # 0.8 0.4 0.2
{{< /highlight >}}
