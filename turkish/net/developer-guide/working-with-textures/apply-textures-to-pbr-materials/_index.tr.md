---
title: PBR malzemelerine doku uygulama
type: docs
weight: 12
url: /tr/net/apply-textures-to-pbr-materials/
description: "Aspose.3D for .NET, tam PBR doku yuvası setini — albedo, normal, metallic-roughness, occlusion ve emissive — bir PbrMaterial üzerinde bağlamanızı ve glTF 2.0 ile kaydetmenizi sağlar."
---

# **PBR malzemelerine doku uygulama**

Fiziksel tabanlı bir `PbrMaterial`, glTF 2.0 gibi modern formatların yerel olarak depoladığı iyi tanımlı bir doku yuvası seti taşır: **albedo** (taban rengi), **normal** (yüzey bozulmaları), **metallic-roughness** (paketlenmiş ORM tarzı harita), **occlusion** (ortam gölgelenmesi) ve **emissive** (kendinden aydınlatma). Her yuva, malzemenin doğrudan bir özelliğidir:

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

Dışa aktarılan GLB, standart glTF 2.0 malzeme tanımını içerir — `baseColorTexture`, `normalTexture`, `occlusionTexture`, `emissiveTexture` ve `metallicRoughness` hepsi mevcut — glTF uyumlu her görüntüleyici malzemeyi tasarlandığı gibi işler.

{{% alert color="primary" %}}

glTF 2.0'nın metallic-roughness iş akışı metalikliği ve pürüzlülüğü `MetallicRoughness` dokusunun **G ve B kanallarına** paketler — o haritayı ayrı gri tonlamalı görüntüler olarak değil, buna uygun tasarlayın.

{{% /alert %}}

## **Bağlı dokuları geri okuma**

Herhangi bir malzeme gibi, gerçekten bağlı doku yuvalarını incelemek için bir `PbrMaterial` numaralandırılabilir (bkz. [3D nesnelere doku uygulama](/3d/tr/apply-textures-to-3d-objects/)) — veya yuvalar doğrudan özellikle okunur:

{{< highlight "csharp" >}}
PbrMaterial readBack = (PbrMaterial)box.Material;
Console.WriteLine("albedo texture: {0}", readBack.AlbedoTexture.FileName);
Console.WriteLine("normal texture: {0}", readBack.NormalTexture.FileName);
{{< /highlight >}}
