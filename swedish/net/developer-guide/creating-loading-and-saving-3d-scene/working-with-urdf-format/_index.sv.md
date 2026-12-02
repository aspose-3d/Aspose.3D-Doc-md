---
title: Arbeta med URDF-formatet
type: docs
weight: 122
url: /sv/net/working-with-urdf-format/
description: "Aspose.3D for .NET kan importera och exportera URDF-filer (Unified Robot Description Format) som används av ROS och robotiksimulatorer för att beskriva robotar."
---

{% alert color="primary" %}

Denna funktion stöds från version 26.8 eller senare.

{% /alert %}
# **Vad är URDF?**
URDF (Unified Robot Description Format) är ett XML-format som används av ROS och robotiksimulatorer som Gazebo för att beskriva robotar – deras länkar, leder och tillhörande geometri. När du importerar en URDF-fil får du en vanlig Aspose.3D-scen som du kan konvertera till glTF, FBX eller annat stödt format.

# **Öppna filer i URDF-format**
Aspose.3D importerar `<visual>`-geometrin för varje länk. Sätt `UrdfLoadOptions.LoadCollisionGeometry` till `true` för att även importera `<collision>`-geometrin, som robotar använder för fysiksimulering.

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

# **Spara i URDF-format**
Scener exporteras till URDF med filformatet `URDF`. Länkar vars geometri är ett mesh skrivs som externa mesh-filer bredvid URDF-filen – egenskapen `UrdfSaveOptions.MeshFormat` väljer vilket mesh-format som ska användas och `Indented` aktiver indenterad XML-utdata.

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

För en scen som innehåller en länk med namnet `link1` med mesh-geometri blir resultatet en URDF-fil som refererar till det exporterade meshet:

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
