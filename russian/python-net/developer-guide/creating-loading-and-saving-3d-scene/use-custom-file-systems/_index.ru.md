---
title: "Загрузка и сохранение 3D-сцен с пользовательскими файловыми системами"
type: docs
weight: 60
url: /ru/python-net/use-custom-file-systems/
description: "Aspose.3D for Python via .NET разрешает файлы зависимостей — внешние буферы, материалы и текстуры — через FileSystem. Перенаправьте их в ZIP-архив или полностью подавьте доступ к файлам."
---

# **Загрузка и сохранение 3D-сцен с пользовательскими файловыми системами**

Сцена редко живет одна: glTF-файлы ссылаются на внешний `buffer.bin` и изображения текстур, FBX-файлы могут нести текстурные видео. Aspose.3D разрешает все эти **файлы зависимостей через `FileSystem`**, который параметры загрузки и сохранения принимают через свойство `file_system`. Привязка Python предоставляет эти фабрики:

| Фабрика | Поведение |
|---------|-----------|
| `FileSystem.create_local_file_system(dir)` | Читает/пишет реальные файлы в `dir` (по умолчанию) |
| `FileSystem.create_zip_file_system(fileName)` | Доступ только для чтения к записям ZIP-архива |
| `FileSystem.create_dummy_file_system()` | Отсутствующие файлы молча игнорируются — ничего не читается и не записывается |

{{% alert color="primary" %}}

Сам файл главной сцены всегда открывается/сохраняется по пути, который вы передаете в `open`/`save` — `FileSystem` покрывает **зависимые** файлы, которые загрузчики и экспортеры читают или пишут по ходу дела.

{{% /alert %}}

## **Разрешение файлов зависимостей из ZIP-архива**

`create_zip_file_system` превращает ZIP-архив в хранилище зависимостей. Здесь файл `.gltf` лежит на диске, а его `buffer.bin` упакован внутри `model.zip`:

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

## **Подавление всего файлового доступа**

В серверных средах загрузка недоверенной сцены не должна позволять ей читать произвольные пути. Фиктивная файловая система безвредно проваливает каждую попытку поиска зависимости — сохранение, которое породило бы внешние файлы, записывает только главный файл:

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
