---
title: Working with URDF Format
type: docs
weight: 122
url: /nodejs-java/working-with-urdf-format/
description: Aspose.3D for Node.js via Java can import and export Unified Robot Description Format (URDF) files used by ROS and robotics simulators to describe robots.
---

{{% alert color="primary" %}}

This feature is supported by version 26.8 or greater.

{{% /alert %}}
# **What is URDF?**
URDF (Unified Robot Description Format) is an XML format used by ROS and robotics simulators such as Gazebo to describe robots — their links, joints and the geometry attached to them. Importing a URDF file gives you the robot as a regular Aspose.3D scene, so you can convert it to glTF, FBX or any other supported format.

# **Open URDF File Format**
Aspose.3D imports the `<visual>` geometry of every link. Set `UrdfLoadOptions.setLoadCollisionGeometry()` to `true` to also import the `<collision>` geometry, which robots use for physics simulation.

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

// Create a new scene
var scene = new aspose.threed.Scene();
// Build a simple robot link
var link = scene.getRootNode().createChildNode("link1");
link.setEntity(new aspose.threed.Box());
// Save the scene as URDF file
scene.save("output.urdf", aspose.threed.FileFormat.URDF);

// Load it back with URDF options
var loadOptions = new aspose.threed.UrdfLoadOptions();
// Load collision geometry from the URDF file
loadOptions.setLoadCollisionGeometry(true);
var loaded = new aspose.threed.Scene();
loaded.open("output.urdf", loadOptions);
{{< /highlight >}}

# **Save URDF File Format**
Scenes are exported to URDF with the `URDF` file format. Links whose geometry is a mesh are written as external mesh files next to the URDF file — the `UrdfSaveOptions.setMeshFormat()` method selects which mesh format to use, and `setIndented()` enables pretty-printed XML output.

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

// Save with options: pretty-printed XML, meshes exported as OBJ
var saveOptions = new aspose.threed.UrdfSaveOptions();
saveOptions.setIndented(true);
saveOptions.setMeshFormat(aspose.threed.FileFormat.WAVEFRONTOBJ);
scene.save("output_indented.urdf", saveOptions);
{{< /highlight >}}

For a scene containing a link named `link1` with mesh geometry, this produces a URDF file that references the exported mesh:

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
