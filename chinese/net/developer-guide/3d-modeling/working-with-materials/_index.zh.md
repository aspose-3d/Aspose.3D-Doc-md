---
title: 使用材质
type: docs
weight: 40
url: /zh/net/working-with-materials/
description: "Aspose.3D for .NET 允许您为场景节点附加 Lambert、Phong 和基于物理的渲染(PBR)材质，将传统材质转换为 PBR，并通过支持 PBR 的格式(如 glTF 2.0)保存。"
---

# **使用材质**

材质定义表面如何对光照作出反应。Aspose.3D 提供两种经典着色材质——`LambertMaterial`(仅漫反射)和 `PhongMaterial`(增加高光和光泽度)——以及现代格式(如 glTF 2.0)使用的基于物理的 `PbrMaterial`。

材质附加到承载几何体的节点上:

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

## **基于物理的渲染材质**

`PbrMaterial` 遵循金属度-粗糙度模型:`Albedo` 基色、`MetallicFactor`(0 = 电介质,1 = 金属)和 `RoughnessFactor`(0 = 镜面,1 = 完全粗糙)。每个知名的 PBR 纹理槽——albedo、normal、occlusion、emissive、metallic-roughness——都以属性形式暴露:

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

导出的 glTF 文件包含标准的 `pbrMetallicRoughness` 材质定义,因此任何兼容 glTF 的查看器都能按创作意图渲染该材质。

## **将传统材质转换为 PBR**

`PbrMaterial.FromMaterial` 将经典材质转换为 PBR 材质——漫反射颜色成为 albedo:

{{< highlight "csharp" >}}
var lambert = new LambertMaterial();
lambert.DiffuseColor = new Vector3(0.8, 0.4, 0.2);

PbrMaterial converted = PbrMaterial.FromMaterial(lambert);
Console.WriteLine("converted albedo: {0}", converted.Albedo); // (0.8 0.4 0.2)
{{< /highlight >}}

{{% alert color="primary" %}}

将仍使用传统材质的场景导出为 glTF 2.0 时,导出器可以为您进行转换——参见[自定义非 PBR 到 PBR 材质转换](/3d/net/customize-non-pbr-to-pbr-materials-conversion-before-saving-3d-scenes-to-gltf-2-0-format/)。

{{% /alert %}}
