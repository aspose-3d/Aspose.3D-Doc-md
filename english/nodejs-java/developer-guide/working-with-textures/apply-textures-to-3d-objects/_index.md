---
title: Apply Textures to 3D Objects
type: docs
weight: 10
url: /nodejs-java/apply-textures-to-3d-objects/
description: Aspose.3D for Node.js via Java lets you assign image textures to material slots — a texture references an external image file, and glTF 2.0 exports can embed all external assets into a single self-contained file.
---

# **Apply Textures to 3D Objects**

A material defines how a surface reacts to light, and textures bound to the material's slots supply the actual images — diffuse color, specular highlights, normal maps and so on. Aspose.3D represents an image texture with the `Texture` class; it references an external image file, and the geometry refers to the texture through the material it is bound to.

## **Assign a Diffuse Texture**

This code example creates a box, assigns a textured `LambertMaterial` to it, and saves the scene to FBX:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

var scene = new aspose.threed.Scene();
var box = scene.getRootNode().createChildNode("box", new aspose.threed.Box());

// Create the material and the texture, the texture references an external image file
var mat = new aspose.threed.LambertMaterial();
var tex = new aspose.threed.Texture();
tex.setName("crate");
tex.setFileName("crate.png");
// Assign the texture to the diffuse slot of the material by slot name
mat.setTexture("DiffuseColor", tex);

// Bind the material to the node's entity
box.setMaterial(mat);

// Save the scene, the FBX file references the image file
scene.save("textured.fbx", aspose.threed.FileFormat.FBX7400ASCII);
{{< /highlight >}}

The first argument of `setTexture` is the slot name — the diffuse slot of a Lambert material is `DiffuseColor`; other slots include `SpecularColor`, `EmissiveColor`, `AmbientColor` and `Normal`. Slots that a format has no native representation for are translated or dropped by the exporter on save.

## **Read the Texture Slots of a Material**

A `Material` can be enumerated to inspect the bound texture slots — each `TextureSlot` exposes the slot name and the texture:

{{< highlight "java" >}}
var it = box.getMaterial().iterator();
while (it.hasNext()) {
    var slot = it.next();
    console.log("Slot " + slot.getSlotName() + ": " + slot.getTexture().getName());
}
{{< /highlight >}}

The example material prints its diffuse slot:

```
Slot DiffuseColor: crate
```

`Material.getTexture(slotName)` returns the texture of a single slot directly.

## **Embed Textures into a Single glTF File**

glTF 2.0 exports can embed all external assets as base64 data URIs, producing a single self-contained file — set `embedAssets` on `GltfSaveOptions`:

{{< highlight "java" >}}
var gltfOpt = new aspose.threed.GltfSaveOptions(aspose.threed.FileFormat.GLTF2);
gltfOpt.setEmbedAssets(true);
scene.save("textured.gltf", gltfOpt);
{{< /highlight >}}
