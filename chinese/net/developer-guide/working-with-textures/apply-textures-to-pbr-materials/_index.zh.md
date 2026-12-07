---
title: 为 PBR 材质应用纹理
type: docs
weight: 12
url: /zh/net/apply-textures-to-pbr-materials/
description: "Aspose.3D for .NET 允许您在 PbrMaterial 上绑定全套 PBR 纹理槽——albedo、normal、metallic-roughness、occlusion 和 emissive——并通过 glTF 2.0 保存。"
---

# **为 PBR 材质应用纹理**

基于物理的 `PbrMaterial` 带有一组明确定义的纹理槽,现代格式(如 glTF 2.0)可原生存储:**albedo**(基色)、**normal**(表面微扰)、**metallic-roughness**(打包的 ORM 风格贴图)、**occlusion**(环境光遮蔽)和 **emissive**(自发光)。每个槽都是材质的直接属性:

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

导出的 GLB 包含标准的 glTF 2.0 材质定义——`baseColorTexture`、`normalTexture`、`occlusionTexture`、`emissiveTexture` 和 `metallicRoughness` 全部在场——任何兼容 glTF 的查看器都能按创作意图渲染该材质。

{{% alert color="primary" %}}

glTF 2.0 的 metallic-roughness 工作流将金属度和粗糙度打包到 `MetallicRoughness` 纹理的 **G 和 B 通道**中——请据此制作该贴图,而不是用单独的灰度图。

{{% /alert %}}

## **读回绑定的纹理**

与任何材质一样,可以枚举 `PbrMaterial` 来检查实际绑定的纹理槽(参见[为 3D 对象应用纹理](/3d/net/apply-textures-to-3d-objects/))——或直接按属性读取槽:

{{< highlight "csharp" >}}
PbrMaterial readBack = (PbrMaterial)box.Material;
Console.WriteLine("albedo texture: {0}", readBack.AlbedoTexture.FileName);
Console.WriteLine("normal texture: {0}", readBack.NormalTexture.FileName);
{{< /highlight >}}
