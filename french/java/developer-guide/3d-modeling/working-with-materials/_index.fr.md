---
title: "Utilisation des matériaux"
type: docs
weight: 40
url: /fr/java/working-with-materials/
description: "Aspose.3D for Java permet d'attacher aux nœuds de scène des matériaux Lambert, Phong et à rendu physique (PBR), de convertir des matériaux classiques en PBR et de les enregistrer dans des formats prenant en charge le PBR comme glTF 2.0."
---

# **Utilisation des matériaux**

Un matériau définit la manière dont une surface réagit à la lumière. Aspose.3D fournit deux matériaux d'ombrage classiques — `LambertMaterial` (diffus uniquement) et `PhongMaterial` (ajoute des reflets spéculaires et la brillance) — ainsi qu'un matériau physique `PbrMaterial` utilisé par les formats modernes tels que glTF 2.0.

Les matériaux sont attachés au nœud qui porte la géométrie :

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

## **Matériaux à rendu physique (PBR)**

`PbrMaterial` suit le modèle metallic-roughness : une couleur de base `Albedo`, un `MetallicFactor` (0 = diélectrique, 1 = métal) et un `RoughnessFactor` (0 = miroir, 1 = entièrement rugueux). Chacun des emplacements de textures PBR bien connus — albedo, normal, occlusion, emissive, metallic-roughness — est exposé sous forme de propriété :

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

Le fichier glTF exporté contient la définition de matériau standard `pbrMetallicRoughness`, la scène s'affiche donc de manière identique dans toute visionneuse compatible glTF.

## **Convertir un matériau classique en PBR**

`PbrMaterial.fromMaterial` convertit un matériau classique en matériau PBR — la couleur diffuse devient l'albedo :

{{< highlight "java" >}}
LambertMaterial lambert = new LambertMaterial();
lambert.setDiffuseColor(new Vector3(0.8, 0.4, 0.2));

PbrMaterial converted = PbrMaterial.fromMaterial(lambert);
Vector3 albedo = converted.getAlbedo();
System.out.println("converted albedo: " + albedo.x + " " + albedo.y + " " + albedo.z); // 0.8 0.4 0.2
{{< /highlight >}}
