---
title: Trabajar con el formato URDF
type: docs
weight: 122
url: /es/net/working-with-urdf-format/
description: "Aspose.3D for .NET puede importar y exportar archivos URDF (Unified Robot Description Format) que usan ROS y los simuladores de robótica para describir robots."
---

{% alert color="primary" %}

Esta función es compatible con la versión 26.8 o superior.

{% /alert %}
# **¿Qué es URDF?**
URDF (Unified Robot Description Format) es un formato XML usado por ROS y simuladores de robótica como Gazebo para describir robots: sus eslabones, articulaciones y la geometría asociada. Al importar un archivo URDF se obtiene una escena normal de Aspose.3D, que puede convertirse a glTF, FBX o cualquier otro formato compatible.

# **Abrir archivos en formato URDF**
Aspose.3D importa la geometría `<visual>` de cada eslabón. Establezca `UrdfLoadOptions.LoadCollisionGeometry` en `true` para importar también la geometría `<collision>`, que los robots usan para la simulación física.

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

# **Guardar en formato URDF**
Las escenas se exportan a URDF con el formato de archivo `URDF`. Los eslabones cuya geometría es una malla se escriben como archivos de malla externos junto al archivo URDF; la propiedad `UrdfSaveOptions.MeshFormat` selecciona el formato de malla a usar, e `Indented` activa la salida XML con sangría.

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

Para una escena que contiene un eslabón llamado `link1` con geometría de malla, esto produce un archivo URDF que hace referencia a la malla exportada:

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
