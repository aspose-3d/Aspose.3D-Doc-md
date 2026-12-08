---
title: "Materyallerle Çalışma"
type: docs
weight: 40
url: /tr/java/working-with-materials/
description: "Aspose.3D for Java, sahne düğümlerine Lambert, Phong ve fiziksel tabanlı (PBR) materyaller eklemenize, klasik materyalleri PBR'ye dönüştürmenize ve bunları glTF 2.0 gibi PBR destekli formatlarla kaydetmenize olanak tanır."
---

# **Materyallerle Çalışma**

Bir materyal, bir yüzeyin ışığa nasıl tepki verdiğini tanımlar. Aspose.3D, iki klasik gölgeleme materyali sunar — `LambertMaterial` (yalnızca difüz) ve `PhongMaterial` (speküler parlamalar ve parlaklık ekler) — ayrıca glTF 2.0 gibi modern formatların kullandığı fiziksel tabanlı bir `PbrMaterial` sağlar.

Materyaller, geometriyi taşıyan düğüme eklenir:

{{< highlight "java" >}}
Scene scene = new Scene();
Node box = scene.getRootNode().createChildNode("box", new Box());

// A Phong material, the diffuse color components are in the 0..1 range
PhongMaterial phong = new PhongMaterial();
phong.setDiffuseColor(new Vector3(1, 0.549, 0.039));
phong.setSpecularColor(new Vector3(0.2, 0.2, 0.2));
phong.setShininess(32);
box.setMaterial(phong);

scene.save("phong.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

## **Fiziksel Tabanlı Render Materyalleri (PBR)**

`PbrMaterial` metalness-roughness modelini izler: bir `Albedo` temel rengi, bir `MetallicFactor` (0 = dielektrik, 1 = metal) ve bir `RoughnessFactor` (0 = ayna, 1 = tamamen pürüzlü). Bilinen her PBR doku yuvası — albedo, normal, occlusion, emissive, metallic-roughness — bir özellik olarak sunulur:

{{< highlight "java" >}}
Scene scene = new Scene();
Node box = scene.getRootNode().createChildNode("box", new Box());

PbrMaterial pbr = new PbrMaterial();
pbr.setAlbedo(new Vector3(1, 0.549, 0.039));
pbr.setMetallicFactor(0.2);
pbr.setRoughnessFactor(0.6);

box.setMaterial(pbr);
// glTF 2.0 is the native format for PBR materials
scene.save("pbr.glb", FileFormat.GLTF2);
{{< /highlight >}}

Dışa aktarılan glTF dosyası standart `pbrMetallicRoughness` materyal tanımını taşır, böylece sahne her glTF uyumlu görüntüleyicide aynı şekilde render edilir.

## **Klasik Bir Materyali PBR'ye Dönüştürme**

`PbrMaterial.fromMaterial`, klasik bir materyali PBR materyaline dönüştürür — difüz renk albedo'ya dönüşür:

{{< highlight "java" >}}
LambertMaterial lambert = new LambertMaterial();
lambert.setDiffuseColor(new Vector3(0.8, 0.4, 0.2));

PbrMaterial converted = PbrMaterial.fromMaterial(lambert);
Vector3 albedo = converted.getAlbedo();
System.out.println("converted albedo: " + albedo.x + " " + albedo.y + " " + albedo.z); // 0.8 0.4 0.2
{{< /highlight >}}
