---
title: Arbeiten mit dem Siemens-JT-Format
type: docs
weight: 121
url: /de/net/working-with-siemens-jt-format/
description: "Aspose.3D for .NET kann Siemens-JT-Dateien in den Versionen 8, 9 und 10 lesen, den zu importierenden Detaillierungsgrad wählen und Szenen zurück nach JT 10 exportieren."
---

{% alert color="primary" %}

Das Importieren von JT-10-Dateien und das Exportieren von Szenen nach JT 10 erfordert Version 26.7 oder höher.

{% /alert %}
# **Siemens-JT-Dateiformat öffnen**
Aspose.3D for .NET ermöglicht das Lesen von Siemens-JT-Dateien in den Versionen 8, 9 und 10. JT-Dateien speichern oft mehrere Meshes mit unterschiedlichem Detaillierungsgrad (LOD) für dieselbe Geometrie, damit CAD-Viewer Detail gegen Geschwindigkeit tauschen können. Die Eigenschaft `JtLoadOptions.LevelOfDetail` wählt, welches LOD-Mesh geladen wird, oder lädt alle.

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

# **Im Siemens-JT-Format speichern**
Sie können eine Szene mit dem Dateiformat `SiemensJT10` nach Siemens JT 10 exportieren. Die Klasse `JtSaveOptions` steuert den Normalenexport und die Vertex-Quantisierung, die Dateigröße auf Kosten der Genauigkeit reduziert.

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

Beim Speichern einer Szene als JT wird die Datei immer im JT-10-Format geschrieben, unabhängig von der JT-Version der Quelldatei.

{% /alert %}
