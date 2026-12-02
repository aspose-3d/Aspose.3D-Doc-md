---
title: العمل مع صيغة Siemens JT
type: docs
weight: 121
url: /ar/net/working-with-siemens-jt-format/
description: "يمكن لـ Aspose.3D for .NET قراءة ملفات Siemens JT بالإصدارات 8 و9 و10، واختيار مستوى التفاصيل المراد استيراده، وتصدير المشاهد مرة أخرى إلى JT 10."
---

{% alert color="primary" %}

استيراد ملفات JT 10 وتصدير المشاهد إلى JT 10 يتطلب الإصدار 26.7 أو أحدث.

{% /alert %}
# **فتح ملفات بصيغة Siemens JT**
يتيح Aspose.3D for .NET قراءة ملفات Siemens JT بالإصدارات 8 و9 و10. غالبًا ما تخزن ملفات JT عدة شبكات بمستويات تفاصيل (LOD) لنفس الهندسة ليتمكن عارضات CAD من مقايضة التفاصيل بالسرعة. تحدد الخاصية `JtLoadOptions.LevelOfDetail` شبكة LOD التي يجب تحميلها أو تحميلها جميعًا.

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

# **الحفظ بصيغة Siemens JT**
يمكنك تصدير مشهد إلى Siemens JT 10 باستخدام صيغة الملفات `SiemensJT10`. يتحكم الصف `JtSaveOptions` في تصدير Normals وتكميم الرؤوس مما يقلل حجم الملف على حساب الدقة.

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

عند حفظ مشهد بصيغة JT، يُكتب الملف دائمًا بصيغة JT 10 بغض النظر عن إصدار JT في الملف المصدر.

{% /alert %}
