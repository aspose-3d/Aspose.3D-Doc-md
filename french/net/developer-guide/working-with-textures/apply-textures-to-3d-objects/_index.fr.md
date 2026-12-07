---
title: Appliquer des textures aux objets 3D
type: docs
weight: 10
url: /fr/net/apply-textures-to-3d-objects/
description: "Aspose.3D for .NET permet de lier des images de texture aux emplacements de matériau — une texture référence un fichier image externe, et l'export glTF 2.0 peut intégrer tous les actifs externes dans un seul fichier autonome."
---

# **Appliquer des textures aux objets 3D**

Un matériau définit comment une surface réagit à la lumière, et les textures liées aux emplacements du matériau fournissent les images réelles — couleur diffuse, reflets, cartes normales, etc. Aspose.3D représente une texture d'image avec la classe `Texture` ; elle référence un fichier image externe et la géométrie se réfère à la texture via le matériau auquel elle est liée.

## **Assigner une texture diffuse**

Cet exemple de code crée une boîte, lui assigne un `LambertMaterial` texturé et enregistre la scène en FBX :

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

`Material.MapDiffuse` est l'un des noms d'emplacements prédéfinis — la classe définit aussi `MapSpecular`, `MapEmissive`, `MapAmbient` et `MapNormal`. Les emplacements qu'un format ne représente pas nativement sont convertis ou abandonnés par l'exportateur à l'enregistrement.

## **Lire les emplacements de texture d'un matériau**

Un `Material` peut être énuméré pour inspecter les emplacements de texture liés — chaque `TextureSlot` expose le nom de l'emplacement et la texture :

{{< highlight "csharp" >}}
foreach (var slot in (LambertMaterial)box.Material)
{
    Console.WriteLine("Slot {0}: {1}", slot.SlotName, slot.Texture.Name);
}
{{< /highlight >}}

Le matériau de l'exemple imprime son emplacement diffus :

```
Slot DiffuseColor: crate
```

`Material.GetTexture(slotName)` renvoie directement la texture d'un seul emplacement.

## **Intégrer les textures dans un seul fichier glTF**

Les exports glTF 2.0 peuvent intégrer tous les actifs externes en data URI base64, produisant un seul fichier autonome — définissez `EmbedAssets` sur `GltfSaveOptions` :

{{< highlight "csharp" >}}
var gltfOpt = new GltfSaveOptions(FileFormat.GLTF2);
gltfOpt.EmbedAssets = true;
scene.Save("textured.gltf", gltfOpt);
{{< /highlight >}}
