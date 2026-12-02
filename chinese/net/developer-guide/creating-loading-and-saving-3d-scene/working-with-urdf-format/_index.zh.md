---
title: 使用 URDF 格式
type: docs
weight: 122
url: /zh/net/working-with-urdf-format/
description: "Aspose.3D for .NET 可以导入和导出 ROS 及机器人仿真器（如 Gazebo）用来描述机器人的统一机器人描述格式 (URDF) 文件。"
---

{% alert color="primary" %}

此功能由 26.8 或更高版本支持。

{% /alert %}
# **什么是 URDF？**
URDF（统一机器人描述格式）是 ROS 和 Gazebo 等机器人仿真器用来描述机器人（连杆、关节及其附加几何体）的 XML 格式。导入 URDF 文件后，您将获得一个常规的 Aspose.3D 场景，可以将其转换为 glTF、FBX 或任何其他受支持的格式。

# **打开 URDF 文件格式**
Aspose.3D 会导入每个连杆的 `<visual>` 几何体。将 `UrdfLoadOptions.LoadCollisionGeometry` 设置为 `true` 还可以导入用于物理仿真的 `<collision>` 几何体。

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

# **以 URDF 格式保存**
使用 `URDF` 文件格式可将场景导出为 URDF。几何体为网格的连杆会作为外部网格文件写入 URDF 文件旁边——`UrdfSaveOptions.MeshFormat` 属性选择要使用的网格格式，`Indented` 启用格式化的 XML 输出。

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

对于包含名为 `link1` 且几何体为网格的连杆的场景，这将生成一个引用导出网格的 URDF 文件：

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
