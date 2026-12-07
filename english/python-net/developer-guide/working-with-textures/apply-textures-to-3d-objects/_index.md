---
title: Apply Textures to 3D Objects
type: docs
weight: 10
url: /python-net/apply-textures-to-3d-objects/
description: Aspose.3D for Python via .NET lets you assign image textures to material slots — a texture references an external image file, and glTF 2.0 exports can embed all external assets into a single self-contained file.
---

# **Apply Textures to 3D Objects**

A material defines how a surface reacts to light, and textures bound to the material's slots supply the actual images — diffuse color, specular highlights, normal maps and so on. Aspose.3D represents an image texture with the `Texture` class; it references an external image file, and the geometry refers to the texture through the material it is bound to.

## **Assign a Diffuse Texture**

This code example creates a box, assigns a textured `LambertMaterial` to it, and saves the scene to FBX:

{{< highlight "python" >}}
from aspose.threed import Scene, FileFormat
from aspose.threed.entities import Box
from aspose.threed.shading import LambertMaterial, Material, Texture

scene = Scene()
box = scene.root_node.create_child_node("box", Box())

# Create the material and the texture, the texture references an external image file
mat = LambertMaterial()
tex = Texture()
tex.name = "crate"
tex.file_name = "crate.png"
# Assign the texture to the diffuse slot of the material
mat.set_texture(Material.MAP_DIFFUSE, tex)

# Bind the material to the node's entity
box.material = mat

# Save the scene, the FBX file references the image file
scene.save("textured.fbx", FileFormat.FBX7400ASCII)
{{< /highlight >}}

`Material.MAP_DIFFUSE` is one of the predefined slot names — the class also defines `MAP_SPECULAR`, `MAP_EMISSIVE`, `MAP_AMBIENT` and `MAP_NORMAL`. Slots that a format has no native representation for are translated or dropped by the exporter on save.

## **Read the Texture Slots of a Material**

A `Material` can be enumerated to inspect the bound texture slots — each `TextureSlot` exposes the slot name and the texture:

{{< highlight "python" >}}
for slot in box.material:
    print("Slot", slot.slot_name, ":", slot.texture.name)
{{< /highlight >}}

The example material prints its diffuse slot:

```
Slot DiffuseColor : crate
```

`Material.get_texture(slot_name)` returns the texture of a single slot directly.

## **Embed Textures into a Single glTF File**

glTF 2.0 exports can embed all external assets as base64 data URIs, producing a single self-contained file — set `embed_assets` on `GltfSaveOptions`:

{{< highlight "python" >}}
from aspose.threed.formats import GltfSaveOptions

opt = GltfSaveOptions(FileFormat.GLTF2)
opt.embed_assets = True
scene.save("textured.gltf", opt)
{{< /highlight >}}
