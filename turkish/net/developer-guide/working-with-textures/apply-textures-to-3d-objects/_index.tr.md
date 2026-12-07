---
title: 3D nesnelere doku uygulama
type: docs
weight: 10
url: /tr/net/apply-textures-to-3d-objects/
description: "Aspose.3D for .NET, doku görüntülerini malzeme yuvalarına bağlamanızı sağlar — bir doku harici bir görüntü dosyasına referans verir ve glTF 2.0 dışa aktarma tüm harici varlıkları tek bir kendi kendine yeterli dosyaya gömebilir."
---

# **3D nesnelere doku uygulama**

Bir malzeme, bir yüzeyin ışığa nasıl tepki verdiğini tanımlar; malzemenin yuvalarına bağlanan dokular gerçek görüntüleri sağlar — difüz renk, parlama, normal haritaları vb. Aspose.3D bir doku görüntüsünü `Texture` sınıfıyla temsil eder; harici bir görüntü dosyasına referans verir ve geometri, dokuya bağlı olduğu malzeme üzerinden dokuya atıfta bulunur.

## **Bir difüz doku atama**

Bu kod örneği bir kutu oluşturur, ona dokulu bir `LambertMaterial` atar ve sahneyi FBX olarak kaydeder:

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

`Material.MapDiffuse` öntanımlı yuva adlarından biridir — sınıf ayrıca `MapSpecular`, `MapEmissive`, `MapAmbient` ve `MapNormal` tanımlar. Bir formatın yerel olarak temsil etmediği yuvalar kaydetme sırasında dışa aktarıcı tarafından çevrilir veya atılır.

## **Bir malzemenin doku yuvalarını okuma**

Bir `Material`, bağlı doku yuvalarını incelemek için numaralandırılabilir — her `TextureSlot` yuva adını ve dokuyu ortaya koyar:

{{< highlight "csharp" >}}
foreach (var slot in (LambertMaterial)box.Material)
{
    Console.WriteLine("Slot {0}: {1}", slot.SlotName, slot.Texture.Name);
}
{{< /highlight >}}

Örnek malzeme difüz yuvasını yazdırır:

```
Slot DiffuseColor: crate
```

`Material.GetTexture(slotName)`, tek bir yuvanın dokusunu doğrudan döndürür.

## **Dokuları tek bir glTF dosyasına gömme**

glTF 2.0 dışa aktarma, tüm harici varlıkları base64 data URI olarak gömebilir ve tek bir kendi kendine yeterli dosya üretebilir — `GltfSaveOptions` üzerinde `EmbedAssets` değerini ayarlayın:

{{< highlight "csharp" >}}
var gltfOpt = new GltfSaveOptions(FileFormat.GLTF2);
gltfOpt.EmbedAssets = true;
scene.Save("textured.gltf", gltfOpt);
{{< /highlight >}}
