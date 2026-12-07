---
title: Arbeiten mit Materialien
type: docs
weight: 40
url: /de/net/working-with-materials/
description: "Aspose.3D for .NET ermöglicht das Anfügen von Lambert-, Phong- und physikalisch basierten (PBR-)Materialien an Szenenknoten, die Umwandlung klassischer Materialien in PBR und das Speichern über PBR-fähige Formate wie glTF 2.0."
---

# **Arbeiten mit Materialien**

Ein Material definiert, wie eine Oberfläche auf Licht reagiert. Aspose.3D bietet zwei klassische Shading-Materialien — `LambertMaterial` (nur diffus) und `PhongMaterial` (adds Spiegellichter und Glanz) — sowie ein physikalisch basiertes `PbrMaterial`, das von modernen Formaten wie glTF 2.0 verwendet wird.

Materialien werden an den Knoten angefügt, der die Geometrie trägt:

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

## **Physikalisch basierte Materialien**

`PbrMaterial` folgt dem Metallic-Roughness-Modell: eine `Albedo`-Basisfarbe, ein `MetallicFactor` (0 = Dielektrikum, 1 = Metall) und ein `RoughnessFactor` (0 = Spiegel, 1 = vollständig rau). Jeder der bekannten PBR-Textur-Slots — albedo, normal, occlusion, emissive, metallic-roughness — ist als Eigenschaft verfügbar:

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

Die exportierte glTF-Datei enthält die Standard-Materialdefinition `pbrMetallicRoughness` — jeder glTF-kompatible Betrachter rendert das Material also wie entworfen.

## **Ein klassisches Material in PBR umwandeln**

`PbrMaterial.FromMaterial` wandelt ein klassisches Material in ein PBR-Material um — die diffuse Farbe wird zur Albedo:

{{< highlight "csharp" >}}
var lambert = new LambertMaterial();
lambert.DiffuseColor = new Vector3(0.8, 0.4, 0.2);

PbrMaterial converted = PbrMaterial.FromMaterial(lambert);
Console.WriteLine("converted albedo: {0}", converted.Albedo); // (0.8 0.4 0.2)
{{< /highlight >}}

{{% alert color="primary" %}}

Beim Export einer Szene, die noch klassische Materialien verwendet, nach glTF 2.0 kann der Exportierer die Umwandlung für Sie übernehmen — siehe [Anpassen der Konvertierung von Nicht-PBR- zu PBR-Materialien](/3d/net/customize-non-pbr-to-pbr-materials-conversion-before-saving-3d-scenes-to-gltf-2-0-format/).

{{% /alert %}}
