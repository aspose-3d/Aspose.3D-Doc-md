---
title: "Arbeta med material"
type: docs
weight: 40
url: /sv/java/working-with-materials/
description: "Aspose.3D for Java låter dig bifoga Lambert-, Phong- och fysiskt baserade (PBR-)material till scenenser, konvertera klassiska material till PBR och spara dem i PBR-kapabla format som glTF 2.0."
---

# **Arbeta med material**

Ett material definierar hur en yta reagerar på ljus. Aspose.3D levererar två klassiska skuggningsmaterial — `LambertMaterial` (endast diffus) och `PhongMaterial` (lägger till spekulära högdagrar och glans) — samt ett fysiskt baserat `PbrMaterial` som används av moderna format som glTF 2.0.

Material bifogas till noden som bär geometrin:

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

## **Fysiskt baserade material (PBR)**

`PbrMaterial` följer metallic-roughness-modellen: en basfärg `Albedo`, en `MetallicFactor` (0 = dielektrikum, 1 = metall) och en `RoughnessFactor` (0 = spegel, 1 = helt grov). Var och en av de välkända PBR-texturplatserna — albedo, normal, occlusion, emissive, metallic-roughness — exponeras som en egenskap:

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

Den exporterade glTF-filen bär den standardiserade materialdefinitionen `pbrMetallicRoughness`, så scenen renderas identiskt i vilken glTF-kompatibel visare som helst.

## **Konvertera ett klassiskt material till PBR**

`PbrMaterial.fromMaterial` konverterar ett klassiskt material till ett PBR-material — den diffusa färgen blir albedon:

{{< highlight "java" >}}
LambertMaterial lambert = new LambertMaterial();
lambert.setDiffuseColor(new Vector3(0.8, 0.4, 0.2));

PbrMaterial converted = PbrMaterial.fromMaterial(lambert);
Vector3 albedo = converted.getAlbedo();
System.out.println("converted albedo: " + albedo.x + " " + albedo.y + " " + albedo.z); // 0.8 0.4 0.2
{{< /highlight >}}
