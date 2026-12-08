---
title: "Загрузка и сохранение 3D-сцен с пользовательскими файловыми системами"
type: docs
weight: 60
url: /ru/java/use-custom-file-systems/
description: "Aspose.3D for Java разрешает файлы зависимостей — внешние буферы, материалы и текстуры — через FileSystem. Перенаправьте их в память, ZIP-архив или никуда."
---

# **Загрузка и сохранение 3D-сцен с пользовательскими файловыми системами**

Сцена редко живет одна: glTF-файлы ссылаются на внешний `buffer.bin` и изображения текстур, FBX-файлы могут нести текстурные видео. Aspose.3D разрешает все эти **файлы зависимостей через `FileSystem`**, который параметры загрузки и сохранения принимают через свойство `fileSystem`. Встроенные фабрики:

| Фабрика | Поведение |
|---------|-----------|
| `FileSystem.createLocalFileSystem(dir)` | Читает/пишет реальные файлы в `dir` (по умолчанию) |
| `FileSystem.createMemoryFileSystem()` | Перенаправляет файлы в память |
| `FileSystem.createMemoryFileSystem(files)` | То же, предварительно заполненное отображением содержимого `MemoryStream` |
| `FileSystem.createZipFileSystem(fileName)` | Доступ только для чтения к записям ZIP-архива |
| `FileSystem.createDummyFileSystem()` | Отсутствующие файлы молча игнорируются — ничего не читается и не записывается |

{{% alert color="primary" %}}

Сам файл главной сцены всегда открывается/сохраняется по пути, который вы передаете в `open`/`save` — `FileSystem` покрывает **зависимые** файлы, которые загрузчики и экспортеры читают или пишут по ходу дела.

{{% /alert %}}

## **Разрешение файлов зависимостей из ZIP-архива**

`createZipFileSystem` превращает ZIP-архив в хранилище зависимостей. Здесь файл `.gltf` лежит на диске, а его `buffer.bin` упакован внутри `model.zip`:

{{< highlight "java" >}}
GltfLoadOptions loadOpt = new GltfLoadOptions();
loadOpt.setFileSystem(FileSystem.createZipFileSystem("model.zip"));
Scene scene = new Scene();
scene.open("model.gltf", loadOpt);
// the buffer was read from the archive, not from disk
System.out.println(scene.getRootNode().getChildNodes().size() + " entities loaded");
{{< /highlight >}}

Тот же механизм питает опцию `EmbedTextures` экспортера FBX — передайте байты текстуры через предварительно заполненную файловую систему в памяти, и экспортер встроит их в FBX-файл вместо поиска на диске:

{{< highlight "java" >}}
byte[] pngBytes = Files.readAllBytes(Paths.get("crate.png"));
HashMap<String, MemoryStream> memFiles = new HashMap<>();
memFiles.put("crate.png", new MemoryStream(pngBytes));

FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setEmbedTextures(true);
opt.setFileSystem(FileSystem.createMemoryFileSystem(memFiles));
scene.save("embedded.fbx", opt);
{{< /highlight >}}

## **Подавление всего файлового доступа**

В серверных средах загрузка недоверенной сцены не должна позволять ей читать произвольные пути. `DummyFileSystem` безвредно проваливает каждую попытку поиска зависимости:

{{< highlight "java" >}}
FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setFileSystem(FileSystem.createDummyFileSystem());
scene.save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}

Статический `IOConfig.setFileSystemFactory` позволяет глобально заменить файловую систему по умолчанию — например, на ту, что обслуживает только каталог из белого списка.
