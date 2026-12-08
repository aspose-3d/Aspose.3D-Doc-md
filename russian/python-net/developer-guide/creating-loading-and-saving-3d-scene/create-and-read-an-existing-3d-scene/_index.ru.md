---
title: Создание и чтение существующей сцены 3D
type: docs
weight: 10
url: /ru/python-net/create-and-read-an-existing-3d-scene/
description: Aspose.3D API поддерживает создание новых 3D сцен с нуля, а затем сохранение в любом поддерживаемом формате файла. Разработчики также могут загрузить существующую сцену 3D для модификации, добавления или обработки.
---
##  **Создайте пустую сцену 3D и сохраните в поддерживаемых форматах файлов 3D**
Aspose.3D API поддерживает создание новых 3D сцен с нуля, а затем сохранение в любом поддерживаемом формате файла. Разработчики также могут загрузить существующую сцену 3D для модификации, добавления или обработки.
###  **Создание документа сцены 3D**
Пожалуйста, выполните следующие действия, чтобы создать документ сцены 3D, используя API Aspose.3D:

1. Создайте экземпляр класса [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene), представляющий документ сцены 3D.
1. Сгенерируйте документ сцены 3D, вызвав метод [`Save`](https://reference.aspose.com/3d/net/aspose.threed/scene/methods/save) объекта класса Scene.
####  **Создание документа сцены 3D: Примеры программирования**


{{< highlight "python" >}}
import aspose.threed as a3d
# For complete examples and data files, please go to https://github.com/aspose-3d/Aspose.3D-for-.NET
# The path to the documents directory.
# Create an object of the Scene class
scene = a3d.Scene()
# Save 3D scene document
scene.save("document.fbx", a3d.FileFormat.FBX7500ASCII)
{{< /highlight >}}
##  **Чтение сцены 3D**
Используя Aspose.3D API, разработчики могут загрузить все поддерживаемые документы 3D. Доступные конструкторы**Сцена**Класс позволяет это сделать, и они принимают действительную строку пути к файлу. Поддерживаемые читаемые форматы файлов являются следующими:

1. FBX 7,7 (ASCII, двоичный)
1. FBX 7,6 (ASCII, двоичный)
1. FBX 7,5 (ASCII, двоичный)
1. FBX 7,4 (ASCII, двоичный)
1. FBX 7,3 (ASCII, двоичный)
1. FBX 7,2 (ASCII, двоичный)
1. STL (ASCII, двоичный)
1. WavefrontOBJ
1. Discreet3DS
1. Universal3D
1. Collada
1. glTF
1. DXF
1. PLY (ASCII, двоичный)
1. X (ASCII, двоичный)
1. XYZ
1. Draco
1. 3MF
1. RVM (Текстовый, двоичный)
1. ASE
1. USDZ
1. USD

Конструкторы класса `Scene` внутренне определяют формат документа 3D.
###  **Чтение сцены 3D: Примеры программирования**
{{< highlight "python" >}}
import aspose.threed as a3d
# For complete examples and data files, please go to https://github.com/aspose-3d/Aspose.3D-for-.NET
# The path to the documents directory.

# Initialize a Scene class object
scene = a3d.Scene()
# Load an existing 3D document
scene.open("document.fbx")
{{< /highlight >}}
