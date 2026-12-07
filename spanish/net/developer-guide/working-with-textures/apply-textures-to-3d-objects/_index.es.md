---
title: Aplicar texturas a objetos 3D
type: docs
weight: 10
url: /es/net/apply-textures-to-3d-objects/
description: "Aspose.3D for .NET permite vincular imágenes de textura a las ranuras del material — una textura hace referencia a un archivo de imagen externo y la exportación glTF 2.0 puede incrustar todos los recursos externos en un único archivo autónomo."
---

# **Aplicar texturas a objetos 3D**

Un material define cómo reacciona una superficie a la luz, y las texturas vinculadas a las ranuras del material proporcionan las imágenes reales — color difuso, brillos, mapas normales, etc. Aspose.3D representa una textura de imagen con la clase `Texture`; hace referencia a un archivo de imagen externo y la geometría se refiere a la textura a través del material al que está vinculada.

## **Asignar una textura difusa**

Este ejemplo de código crea una caja, le asigna un `LambertMaterial` texturizado y guarda la escena en FBX:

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

`Material.MapDiffuse` es uno de los nombres de ranura predefinidos — la clase también define `MapSpecular`, `MapEmissive`, `MapAmbient` y `MapNormal`. Las ranuras que un formato no representa de forma nativa se traducen o descartan en el guardado.

## **Leer las ranuras de textura de un material**

Un `Material` puede enumerarse para inspeccionar las ranuras de textura vinculadas — cada `TextureSlot` expone el nombre de la ranura y la textura:

{{< highlight "csharp" >}}
foreach (var slot in (LambertMaterial)box.Material)
{
    Console.WriteLine("Slot {0}: {1}", slot.SlotName, slot.Texture.Name);
}
{{< /highlight >}}

El material del ejemplo imprime su ranura difusa:

```
Slot DiffuseColor: crate
```

`Material.GetTexture(slotName)` devuelve directamente la textura de una sola ranura.

## **Incrustar texturas en un único archivo glTF**

Las exportaciones glTF 2.0 pueden incrustar todos los recursos externos como data URI base64, produciendo un único archivo autónomo — establezca `EmbedAssets` en `GltfSaveOptions`:

{{< highlight "csharp" >}}
var gltfOpt = new GltfSaveOptions(FileFormat.GLTF2);
gltfOpt.EmbedAssets = true;
scene.Save("textured.gltf", gltfOpt);
{{< /highlight >}}
