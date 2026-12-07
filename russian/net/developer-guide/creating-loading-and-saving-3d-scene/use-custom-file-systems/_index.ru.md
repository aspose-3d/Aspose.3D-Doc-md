---
title: Загрузка и сохранение 3D-сцен с пользовательскими файловыми системами
type: docs
weight: 60
url: /ru/net/use-custom-file-systems/
description: "Aspose.3D for .NET разрешает файлы зависимостей — внешние буферы, материалы и текстуры — через FileSystem. Перенаправьте их в память, ZIP-архив или никуда."
---

# **Загрузка и сохранение 3D-сцен с пользовательскими файловыми системами**

Сцена редко существует одна: glTF-файлы ссылаются на внешний `buffer.bin` и изображения текстур, FBX-файлы могут нести текстурные видео. Aspose.3D разрешает все эти **файлы зависимостей через `FileSystem`**, который параметры загрузки и сохранения принимают через свойство `FileSystem`. Встроенные фабрики:

| Фабрика | Поведение |
|---------|-----------|
| `FileSystem.CreateLocalFileSystem(dir)` | Читает/пишет реальные файлы в `dir` (по умолчанию) |
| `FileSystem.CreateMemoryFileSystem(files)` | Перенаправляет файлы в словарь в памяти |
| `FileSystem.CreateZipFileSystem(stream, baseDir)` | Доступ только для чтения к записям ZIP-архива |
| `FileSystem.CreateDummyFileSystem()` | Отсутствующие файлы молча игнорируются — ничего не читается и не пишется |

{{% alert color="primary" %}}

Сам файл сцены всегда открывается/сохраняется по пути, переданному в `Open`/`Save` — `FileSystem` охватывает **файлы зависимостей**, которые загрузчики и экспортёры читают или пишут по ходу.

{{% /alert %}}

## **Захват файлов зависимостей в памяти**

Сохранение сцены glTF 2.0 в форме `.gltf` (ASCII) записывает геометрический буфер как отдельный `buffer.bin`. С файловой системой в памяти буфер попадает в ваш словарь вместо диска — удобно для раздачи сцен прямо из веб-приложения:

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

## **Разрешение файлов зависимостей из ZIP-архива**

`CreateZipFileSystem` превращает ZIP-архив в хранилище зависимостей. Здесь файл `.gltf` лежит на диске, а его `buffer.bin` упакован в `model.zip`:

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

Тот же механизм питает опцию `EmbedTextures` экспортёра FBX — передайте байты текстуры через файловую систему в памяти, и экспортёр встроит их в FBX-файл вместо поиска на диске:

{{< highlight "csharp" >}}
var memFiles = new Dictionary<string, MemoryStream>();
memFiles["crate.png"] = new MemoryStream(File.ReadAllBytes("crate.png"));

var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.EmbedTextures = true;
opt.FileSystem = FileSystem.CreateMemoryFileSystem(memFiles);
scene.Save("embedded.fbx", opt);
{{< /highlight >}}

## **Полный запрет доступа к файлам**

В серверных средах загрузка недоверенной сцены не должна читать произвольные пути. `DummyFileSystem` заставляет каждый поиск зависимостей безвредно завершаться, а статический `IOConfig.FileSystemFactory` позволяет глобально заменить файловую систему по умолчанию — например, на ту, что обслуживает только каталог из белого списка.

{{< highlight "csharp" >}}
var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.FileSystem = FileSystem.CreateDummyFileSystem();
scene.Save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}
