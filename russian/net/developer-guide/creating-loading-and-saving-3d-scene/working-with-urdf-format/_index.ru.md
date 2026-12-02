---
title: Работа с форматом URDF
type: docs
weight: 122
url: /ru/net/working-with-urdf-format/
description: "Aspose.3D for .NET может импортировать и экспортировать файлы формата URDF (Unified Robot Description Format), используемого ROS и симуляторами робототехники для описания роботов."
---

{% alert color="primary" %}

Эта функция поддерживается в версии 26.8 или новее.

{% /alert %}
# **Что такое URDF?**
URDF (Unified Robot Description Format) — это XML-формат, используемый в ROS и симуляторах робототехники, таких как Gazebo, для описания роботов — их звеньев, соединений и прикреплённой геометрии. Импортировав файл URDF, вы получите обычную сцену Aspose.3D, которую можно преобразовать в glTF, FBX или любой другой поддерживаемый формат.

# **Открытие файла формата URDF**
Aspose.3D импортирует геометрию `<visual>` каждого звена. Установите `UrdfLoadOptions.LoadCollisionGeometry` в `true`, чтобы также импортировать геометрию `<collision>`, которую роботы используют для физического моделирования.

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

# **Сохранение в формате URDF**
Сцены экспортируются в URDF с помощью формата файлов `URDF`. Звенья, геометрия которых является мешем, записываются как внешние файлы мешей рядом с файлом URDF — свойство `UrdfSaveOptions.MeshFormat` выбирает используемый формат меша, а `Indented` включает форматированный вывод XML.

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

Для сцены со звеном `link1`, геометрия которого является мешем, получится файл URDF, ссылающийся на экспортированный меш:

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
