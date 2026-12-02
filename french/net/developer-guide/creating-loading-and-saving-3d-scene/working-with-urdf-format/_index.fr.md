---
title: Travailler avec le format URDF
type: docs
weight: 122
url: /fr/net/working-with-urdf-format/
description: "Aspose.3D for .NET peut importer et exporter des fichiers URDF (Unified Robot Description Format) utilisés par ROS et les simulateurs de robotique pour décrire les robots."
---

{% alert color="primary" %}

Cette fonctionnalité est prise en charge à partir de la version 26.8.

{% /alert %}
# **Qu'est-ce que l'URDF ?**
L'URDF (Unified Robot Description Format) est un format XML utilisé par ROS et les simulateurs de robotique tels que Gazebo pour décrire les robots : leurs liens, leurs articulations et la géométrie qui y est attachée. L'importation d'un fichier URDF donne une scène Aspose.3D ordinaire, que vous pouvez convertir en glTF, FBX ou tout autre format pris en charge.

# **Ouvrir un fichier au format URDF**
Aspose.3D importe la géométrie `<visual>` de chaque lien. Définissez `UrdfLoadOptions.LoadCollisionGeometry` sur `true` pour importer également la géométrie `<collision>`, utilisée par les robots pour la simulation physique.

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

# **Enregistrer au format URDF**
Les scènes sont exportées vers URDF avec le format de fichier `URDF`. Les liens dont la géométrie est un maillage sont écrits sous forme de fichiers de maillage externes à côté du fichier URDF — la propriété `UrdfSaveOptions.MeshFormat` sélectionne le format de maillage à utiliser et `Indented` active la sortie XML indentée.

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

Pour une scène contenant un lien nommé `link1` dont la géométrie est un maillage, cela produit un fichier URDF référençant le maillage exporté :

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
