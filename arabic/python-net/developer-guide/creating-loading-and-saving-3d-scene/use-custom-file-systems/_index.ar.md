---
title: "تحميل وحفظ مشاهد ثلاثية الأبعاد بأنظمة ملفات مخصصة"
type: docs
weight: 60
url: /ar/python-net/use-custom-file-systems/
description: "يحل Aspose.3D for Python via .NET ملفات التبعيات — المخازن الخارجية والمواد والأنسجة — عبر FileSystem. أعد توجيهها إلى أرشيف ZIP، أو امنع الوصول إلى الملفات كليًا."
---

# **تحميل وحفظ مشاهد ثلاثية الأبعاد بأنظمة ملفات مخصصة**

نادرًا ما يعيش المشهد وحده: ملفات glTF تشير إلى `buffer.bin` خارجي وصور أنسجة، وملفات FBX قد تحمل فيديوهات أنسجة. يحل Aspose.3D كل هذه **ملفات التبعيات عبر `FileSystem`**، الذي تقبله خيارات التحميل والحفظ عبر خاصية `file_system`. تكشف روابط Python هذه المصانع:

| المصنع | السلوك |
|---------|-----------|
| `FileSystem.create_local_file_system(dir)` | يقرأ/يكتب ملفات حقيقية تحت `dir` (الافتراضي) |
| `FileSystem.create_zip_file_system(fileName)` | وصول للقراءة فقط إلى إدخالات أرشيف ZIP |
| `FileSystem.create_dummy_file_system()` | الملفات المفقودة تُتجاهل بصمت — لا يُقرأ أو يُكتب أي شيء |

{{% alert color="primary" %}}

ملف المشهد الرئيسي نفسه يُفتح/يُحفظ دائمًا في المسار الذي تمرره إلى `open`/`save` — يغطي `FileSystem` **ملفات التبعيات** التي يقرأها أو يكتبها المحمّلون والمصدِّرون في الطريق.

{{% /alert %}}

## **حل ملفات التبعيات من أرشيف ZIP**

يجعل `create_zip_file_system` أرشيف ZIP يعمل كمخزن التبعيات. هنا ملف `.gltf` على القرص بينما `buffer.bin` الخاص به موضوع داخل `model.zip`:

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.formats import GltfLoadOptions
from aspose.threed.utilities import FileSystem

opt = GltfLoadOptions()
opt.file_system = FileSystem.create_zip_file_system("model.zip")
scene = Scene()
scene.open("model.gltf", opt)
# the buffer was read from the archive, not from disk
print(len(scene.root_node.child_nodes), "entities loaded")
{{< /highlight >}}

## **كشف كل الوصول إلى الملفات**

في بيئات الخوادم، يجب ألا يستطيع تحميل مشهد غير موثوق قراءة مسارات عشوائية. يجعل نظام الملفات الوهمي كل بحث عن تبعية يفشل دون أثر — الحفظ الذي كان سينتج ملفات خارجية يكتب الملف الرئيسي فقط:

{{< highlight "python" >}}
from aspose.threed import Scene, FileFormat
from aspose.threed.entities import Box
from aspose.threed.formats import GltfSaveOptions
from aspose.threed.utilities import FileSystem

save_opt = GltfSaveOptions(FileFormat.GLTF2)
save_opt.file_system = FileSystem.create_dummy_file_system()
scene = Scene(Box().to_mesh())
scene.save("probe.gltf", save_opt)  # buffer.bin is not written anywhere
{{< /highlight >}}
