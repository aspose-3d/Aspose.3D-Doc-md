---
title: Arbeiten mit dem URDF-Format
type: docs
weight: 122
url: /de/net/working-with-urdf-format/
description: "Aspose.3D for .NET kann URDF-Dateien (Unified Robot Description Format) importieren und exportieren, die von ROS und Robotik-Simulatoren zur Beschreibung von Robotern verwendet werden."
---

{% alert color="primary" %}

Diese Funktion wird ab Version 26.8 unterstützt.

{% /alert %}
# **Was ist URDF?**
URDF (Unified Robot Description Format) ist ein XML-Format, das von ROS und Robotik-Simulatoren wie Gazebo verwendet wird, um Roboter zu beschreiben – ihre Links, Gelenke und die zugeordnete Geometrie. Beim Import einer URDF-Datei erhalten Sie eine reguläre Aspose.3D-Szene, die Sie in glTF, FBX oder ein anderes unterstütztes Format konvertieren können.

# **URDF-Dateiformat öffnen**
Aspose.3D importiert die `<visual>`-Geometrie jedes Links. Setzen Sie `UrdfLoadOptions.LoadCollisionGeometry` auf `true`, um auch die `<collision>`-Geometrie zu importieren, die Roboter für die Physiksimulation verwenden.

{{< highlight "csharp" >}}
using Aspose.ThreeD.Formats;
// Create a new scene
var scene = new Scene();
// Build a simple robot link
var link = scene.RootNode.CreateChildNode("link1");
link.Entity = new Box();
// Save the scene as URDF file
scene.Save("output.urdf", FileFormat.URDF);

// Load it back with URDF options
var loadOptions = new UrdfLoadOptions();
// Load collision geometry from the URDF file
loadOptions.LoadCollisionGeometry = true;
var loaded = new Scene();
loaded.Open("output.urdf", loadOptions);
{{< /highlight >}}

# **Im URDF-Format speichern**
Szenen werden mit dem Dateiformat `URDF` nach URDF exportiert. Links, deren Geometrie ein Mesh ist, werden als externe Mesh-Dateien neben der URDF-Datei geschrieben – die Eigenschaft `UrdfSaveOptions.MeshFormat` wählt das zu verwendende Mesh-Format, und `Indented` aktiviert die eingerückte XML-Ausgabe.

{{< highlight "csharp" >}}
using Aspose.ThreeD.Formats;
// Load the scene to save
var scene = Scene.FromFile("output.urdf");
// Save with options: pretty-printed XML, meshes exported as OBJ
var saveOptions = new UrdfSaveOptions();
saveOptions.Indented = true;
saveOptions.MeshFormat = FileFormat.WavefrontOBJ;
scene.Save("output_indented.urdf", saveOptions);
{{< /highlight >}}

Für eine Szene mit einem Link namens `link1`, dessen Geometrie ein Mesh ist, entsteht eine URDF-Datei, die auf das exportierte Mesh verweist:

{{< highlight "xml" >}}
<?xml version="1.0" encoding="utf-8"?>
<robot name="RootNode">
  <link name="link1">
    <visual>
      <geometry>
        <mesh filename="link1_visual0.obj" />
      </geometry>
    </visual>
  </link>
</robot>
{{< /highlight >}}
