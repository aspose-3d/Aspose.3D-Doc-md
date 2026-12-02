---
title: Travailler avec le format Siemens JT
type: docs
weight: 121
url: /fr/net/working-with-siemens-jt-format/
description: "Aspose.3D for .NET peut lire les fichiers Siemens JT en versions 8, 9 et 10, choisir le niveau de détail à importer et exporter des scènes vers JT 10."
---

{% alert color="primary" %}

L'importation de fichiers JT 10 et l'exportation de scènes vers JT 10 nécessitent la version 26.7 ou supérieure.

{% /alert %}
# **Ouvrir un fichier au format Siemens JT**
Aspose.3D for .NET permet de lire les fichiers Siemens JT versions 8, 9 et 10. Les fichiers JT stockent souvent plusieurs maillages de niveau de détail (LOD) pour la même géométrie, afin que les visionneuses CAD puissent échanger du détail contre de la vitesse. La propriété `JtLoadOptions.LevelOfDetail` sélectionne le maillage LOD à charger, ou les charge tous.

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

# **Enregistrer au format Siemens JT**
Vous pouvez exporter une scène vers Siemens JT 10 avec le format de fichier `SiemensJT10`. La classe `JtSaveOptions` contrôle l'exportation des normales et la quantification des sommets, qui réduit la taille du fichier au prix de la précision.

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

Lorsque vous enregistrez une scène en JT, le fichier est toujours écrit au format JT 10 quelle que soit la version JT du fichier source.

{% /alert %}
