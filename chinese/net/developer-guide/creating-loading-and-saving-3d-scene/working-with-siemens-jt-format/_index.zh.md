---
title: 使用 Siemens JT 格式
type: docs
weight: 121
url: /zh/net/working-with-siemens-jt-format/
description: "Aspose.3D for .NET 可以读取 8、9 和 10 版本的 Siemens JT 文件，选择要导入的细节层级，并将场景导回 JT 10。"
---

{% alert color="primary" %}

导入 JT 10 文件以及将场景导出为 JT 10 需要 26.7 或更高版本。

{% /alert %}
# **打开 Siemens JT 文件格式**
Aspose.3D for .NET 允许您读取 8、9 和 10 版本的 Siemens JT 文件。JT 文件通常为同一几何体存储多个细节层级 (LOD) 网格，以便 CAD 查看器用细节换取速度。`JtLoadOptions.LevelOfDetail` 属性选择要加载的 LOD 网格，或全部加载。

{{< highlight "csharp" >}}
using Aspose.ThreeD.Formats;
// Load a Siemens JT file
var scene = Scene.FromFile("input.jt");

// Or load it with JT options, choosing the level of detail to import
var loadOptions = new JtLoadOptions();
// Load all level-of-detail meshes defined in the JT file
loadOptions.LevelOfDetail = JtLoadLevelOfDetail.All;
// Load PMI (Product Manufacturing Information) if present
loadOptions.LoadPMI = true;
var loaded = new Scene();
loaded.Open("input.jt", loadOptions);
{{< /highlight >}}

# **保存 Siemens JT 文件格式**
您可以使用 `SiemensJT10` 文件格式将场景导出为 Siemens JT 10。`JtSaveOptions` 类控制法线导出和顶点量化，以牺牲精度来减小文件大小。

{{< highlight "csharp" >}}
using Aspose.ThreeD.Formats;
// Load a scene to save
var scene = Scene.FromFile("input.jt");
// Save the scene back to a JT 10 file
var saveOptions = (JtSaveOptions)FileFormat.SiemensJT10.CreateSaveOptions();
saveOptions.ExportNormals = true;
// Quantize vertex positions to 16 bits to reduce file size
saveOptions.VertexQuantizationBits = 16;
scene.Save("output.jt", saveOptions);
{{< /highlight >}}

{% alert color="primary" %}

将场景保存为 JT 时，无论源文件使用何种 JT 版本，文件始终以 JT 10 格式写入。

{% /alert %}
