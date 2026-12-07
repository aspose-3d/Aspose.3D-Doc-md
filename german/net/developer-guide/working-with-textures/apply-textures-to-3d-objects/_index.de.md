---
title: Texturen auf 3D-Objekte anwenden
type: docs
weight: 10
url: /de/net/apply-textures-to-3d-objects/
description: "Aspose.3D for .NET ermöglicht das Binden von Texturbildern an Material-Slots — eine Textur referenziert eine externe Bilddatei, und der glTF-2.0-Export kann alle externen Assets in eine einzelne eigenständige Datei einbetten."
---

# **Texturen auf 3D-Objekte anwenden**

Ein Material definiert, wie eine Oberfläche auf Licht reagiert, und die an die Material-Slots gebundenen Texturen liefern die tatsächlichen Bilder — Diffusfarbe, Glanzlichter, Normal Maps usw. Aspose.3D repräsentiert eine Bildtextur mit der Klasse `Texture`; sie referenziert eine externe Bilddatei, und die Geometrie verweist über das Material, an das sie gebunden ist, auf die Textur.

## **Eine Diffus-Textur zuweisen**

Dieses Codebeispiel erzeugt einen Würfel, weist ihm ein texturiertes `LambertMaterial` zu und speichert die Szene als FBX:

{{< highlight "csharp" >}}
Scene scene = new Scene();
var box = scene.RootNode.CreateChildNode("box", new Box());

// Create the material and the texture, the texture references an external image file
LambertMaterial mat = new LambertMaterial();
Texture tex = new Texture();
tex.Name = "crate";
tex.FileName = "crate.png";
// Assign the texture to the diffuse slot of the material
mat.SetTexture(Material.MapDiffuse, tex);

// Bind the material to the node's entity
box.Material = mat;

// Save the scene, the FBX file references the image file
scene.Save("textured.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

`Material.MapDiffuse` ist einer der vordefinierten Slot-Namen — die Klasse definiert auch `MapSpecular`, `MapEmissive`, `MapAmbient` und `MapNormal`. Slots, für die ein Format keine native Repräsentation hat, werden beim Speichern vom Exportierer übersetzt oder verworfen.

## **Die Textur-Slots eines Materials lesen**

Ein `Material` kann aufgezählt werden, um die gebundenen Textur-Slots zu inspizieren — jeder `TextureSlot` legt Slot-Namen und Textur offen:

{{< highlight "csharp" >}}
foreach (var slot in (LambertMaterial)box.Material)
{
    Console.WriteLine("Slot {0}: {1}", slot.SlotName, slot.Texture.Name);
}
{{< /highlight >}}

Das Beispielmaterial gibt seinen Diffus-Slot aus:

```
Slot DiffuseColor: crate
```

`Material.GetTexture(slotName)` liefert die Textur eines einzelnen Slots direkt.

## **Texturen in eine einzelne glTF-Datei einbetten**

glTF-2.0-Exporte können alle externen Assets als Base64-Data-URIs einbetten und so eine einzelne eigenständige Datei erzeugen — setzen Sie `EmbedAssets` auf `GltfSaveOptions`:

{{< highlight "csharp" >}}
var gltfOpt = new GltfSaveOptions(FileFormat.GLTF2);
gltfOpt.EmbedAssets = true;
scene.Save("textured.gltf", gltfOpt);
{{< /highlight >}}
