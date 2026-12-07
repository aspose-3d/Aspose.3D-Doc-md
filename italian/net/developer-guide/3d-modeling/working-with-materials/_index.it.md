---
title: Lavorare con i materiali
type: docs
weight: 40
url: /it/net/working-with-materials/
description: "Aspose.3D for .NET consente di collegare materiali Lambert, Phong e physically based rendering (PBR) ai nodi della scena, convertire materiali legacy in PBR e salvarli tramite formati compatibili PBR come glTF 2.0."
---

# **Lavorare con i materiali**

Un materiale definisce come una superficie reagisce alla luce. Aspose.3D fornisce due materiali di shading classici — `LambertMaterial` (solo diffusione) e `PhongMaterial` (aggiunge riflessi specolari e lucentezza) — oltre a un `PbrMaterial` fisicamente basato usato dai formati moderni come glTF 2.0.

I materiali vengono collegati al nodo che porta la geometria:

{{< highlight "csharp" >}}
var scene = new Scene();
var box = scene.RootNode.CreateChildNode("box", new Box());

// A Phong material, the diffuse color components are in the 0..1 range
var phong = new PhongMaterial();
phong.DiffuseColor = new Vector3(1, 0.549, 0.039);
phong.SpecularColor = new Vector3(0.2, 0.2, 0.2);
phong.Shininess = 32;
box.Material = phong;

scene.Save("phong.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

## **Materiali physically based rendering**

`PbrMaterial` segue il modello metallic-roughness: un colore base `Albedo`, un `MetallicFactor` (0 = dielettrico, 1 = metallo) e un `RoughnessFactor` (0 = specchio, 1 = completamente ruvido). Ogni slot di texture PBR noto — albedo, normal, occlusion, emissive, metallic-roughness — è esposto come proprietà:

{{< highlight "csharp" >}}
var scene = new Scene();
var box = scene.RootNode.CreateChildNode("box", new Box());

PbrMaterial pbr = new PbrMaterial();
pbr.Albedo = new Vector3(1, 0.549, 0.039);
pbr.MetallicFactor = 0.2;
pbr.RoughnessFactor = 0.6;

box.Material = pbr;
// glTF 2.0 is the native format for PBR materials
scene.Save("pbr.glb", FileFormat.GLTF2);
{{< /highlight >}}

Il file glTF esportato contiene la definizione materiale standard `pbrMetallicRoughness` — quindi qualsiasi visualizzatore compatibile con glTF rende il materiale come progettato.

## **Convertire un materiale legacy in PBR**

`PbrMaterial.FromMaterial` converte un materiale classico in un materiale PBR — il colore diffusivo diventa l'albedo:

{{< highlight "csharp" >}}
var lambert = new LambertMaterial();
lambert.DiffuseColor = new Vector3(0.8, 0.4, 0.2);

PbrMaterial converted = PbrMaterial.FromMaterial(lambert);
Console.WriteLine("converted albedo: {0}", converted.Albedo); // (0.8 0.4 0.2)
{{< /highlight >}}

{{% alert color="primary" %}}

Quando si esporta in glTF 2.0 una scena che usa ancora materiali legacy, l'esportatore può eseguire la conversione per conto suo — vedere [personalizzare la conversione da materiali non-PBR a PBR](/3d/net/customize-non-pbr-to-pbr-materials-conversion-before-saving-3d-scenes-to-gltf-2-0-format/).

{{% /alert %}}
