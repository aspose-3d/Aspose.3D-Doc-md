---
title: Arbeta med Siemens JT-formatet
type: docs
weight: 121
url: /sv/net/working-with-siemens-jt-format/
description: "Aspose.3D for .NET kan läsa Siemens JT-filer i versionerna 8, 9 och 10, välja vilken detaljnivå som ska importeras och exportera scener tillbaka till JT 10."
---

{% alert color="primary" %}

Import av JT 10-filer och export av scener till JT 10 kräver version 26.7 eller senare.

{% /alert %}
# **Öppna filer i Siemens JT-format**
Aspose.3D for .NET låter dig läsa Siemens JT-filer i versionerna 8, 9 och 10. JT-filer lagrar ofta flera mesh med olika detaljnivå (LOD) för samma geometri så att CAD-visare kan byta detalj mot hastighet. Egenskapen `JtLoadOptions.LevelOfDetail` väljer vilken LOD-mesh som ska laddas, eller laddar alla.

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

# **Spara i Siemens JT-format**
Du kan exportera en scen till Siemens JT 10 med filformatet `SiemensJT10`. Klassen `JtSaveOptions` styr normalexport och vertexkvantisering, som minskar filstorleken på bekostnad av precision.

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

När du sparar en scen som JT skrivs filen alltid i JT 10-format oavsett JT-versionen i källfilen.

{% /alert %}
