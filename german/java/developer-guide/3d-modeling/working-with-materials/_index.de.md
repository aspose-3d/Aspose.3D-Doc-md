---
title: "Arbeiten mit Materialien"
type: docs
weight: 40
url: /de/java/working-with-materials/
description: "Aspose.3D for Java ermöglicht das Anfügen von Lambert-, Phong- und physikalisch basierten (PBR-)Materialien an Szenenknoten, die Umwandlung klassischer Materialien in PBR und das Speichern in PBR-fähigen Formaten wie glTF 2.0."
---

# **Arbeiten mit Materialien**

Ein Material definiert, wie eine Oberfläche auf Licht reagiert. Aspose.3D liefert zwei klassische Shading-Materialien — `LambertMaterial` (nur Diffus) und `PhongMaterial` (fügt Glanzlichter und Glanz hinzu) — sowie ein physikalisch basiertes `PbrMaterial`, das von modernen Formaten wie glTF 2.0 verwendet wird.

Materialien werden an den Knoten angefügt, der die Geometrie trägt:

{{< highlight "java" >}}
Scene scene = new Scene();
Node box = scene.getRootNode().createChildNode("box", new Box());

// A Phong material, the diffuse color components are in the 0..1 range
PhongMaterial phong = new PhongMaterial();
phong.setDiffuseColor(new Vector3(1, 0.549, 0.039));
phong.setSpecularColor(new Vector3(0.2, 0.2, 0.2));
phong.setShininess(32);
box.setMaterial(phong);

scene.save("phong.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

## **Physikalisch basierte Materialien (PBR)**

`PbrMaterial` folgt dem Metallic-Roughness-Modell: einer `Albedo`-Grundfarbe, einem `MetallicFactor` (0 = Dielektrikum, 1 = Metall) und einem `RoughnessFactor` (0 = Spiegel, 1 = vollständig rau). Jeder der bekannten PBR-Textur-Slots — albedo, normal, occlusion, emissive, metallic-roughness — ist als Eigenschaft verfügbar:

{{< highlight "java" >}}
Scene scene = new Scene();
Node box = scene.getRootNode().createChildNode("box", new Box());

PbrMaterial pbr = new PbrMaterial();
pbr.setAlbedo(new Vector3(1, 0.549, 0.039));
pbr.setMetallicFactor(0.2);
pbr.setRoughnessFactor(0.6);

box.setMaterial(pbr);
// glTF 2.0 is the native format for PBR materials
scene.save("pbr.glb", FileFormat.GLTF2);
{{< /highlight >}}

Die exportierte glTF-Datei trägt die standardmäßige Materialdefinition `pbrMetallicRoughness`, sodass die Szene in jedem glTF-kompatiblen Viewer identisch dargestellt wird.

## **Ein klassisches Material in PBR umwandeln**

`PbrMaterial.fromMaterial` wandelt ein klassisches Material in ein PBR-Material um — die Diffusfarbe wird zur Albedo:

{{< highlight "java" >}}
LambertMaterial lambert = new LambertMaterial();
lambert.setDiffuseColor(new Vector3(0.8, 0.4, 0.2));

PbrMaterial converted = PbrMaterial.fromMaterial(lambert);
Vector3 albedo = converted.getAlbedo();
System.out.println("converted albedo: " + albedo.x + " " + albedo.y + " " + albedo.z); // 0.8 0.4 0.2
{{< /highlight >}}
