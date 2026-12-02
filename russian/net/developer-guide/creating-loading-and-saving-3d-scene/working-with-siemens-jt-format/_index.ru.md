---
title: Работа с форматом Siemens JT
type: docs
weight: 121
url: /ru/net/working-with-siemens-jt-format/
description: "Aspose.3D for .NET может читать файлы Siemens JT версий 8, 9 и 10, выбирать импортируемый уровень детализации и экспортировать сцены обратно в JT 10."
---

{% alert color="primary" %}

Импорт файлов JT 10 и экспорт сцен в JT 10 требуют версии 26.7 или новее.

{% /alert %}
# **Открытие файла формата Siemens JT**
Aspose.3D for .NET позволяет читать файлы Siemens JT версий 8, 9 и 10. Файлы JT часто хранят несколько мешей уровня детализации (LOD) для одной геометрии, чтобы CAD-просмотрщики могли обменять детализацию на скорость. Свойство `JtLoadOptions.LevelOfDetail` выбирает, какой LOD-меш загружать, или загружает их все.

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

# **Сохранение в формате Siemens JT**
Экспортировать сцену в Siemens JT 10 можно с помощью формата файлов `SiemensJT10`. Класс `JtSaveOptions` управляет экспортом нормалей и квантованием вершин, что уменьшает размер файла ценой точности.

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

При сохранении сцены в JT файл всегда записывается в формате JT 10 независимо от версии JT исходного файла.

{% /alert %}
