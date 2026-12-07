---
title: Trabajar con materiales
type: docs
weight: 40
url: /es/net/working-with-materials/
description: "Aspose.3D for .NET permite adjuntar materiales Lambert, Phong y de renderizado físico (PBR) a los nodos de la escena, convertir materiales tradicionales a PBR y guardarlos mediante formatos compatibles con PBR como glTF 2.0."
---

# **Trabajar con materiales**

Un material define cómo reacciona una superficie a la luz. Aspose.3D ofrece dos materiales de sombreado clásicos — `LambertMaterial` (solo difuso) y `PhongMaterial` (añade brillos especulares y brillo) — además de un `PbrMaterial` físico que usan los formatos modernos como glTF 2.0.

Los materiales se adjuntan al nodo que transporta la geometría:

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

## **Materiales de renderizado físico**

`PbrMaterial` sigue el modelo metallic-roughness: un color base `Albedo`, un `MetallicFactor` (0 = dieléctrico, 1 = metal) y un `RoughnessFactor` (0 = espejo, 1 = completamente rugoso). Cada una de las ranuras de textura PBR bien conocidas — albedo, normal, occlusion, emissive, metallic-roughness — está expuesta como propiedad:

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

El archivo glTF exportado contiene la definición de material estándar `pbrMetallicRoughness` — así que cualquier visor compatible con glTF renderiza el material tal como se creó.

## **Convertir un material tradicional a PBR**

`PbrMaterial.FromMaterial` convierte un material clásico en un material PBR — el color difuso se convierte en el albedo:

{{< highlight "csharp" >}}
var lambert = new LambertMaterial();
lambert.DiffuseColor = new Vector3(0.8, 0.4, 0.2);

PbrMaterial converted = PbrMaterial.FromMaterial(lambert);
Console.WriteLine("converted albedo: {0}", converted.Albedo); // (0.8 0.4 0.2)
{{< /highlight >}}

{{% alert color="primary" %}}

Al exportar a glTF 2.0 una escena que aún usa materiales tradicionales, el exportador puede realizar la conversión por usted — vea [personalizar la conversión de materiales no PBR a PBR](/3d/net/customize-non-pbr-to-pbr-materials-conversion-before-saving-3d-scenes-to-gltf-2-0-format/).

{{% /alert %}}
