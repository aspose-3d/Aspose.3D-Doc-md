---
title: العمل مع صيغة URDF
type: docs
weight: 122
url: /ar/net/working-with-urdf-format/
description: "يمكن لـ Aspose.3D for .NET استيراد وتصدير ملفات URDF (صيغة وصف الروبوت الموحدة) التي يستخدمها ROS ومحاكيات الروبوتات لوصف الروبوتات."
---

{% alert color="primary" %}

 هذه الميزة مدعومة في الإصدار 26.8 أو أحدث.

{% /alert %}
# **ما هو URDF؟**
URDF (صيغة وصف الروبوت الموحدة) هي صيغة XML يستخدمها ROS ومحاكيات الروبوتات مثل Gazebo لوصف الروبوتات: روابطها ومفاصلها والهندسة المرفقة بها. عند استيراد ملف URDF تحصل على مشهد Aspose.3D عادي يمكن تحويله إلى glTF أو FBX أو أي صيغة مدعومة أخرى.

# **فتح ملفات بصيغة URDF**
يستورد Aspose.3D هندسة `<visual>` لكل رابط. اضبط `UrdfLoadOptions.LoadCollisionGeometry` على `true` لاستيراد هندسة `<collision>` أيضًا، والتي تستخدمها الروبوتات لمحاكاة الفيزياء.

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

# **الحفظ بصيغة URDF**
تُصدَّر المشاهد إلى URDF باستخدام صيغة الملفات `URDF`. الروابط التي هندستها شبكة (Mesh) تُكتب كملفات شبكة خارجية بجوار ملف URDF — تحدد الخاصية `UrdfSaveOptions.MeshFormat` صيغة الشبكة المستخدمة، و`Indented` تُمكّن إخراج XML منسقًا.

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

لمشهد تحتوي على رابط اسمه `link1` هندسته شبكة، ينتج ملف URDF يشير إلى الشبكة المصدَّرة:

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
