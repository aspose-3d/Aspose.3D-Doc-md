---
title: Сохранить сетки 3D в пользовательском двоичном формате
type: docs
weight: 20
url: /ru/python-net/save-3d-meshes-in-custom-binary-format/
description: Используя Aspose.3D for Python via .NET API, разработчики могут открыть любой поддерживаемый файл 3D, а затем записать сетки в пользовательский двоичный файл.
---
{{% alert color="warning" %}}

**Ограничение Python-wheel:** бинарная сериализация узлов, используемая этой функцией (`Node.accept`), не предоставляется в Python-wheel, поэтому приведенные ниже фрагменты сейчас нельзя запустить из Python — для этого рабочего процесса см. документацию .NET/Java.

{{% /alert %}}

{{% alert color="primary" %}}

Используя [Aspose.3D for Python via .NET API](https://products.aspose.com/3d/python-net/), разработчики могут открыть любой поддерживаемый 3D файл, а затем записать сетки в двоичный файл.

{{% /alert %}}
##  **Загрузите файл 3D и запишите сетки в пользовательском двоичный формате Пример программирования**
Метод `accept`, представленный членом `root_node` в классе [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene), позволяет посещать каждый подузел. Фрагмент кода ниже позволяет конвертировать только сетки.

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Box
from aspose.threed.utilities import Vector3

#  For complete examples and data files, please go to https:# github.com/aspose-3d/Aspose.3D-for-.NET
#  Load a 3D file into Aspose.3D
scene = Scene.from_file("document.fbx")
box = scene.root_node.create_child_node("box", Box())
box.transform.scaling = Vector3(12.0, 12.0, 12.0)
box.transform.translation = Vector3(10.0, 0.0, 0.0)
#  Serialize the node into binary file
with open("out" + "customData", "wb") as output:
    scene.root_node.accept(output, "3d")
{{< /highlight >}}
