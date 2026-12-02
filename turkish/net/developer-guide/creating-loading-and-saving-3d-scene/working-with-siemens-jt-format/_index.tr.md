---
title: Siemens JT formatıyla çalışmak
type: docs
weight: 121
url: /tr/net/working-with-siemens-jt-format/
description: "Aspose.3D for .NET, 8, 9 ve 10 sürümlerindeki Siemens JT dosyalarını okuyabilir, hangi detay seviyesinin içe aktarılacağını seçebilir ve sahneleri JT 10 olarak dışa aktarabilir."
---

{% alert color="primary" %}

JT 10 dosyalarını içe aktarmak ve sahneleri JT 10 olarak dışa aktarmak 26.7 veya daha yeni bir sürüm gerektirir.

{% /alert %}
# **Siemens JT dosya formatını açmak**
Aspose.3D for .NET, 8, 9 ve 10 sürümlerindeki Siemens JT dosyalarını okumanıza olanak tanır. JT dosyaları aynı geometri için genellikle birden fazla detay seviyesi (LOD) mesh'i saklar, böylece CAD görüntüleyicileri detayı hıza takas edebilir. `JtLoadOptions.LevelOfDetail` özelliği hangi LOD mesh'in yükleneceğini seçer veya hepsini yükler.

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

# **Siemens JT formatında kaydetmek**
Sahneler `SiemensJT10` dosya formatıyla Siemens JT 10'a aktarılabilir. `JtSaveOptions` sınıfı normal dışa aktarımını ve dosya boyutunu küçültmek için hassasiyetten ödün veren vertex nicemlemesini denetler.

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

Bir sahneyi JT olarak kaydettiğinizde, kaynak dosyanın JT sürümünden bağımsız olarak dosya her zaman JT 10 formatında yazılır.

{% /alert %}
