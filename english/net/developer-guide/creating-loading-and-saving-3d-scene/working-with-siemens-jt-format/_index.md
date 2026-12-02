---
title: Working with Siemens JT Format
type: docs
weight: 121
url: /net/working-with-siemens-jt-format/
description: Aspose.3D for .NET can read Siemens JT files in versions 8, 9 and 10, choose which level of detail to import, and export scenes back to JT 10.
---

{{% alert color="primary" %}}

Importing JT 10 files and exporting scenes to JT 10 requires version 26.7 or greater.

{{% /alert %}}
# **Open Siemens JT File Format**
Aspose.3D for .NET lets you read Siemens JT files — versions 8, 9 and 10. JT files often store multiple level-of-detail (LOD) meshes for the same geometry so CAD viewers can trade detail for speed. The `JtLoadOptions.LevelOfDetail` property selects which LOD mesh to load, or loads them all.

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

# **Save Siemens JT File Format**
You can export a scene to Siemens JT 10 using the `SiemensJT10` file format. The `JtSaveOptions` class controls normal export and vertex quantization, which trades precision for file size.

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

{{% alert color="primary" %}}

When you save a scene to JT, the file is always written in JT 10 format regardless of the JT version the source file used.

{{% /alert %}}
