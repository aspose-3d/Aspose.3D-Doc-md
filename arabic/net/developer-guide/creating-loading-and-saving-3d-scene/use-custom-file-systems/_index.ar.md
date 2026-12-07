---
title: تحميل مشاهد ثلاثية الأبعاد وحفظها بأنظمة ملفات مخصصة
type: docs
weight: 60
url: /ar/net/use-custom-file-systems/
description: "Aspose.3D for .NET يفي بملفات التبعيات — المخازن الخارجية والمواد والنسيج — عبر FileSystem. أعد توجيهها إلى الذاكرة أو أرشيف ZIP أو إلى لا شيء."
---

# **تحميل مشاهد ثلاثية الأبعاد وحفظها بأنظمة ملفات مخصصة**

نادراً ما يعيش المشهد وحده: ملفات glTF تشير إلى `buffer.bin` خارجي وصور نسيج، وملفات FBX قد تحمل فيديو نسيج. يفي Aspose.3D بكل هذه **ملفات التبعيات عبر `FileSystem`**، which تقبلها خيارات التحميل والحفظ عبر خاصية `FileSystem`. المصانع المدمجة هي:

| المصنع | السلوك |
|---------|-----------|
| `FileSystem.CreateLocalFileSystem(dir)` | يقرأ/يكتب ملفات حقيقية تحت `dir` (الافتراضي) |
| `FileSystem.CreateMemoryFileSystem(files)` | يعيد توجيه الملفات إلى قاموس في الذاكرة |
| `FileSystem.CreateZipFileSystem(stream, baseDir)` | وصول للقراءة فقط إلى إدخالات أرشيف ZIP |
| `FileSystem.CreateDummyFileSystem()` | الملفات المفقودة تُتجاهل بصمت — لا يُقرأ أو يُكتب شيء |

{{% alert color="primary" %}}

ملف المشهد الرئيسي نفسه يُفتح/يُحفظ دائماً في المسار الذي تمرره إلى `Open`/`Save` — `FileSystem` يغطي **ملفات التبعيات** التي يقرأها أو يكتبها المحمِّلون والمصدِّرون في هذه العملية.

{{% /alert %}}

## **التقاط ملفات التبعيات في الذاكرة**

حفظ مشهد glTF 2.0 بصيغة `.gltf` (ASCII) يكتب مخزن الهندسة كملف `buffer.bin` منفصل. مع نظام ملفات في الذاكرة يهبط المخزن في قاموسك بدلاً من القرص — مفيد لتقديم المشاهد مباشرة من تطبيق ويب:

{{< highlight "csharp" >}}
var scene = new Scene();
scene.RootNode.CreateChildNode("box", new Box());

var memFiles = new Dictionary<string, MemoryStream>();
var saveOpt = new GltfSaveOptions(FileFormat.GLTF2);
saveOpt.FileSystem = FileSystem.CreateMemoryFileSystem(memFiles);
scene.Save("model.gltf", saveOpt);

// model.gltf was written to disk, buffer.bin was captured in memory
foreach (var kv in memFiles)
    Console.WriteLine("{0}: {1} bytes", kv.Key, kv.Value.Length); // buffer.bin
{{< /highlight >}}

## **في ملفات التبعيات من أرشيف ZIP**

يجعل `CreateZipFileSystem` أرشيف ZIP مخزن تبعيات. هنا الملف `.gltf` على القرص بينما `buffer.bin` الخاص به معبأ داخل `model.zip`:

{{< highlight "csharp" >}}
var loadOpt = new GltfLoadOptions();
using (var zip = File.OpenRead("model.zip"))
{
    loadOpt.FileSystem = FileSystem.CreateZipFileSystem(zip, "");
    var scene = new Scene();
    scene.Open("model.gltf", loadOpt);
    // the buffer was read from the archive, not from disk
}
{{< /highlight >}}

الآلية نفسها تغذي خيار `EmbedTextures` لمصدِّر FBX — زوّد بايتات النسيج عبر نظام ملفات في الذاكرة وسيدمِّر المصدِّرها في ملف FBX بدلاً من البحث عنها على القرص:

{{< highlight "csharp" >}}
var memFiles = new Dictionary<string, MemoryStream>();
memFiles["crate.png"] = new MemoryStream(File.ReadAllBytes("crate.png"));

var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.EmbedTextures = true;
opt.FileSystem = FileSystem.CreateMemoryFileSystem(memFiles);
scene.Save("embedded.fbx", opt);
{{< /highlight >}}

## **منع كل وصول إلى الملفات**

في بيئات الخوادم، لا يجب أن يقرأ تحميل مشهد غير موثوق مسارات عشوائية. `DummyFileSystem` يجعل كل بحث عن تبعيات يفشل بلا أذى، بينما `IOConfig.FileSystemFactory` الثابت يتيح استبدال نظام الملفات الافتراضي عالمياً — مثلاً بواحد يخدم فقط دليلاً من القائمة المسموحة.

{{< highlight "csharp" >}}
var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.FileSystem = FileSystem.CreateDummyFileSystem();
scene.Save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}
