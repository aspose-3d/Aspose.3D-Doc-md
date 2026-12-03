---
title: Apply Textures to 3D Objects
type: docs
weight: 10
url: /net/apply-textures-to-3d-objects/
description: Aspose.3D for .NET lets you assign image textures to material slots — a texture references an external image file, and glTF 2.0 exports can embed all external assets into a single self-contained file.
---

# **Apply Textures to 3D Objects**

A material defines how a surface reacts to light, and textures bound to the material's slots supply the actual images — diffuse color, specular highlights, normal maps and so on. Aspose.3D represents an image texture with the `Texture` class; it references an external image file, and the geometry refers to the texture through the material it is bound to.

## **Assign a Diffuse Texture**

This code example creates a box, assigns a textured `LambertMaterial` to it, and saves the scene to FBX:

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

`Material.MapDiffuse` is one of the predefined slot names — the class also defines `MapSpecular`, `MapEmissive`, `MapAmbient` and `MapNormal`. Slots that a format has no native representation for are translated or dropped by the exporter on save.

## **Read the Texture Slots of a Material**

A `Material` can be enumerated to inspect the bound texture slots — each `TextureSlot` exposes the slot name and the texture:

{{< highlight "csharp" >}}
foreach (var slot in (LambertMaterial)box.Material)
{
    Console.WriteLine("Slot {0}: {1}", slot.SlotName, slot.Texture.Name);
}
{{< /highlight >}}

The example material prints its diffuse slot:

```
Slot DiffuseColor: crate
```

`Material.GetTexture(slotName)` returns the texture of a single slot directly.

## **Embed Textures into a Single glTF File**

glTF 2.0 exports can embed all external assets as base64 data URIs, producing a single self-contained file — set `EmbedAssets` on `GltfSaveOptions`:

{{< highlight "csharp" >}}
var gltfOpt = new GltfSaveOptions(FileFormat.GLTF2);
gltfOpt.EmbedAssets = true;
scene.Save("textured.gltf", gltfOpt);
{{< /highlight >}}
