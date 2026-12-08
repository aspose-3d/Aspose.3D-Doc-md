---
title: "تحميل وحفظ مشاهد ثلاثية الأبعاد بأنظمة ملفات مخصصة"
type: docs
weight: 60
url: /ar/java/use-custom-file-systems/
description: "يحل Aspose.3D for Java ملفات التبعيات — المخازن الخارجية والمواد والأنسجة — عبر FileSystem. أعد توجيهها إلى الذاكرة أو أرشيف ZIP أو إلى لا مكان."
---

# **تحميل وحفظ مشاهد ثلاثية الأبعاد بأنظمة ملفات مخصصة**

نادرًا ما يعيش المشهد وحده: ملفات glTF تشير إلى `buffer.bin` خارجي وصور أنسجة، وملفات FBX قد تحمل فيديوهات أنسجة. يحل Aspose.3D كل هذه **ملفات التبعيات عبر `FileSystem`**، الذي تقبله خيارات التحميل والحفظ عبر خاصية `fileSystem`. المصانع المدمجة هي:

| المصنع | السلوك |
|---------|-----------|
| `FileSystem.createLocalFileSystem(dir)` | يقرأ/يكتب ملفات حقيقية تحت `dir` (الافتراضي) |
| `FileSystem.createMemoryFileSystem()` | يعيد توجيه الملفات إلى الذاكرة |
| `FileSystem.createMemoryFileSystem(files)` | نفس الشيء، مهيأ مسبقًا بخريطة محتويات `MemoryStream` |
| `FileSystem.createZipFileSystem(fileName)` | وصول للقراءة فقط إلى إدخالات أرشيف ZIP |
| `FileSystem.createDummyFileSystem()` | الملفات المفقودة تُتجاهل بصمت — لا يُقرأ أو يُكتب أي شيء |

{{% alert color="primary" %}}

ملف المشهد الرئيسي نفسه يُفتح/يُحفظ دائمًا في المسار الذي تمرره إلى `open`/`save` — يغطي `FileSystem` **ملفات التبعيات** التي يقرأها أو يكتبها المحمّلون والمصدِّرون في الطريق.

{{% /alert %}}

## **حل ملفات التبعيات من أرشيف ZIP**

يجعل `createZipFileSystem` أرشيف ZIP يعمل كمخزن التبعيات. هنا ملف `.gltf` على القرص بينما `buffer.bin` الخاص به موضوع داخل `model.zip`:

{{< highlight "java" >}}
GltfLoadOptions loadOpt = new GltfLoadOptions();
loadOpt.setFileSystem(FileSystem.createZipFileSystem("model.zip"));
Scene scene = new Scene();
scene.open("model.gltf", loadOpt);
// the buffer was read from the archive, not from disk
System.out.println(scene.getRootNode().getChildNodes().size() + " entities loaded");
{{< /highlight >}}

تخدم الآلية نفسها خيار `EmbedTextures` الخاص بمصدِّر FBX — مرر بايتات النسيج عبر نظام ملفات في الذاكرة مهيأ مسبقًا، وسيُضمِّنها المصدِّر في ملف FBX بدلًا من البحث عنها على القرص:

{{< highlight "java" >}}
byte[] pngBytes = Files.readAllBytes(Paths.get("crate.png"));
HashMap<String, MemoryStream> memFiles = new HashMap<>();
memFiles.put("crate.png", new MemoryStream(pngBytes));

FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setEmbedTextures(true);
opt.setFileSystem(FileSystem.createMemoryFileSystem(memFiles));
scene.save("embedded.fbx", opt);
{{< /highlight >}}

## **كشف كل الوصول إلى الملفات**

في بيئات الخوادم، يجب ألا يستطيع تحميل مشهد غير موثوق قراءة مسارات عشوائية. يجعل `DummyFileSystem` كل بحث عن تبعية يفشل دون أثر:

{{< highlight "java" >}}
FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setFileSystem(FileSystem.createDummyFileSystem());
scene.save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}

تتيحك الطريقة الساكنة `IOConfig.setFileSystemFactory` استبدال نظام الملفات الافتراضي عالميًا — مثلًا بنظام يخدم دليلًا مدرجًا في قائمة السماح فقط.
