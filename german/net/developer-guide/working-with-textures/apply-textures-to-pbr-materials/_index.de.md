---
title: Texturen auf PBR-Materialien anwenden
type: docs
weight: 12
url: /de/net/apply-textures-to-pbr-materials/
description: "Aspose.3D for .NET ermöglicht das Binden des vollständigen Satzes von PBR-Textur-Slots — albedo, normal, metallic-roughness, occlusion und emissive — auf einem PbrMaterial, gespeichert über glTF 2.0."
---

# **Texturen auf PBR-Materialien anwenden**

Ein physikalisch basiertes `PbrMaterial` trägt einen Satz klar definierter Textur-Slots, die moderne Formate wie glTF 2.0 nativ speichern: **albedo** (Basisfarbe), **normal** (Oberflächenstörungen), **metallic-roughness** (die gepackte ORM-artige Map), **occlusion** (Umgebungsverdeckung) und **emissive** (Selbstbeleuchtung). Jeder Slot ist eine direkte Eigenschaft des Materials:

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

Die exportierte GLB enthält die Standard-glTF-2.0-Materialdefinition — `baseColorTexture`, `normalTexture`, `occlusionTexture`, `emissiveTexture` und `metallicRoughness` alle vorhanden — jeder glTF-kompatible Betrachter rendert das Material wie entworfen.

{{% alert color="primary" %}}

Der glTF-2.0-Workflow metallic-roughness packt Metalizität und Rauigkeit in die **G- und B-Kanäle** der `MetallicRoughness`-Textur — erstellen Sie diese Map entsprechend statt als separate Graustufenbilder.

{{% /alert %}}

## **Die gebundenen Texturen zurücklesen**

Wie jedes Material kann ein `PbrMaterial` aufgezählt werden, um die tatsächlich gebundenen Textur-Slots zu inspizieren (siehe [Texturen auf 3D-Objekte anwenden](/3d/net/apply-textures-to-3d-objects/)) — oder die Slots werden direkt per Eigenschaft gelesen:

{{< highlight "csharp" >}}
PbrMaterial readBack = (PbrMaterial)box.Material;
Console.WriteLine("albedo texture: {0}", readBack.AlbedoTexture.FileName);
Console.WriteLine("normal texture: {0}", readBack.NormalTexture.FileName);
{{< /highlight >}}
