---
title: "Lavorare con i materiali"
type: docs
weight: 40
url: /it/java/working-with-materials/
description: "Aspose.3D for Java consente di collegare ai nodi della scena materiali Lambert, Phong e a rendering fisico (PBR), di convertire materiali classici in PBR e di salvarli in formati che supportano il PBR come glTF 2.0."
---

# **Lavorare con i materiali**

Un materiale definisce come una superficie reagisce alla luce. Aspose.3D fornisce due materiali di shading classici — `LambertMaterial` (solo diffusione) e `PhongMaterial` (aggiunge riflessi speculari e lucentezza) — oltre a un materiale fisico `PbrMaterial` usato dai formati moderni come glTF 2.0.

I materiali vengono collegati al nodo che porta la geometria:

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

## **Materiali a rendering fisico (PBR)**

`PbrMaterial` segue il modello metallic-roughness: un colore di base `Albedo`, un `MetallicFactor` (0 = dielettrico, 1 = metallo) e un `RoughnessFactor` (0 = specchio, 1 = completamente ruvido). Ognuno dei noti slot di texture PBR — albedo, normal, occlusion, emissive, metallic-roughness — è esposto come proprietà:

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

Il file glTF esportato contiene la definizione di materiale standard `pbrMetallicRoughness`, quindi la scena viene renderizzata in modo identico in qualsiasi viewer compatibile glTF.

## **Convertire un materiale classico in PBR**

`PbrMaterial.fromMaterial` converte un materiale classico in un materiale PBR — il colore di diffusione diventa l'albedo:

{{< highlight "java" >}}
LambertMaterial lambert = new LambertMaterial();
lambert.setDiffuseColor(new Vector3(0.8, 0.4, 0.2));

PbrMaterial converted = PbrMaterial.fromMaterial(lambert);
Vector3 albedo = converted.getAlbedo();
System.out.println("converted albedo: " + albedo.x + " " + albedo.y + " " + albedo.z); // 0.8 0.4 0.2
{{< /highlight >}}
