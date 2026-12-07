---
title: Malzemelerle çalışma
type: docs
weight: 40
url: /tr/net/working-with-materials/
description: "Aspose.3D for .NET, sahne düğümlerine Lambert, Phong ve fiziksel tabanlı render (PBR) malzemeleri bağlamanızı, klasik malzemeleri PBR'ye dönüştürmenizi ve glTF 2.0 gibi PBR destekli formatlarla kaydetmenizi sağlar."
---

# **Malzemelerle çalışma**

Bir malzeme, bir yüzeyin ışığa nasıl tepki verdiğini tanımlar. Aspose.3D iki klasik gölgeleme malzemesi sunar — `LambertMaterial` (yalnızca difüz) ve `PhongMaterial` (speküler parlama ve parlaklık ekler) — ayrıca glTF 2.0 gibi modern formatların kullandığı fiziksel tabanlı bir `PbrMaterial` sunar.

Malzemeler, geometriyi taşıyan düğüme bağlanır:

{{< highlight "csharp" >}}
var scene = new Scene();
var box = scene.RootNode.CreateChildNode("box", new Box());

// A Phong material, the diffuse color components are in the 0..1 range
var phong = new PhongMaterial();
phong.DiffuseColor = new Vector3(1, 0.549, 0.039);
phong.SpecularColor = new Vector3(0.2, 0.2, 0.2);
phong.Shininess = 32;
box.Material = phong;

scene.Save("phong.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

## **Fiziksel tabanlı render malzemeleri**

`PbrMaterial` metalik-pürüzlülük modelini izler: bir `Albedo` taban rengi, bir `MetallicFactor` (0 = dielektrik, 1 = metal) ve bir `RoughnessFactor` (0 = ayna, 1 = tamamen pürüzlü). Bilinen her PBR doku yuvası — albedo, normal, occlusion, emissive, metallic-roughness — bir özellik olarak sunulur:

{{< highlight "csharp" >}}
var scene = new Scene();
var box = scene.RootNode.CreateChildNode("box", new Box());

PbrMaterial pbr = new PbrMaterial();
pbr.Albedo = new Vector3(1, 0.549, 0.039);
pbr.MetallicFactor = 0.2;
pbr.RoughnessFactor = 0.6;

box.Material = pbr;
// glTF 2.0 is the native format for PBR materials
scene.Save("pbr.glb", FileFormat.GLTF2);
{{< /highlight >}}

Dışa aktarılan glTF dosyası standart `pbrMetallicRoughness` malzeme tanımını içerir — böylece glTF uyumlu her görüntüleyici malzemeyi tasarlandığı gibi işler.

## **Klasik bir malzemeyi PBR'ye dönüştürme**

`PbrMaterial.FromMaterial`, klasik bir malzemeyi PBR malzemesine dönüştürür — difüz renk albedo olur:

{{< highlight "csharp" >}}
var lambert = new LambertMaterial();
lambert.DiffuseColor = new Vector3(0.8, 0.4, 0.2);

PbrMaterial converted = PbrMaterial.FromMaterial(lambert);
Console.WriteLine("converted albedo: {0}", converted.Albedo); // (0.8 0.4 0.2)
{{< /highlight >}}

{{% alert color="primary" %}}

Hâlâ klasik malzemeler kullanan bir sahneyi glTF 2.0'a dışa aktarırken dışa aktarıcı dönüştürmeyi sizin adınıza yapabilir — bkz. [PBR olmayan malzemelerin PBR'ye dönüştürmesini özelleştirme](/3d/net/customize-non-pbr-to-pbr-materials-conversion-before-saving-3d-scenes-to-gltf-2-0-format/).

{{% /alert %}}
