---
title: 为 3D 对象应用纹理
type: docs
weight: 10
url: /zh/net/apply-textures-to-3d-objects/
description: "Aspose.3D for .NET 允许您将图像纹理绑定到材质槽——纹理引用外部图像文件,glTF 2.0 导出可将所有外部资产嵌入单个自包含文件。"
---

# **为 3D 对象应用纹理**

材质定义表面如何对光照作出反应,绑定到材质槽的纹理提供实际图像——漫反射颜色、高光、法线贴图等。Aspose.3D 用 `Texture` 类表示图像纹理;它引用一个外部图像文件,几何体通过它绑定的材质引用该纹理。

## **指定漫反射纹理**

以下代码示例创建一个立方体,为其指定带纹理的 `LambertMaterial`,并将场景保存为 FBX:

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

`Material.MapDiffuse` 是预定义槽名之一——该类还定义了 `MapSpecular`、`MapEmissive`、`MapAmbient` 和 `MapNormal`。格式没有原生表示的槽会在保存时被导出器转换或丢弃。

## **读取材质的纹理槽**

可以枚举 `Material` 来检查绑定的纹理槽——每个 `TextureSlot` 暴露槽名和纹理:

{{< highlight "csharp" >}}
foreach (var slot in (LambertMaterial)box.Material)
{
    Console.WriteLine("Slot {0}: {1}", slot.SlotName, slot.Texture.Name);
}
{{< /highlight >}}

示例材质打印其漫反射槽:

```
Slot DiffuseColor: crate
```

`Material.GetTexture(slotName)` 直接返回单个槽的纹理。

## **将纹理嵌入单个 glTF 文件**

glTF 2.0 导出可以将所有外部资产嵌入为 base64 数据 URI,生成单个自包含文件——设置 `GltfSaveOptions` 的 `EmbedAssets`:

{{< highlight "csharp" >}}
var gltfOpt = new GltfSaveOptions(FileFormat.GLTF2);
gltfOpt.EmbedAssets = true;
scene.Save("textured.gltf", gltfOpt);
{{< /highlight >}}
