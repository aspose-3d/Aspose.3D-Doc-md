---
title: Aplicar texturas a materiales PBR
type: docs
weight: 12
url: /es/net/apply-textures-to-pbr-materials/
description: "Aspose.3D for .NET permite vincular el conjunto completo de ranuras de textura PBR — albedo, normal, metallic-roughness, occlusion y emissive — en un PbrMaterial, guardado mediante glTF 2.0."
---

# **Aplicar texturas a materiales PBR**

Un `PbrMaterial` físico transporta un conjunto bien definido de ranuras de textura que los formatos modernos como glTF 2.0 almacenan de forma nativa: **albedo** (color base), **normal** (perturbaciones de la superficie), **metallic-roughness** (el mapa empaquetado estilo ORM), **occlusion** (oclusión ambiental) y **emissive** (autoiluminación). Cada ranura es una propiedad directa del material:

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

El GLB exportado contiene la definición de material estándar glTF 2.0 — `baseColorTexture`, `normalTexture`, `occlusionTexture`, `emissiveTexture` y `metallicRoughness` todas presentes — cualquier visor compatible con glTF renderiza el material tal como se creó.

{{% alert color="primary" %}}

El flujo de trabajo metallic-roughness de glTF 2.0 empaqueta metalicidad y rugosidad en los **canales G y B** de la textura `MetallicRoughness` — diseñe ese mapa en consecuencia en lugar de imágenes en escala de grises separadas.

{{% /alert %}}

## **Leer las texturas vinculadas**

Como cualquier material, un `PbrMaterial` puede enumerarse para inspeccionar las ranuras de textura realmente vinculadas (vea [Aplicar texturas a objetos 3D](/3d/es/apply-textures-to-3d-objects/)) — o las ranuras se leen directamente por propiedad:

{{< highlight "csharp" >}}
PbrMaterial readBack = (PbrMaterial)box.Material;
Console.WriteLine("albedo texture: {0}", readBack.AlbedoTexture.FileName);
Console.WriteLine("normal texture: {0}", readBack.NormalTexture.FileName);
{{< /highlight >}}
