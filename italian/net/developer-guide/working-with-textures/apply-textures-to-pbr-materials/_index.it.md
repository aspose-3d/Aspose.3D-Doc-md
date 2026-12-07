---
title: Applicare texture ai materiali PBR
type: docs
weight: 12
url: /it/net/apply-textures-to-pbr-materials/
description: "Aspose.3D for .NET consente di collegare l'intero set di slot di texture PBR — albedo, normal, metallic-roughness, occlusion e emissive — su un PbrMaterial, salvato tramite glTF 2.0."
---

# **Applicare texture ai materiali PBR**

Un `PbrMaterial` fisicamente basato trasporta un set ben definito di slot di texture che i formati moderni come glTF 2.0 memorizzano nativamente: **albedo** (colore base), **normal** (perturbazioni della superficie), **metallic-roughness** (la mappa compatta in stile ORM), **occlusion** (oscuramento ambientale) e **emissive** (auto-illuminazione). Ogni slot è una proprietà diretta del materiale:

{{< highlight "csharp" >}}
Scene scene = new Scene();
var box = scene.RootNode.CreateChildNode("box", new Box());

PbrMaterial pbr = new PbrMaterial();
pbr.Albedo = new Vector3(1, 0.549, 0.039);
pbr.AlbedoTexture = new Texture() { FileName = "albedo.png" };
pbr.NormalTexture = new Texture() { FileName = "normal.png" };
pbr.MetallicRoughness = new Texture() { FileName = "metallic-roughness.png" };
pbr.OcclusionTexture = new Texture() { FileName = "occlusion.png" };
pbr.EmissiveTexture = new Texture() { FileName = "emissive.png" };
pbr.EmissiveColor = new Vector3(0.1, 0.1, 0.1);

box.Material = pbr;
// glTF 2.0 stores every PBR slot natively
scene.Save("pbr-textured.glb", FileFormat.GLTF2);
{{< /highlight >}}

Il GLB esportato contiene la definizione materiale standard glTF 2.0 — `baseColorTexture`, `normalTexture`, `occlusionTexture`, `emissiveTexture` e `metallicRoughness` tutti presenti — qualsiasi visualizzatore compatibile glTF rende il materiale come progettato.

{{% alert color="primary" %}}

Il workflow metallic-roughness di glTF 2.0 impacchetta metallicità e rugosità nei **canali G e B** della texture `MetallicRoughness` — progetta quella mappa di conseguenza invece che come immagini in scala di grigi separate.

{{% /alert %}}

## **Rileggere le texture collegate**

Come qualsiasi materiale, un `PbrMaterial` può essere enumerato per ispezionare gli slot di texture effettivamente collegati (vedere [Applicare texture agli oggetti 3D](/3d/net/apply-textures-to-3d-objects/)) — oppure gli slot si leggono direttamente per proprietà:

{{< highlight "csharp" >}}
PbrMaterial readBack = (PbrMaterial)box.Material;
Console.WriteLine("albedo texture: {0}", readBack.AlbedoTexture.FileName);
Console.WriteLine("normal texture: {0}", readBack.NormalTexture.FileName);
{{< /highlight >}}
