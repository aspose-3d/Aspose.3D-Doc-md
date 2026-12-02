---
title: Lavorare con il formato Siemens JT
type: docs
weight: 121
url: /it/net/working-with-siemens-jt-format/
description: "Aspose.3D for .NET può leggere file Siemens JT nelle versioni 8, 9 e 10, scegliere quale livello di dettaglio importare ed esportare scene in JT 10."
---

{% alert color="primary" %}

L'importazione di file JT 10 e l'esportazione di scene in JT 10 richiedono la versione 26.7 o superiore.

{% /alert %}
# **Aprire file in formato Siemens JT**
Aspose.3D for .NET consente di leggere file Siemens JT nelle versioni 8, 9 e 10. I file JT spesso memorizzano più mesh a livello di dettaglio (LOD) per la stessa geometria, così i visualizzatori CAD possono scambiare dettaglio con velocità. La proprietà `JtLoadOptions.LevelOfDetail` seleziona quale mesh LOD caricare, o le carica tutte.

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

# **Salvare in formato Siemens JT**
È possibile esportare una scena in Siemens JT 10 usando il formato file `SiemensJT10`. La classe `JtSaveOptions` controlla l'esportazione delle normali e la quantizzazione dei vertici, che riduce le dimensioni del file a scapito della precisione.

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

Quando si salva una scena in JT, il file viene sempre scritto in formato JT 10 indipendentemente dalla versione JT del file di origine.

{% /alert %}
