---
title: Applicare texture agli oggetti 3D
type: docs
weight: 10
url: /it/net/apply-textures-to-3d-objects/
description: "Aspose.3D for .NET consente di collegare immagini texture agli slot dei materiali — una texture referenzia un file immagine esterno e l'export glTF 2.0 può incorporare tutte le risorse esterne in un unico file autonomo."
---

# **Applicare texture agli oggetti 3D**

Un materiale definisce come una superficie reagisce alla luce, e le texture collegate agli slot del materiale forniscono le immagini reali — colore diffusivo, riflessi speculari, normal map e così via. Aspose.3D rappresenta una texture immagine con la classe `Texture`; referenzia un file immagine esterno e la geometria fa riferimento alla texture attraverso il materiale a cui è collegata.

## **Assegnare una texture diffusiva**

Questo esempio di codice crea un box, gli assegna un `LambertMaterial` con texture e salva la scena in FBX:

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

`Material.MapDiffuse` è uno dei nomi di slot predefiniti — la classe definisce anche `MapSpecular`, `MapEmissive`, `MapAmbient` e `MapNormal`. Gli slot che un formato non rappresenta nativamente vengono tradotti o scartati dall'esportatore al salvataggio.

## **Leggere gli slot di texture di un materiale**

Un `Material` può essere enumerato per ispezionare gli slot di texture collegati — ogni `TextureSlot` espone il nome dello slot e la texture:

{{< highlight "csharp" >}}
foreach (var slot in (LambertMaterial)box.Material)
{
    Console.WriteLine("Slot {0}: {1}", slot.SlotName, slot.Texture.Name);
}
{{< /highlight >}}

Il materiale dell'esempio stampa il suo slot diffusivo:

```
Slot DiffuseColor: crate
```

`Material.GetTexture(slotName)` restituisce direttamente la texture di un singolo slot.

## **Incorporare le texture in un singolo file glTF**

Gli export glTF 2.0 possono incorporare tutte le risorse esterne come data URI base64, producendo un unico file autonomo — impostare `EmbedAssets` su `GltfSaveOptions`:

{{< highlight "csharp" >}}
var gltfOpt = new GltfSaveOptions(FileFormat.GLTF2);
gltfOpt.EmbedAssets = true;
scene.Save("textured.gltf", gltfOpt);
{{< /highlight >}}
