---
title: Trabajar con el formato Siemens JT
type: docs
weight: 121
url: /es/net/working-with-siemens-jt-format/
description: "Aspose.3D for .NET puede leer archivos Siemens JT en las versiones 8, 9 y 10, elegir qué nivel de detalle importar y exportar escenas de vuelta a JT 10."
---

{% alert color="primary" %}

Importar archivos JT 10 y exportar escenas a JT 10 requiere la versión 26.7 o superior.

{% /alert %}
# **Abrir archivos en formato Siemens JT**
Aspose.3D for .NET permite leer archivos Siemens JT en las versiones 8, 9 y 10. Los archivos JT suelen almacenar múltiples mallas de nivel de detalle (LOD) para la misma geometría, de modo que los visores CAD pueden cambiar detalle por velocidad. La propiedad `JtLoadOptions.LevelOfDetail` selecciona qué malla LOD cargar, o las carga todas.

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

# **Guardar en formato Siemens JT**
Puede exportar una escena a Siemens JT 10 usando el formato de archivo `SiemensJT10`. La clase `JtSaveOptions` controla la exportación de normales y la cuantización de vértices, que reduce el tamaño del archivo a costa de precisión.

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

Al guardar una escena en JT, el archivo siempre se escribe en formato JT 10 independientemente de la versión JT del archivo de origen.

{% /alert %}
