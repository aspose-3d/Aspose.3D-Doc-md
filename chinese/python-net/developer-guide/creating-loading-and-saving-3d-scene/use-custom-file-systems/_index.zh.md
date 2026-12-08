---
title: 使用自定义文件系统加载和保存 3D 场景
type: docs
weight: 60
url: /zh/python-net/use-custom-file-systems/
description: "Aspose.3D for Python via .NET 通过 FileSystem 解析依赖文件——外部缓冲区、材质和纹理。可将它们重定向到 ZIP 归档,或完全抑制文件访问。"
---

# **使用自定义文件系统加载和保存 3D 场景**

场景很少独立存在:glTF 文件引用外部 `buffer.bin` 和纹理图像,FBX 文件可以携带纹理视频。Aspose.3D 通过 **`FileSystem` 解析所有这些依赖文件**,加载和保存选项通过其 `file_system` 属性接受它。Python 绑定暴露了这些工厂:

| 工厂 | 行为 |
|---------|-----------|
| `FileSystem.create_local_file_system(dir)` | 读写 `dir` 下的真实文件(默认) |
| `FileSystem.create_zip_file_system(fileName)` | 对 ZIP 归档条目的只读访问 |
| `FileSystem.create_dummy_file_system()` | 缺失的文件被静默忽略——不读取也不写入任何内容 |

{{% alert color="primary" %}}

主场景文件本身始终以您传给 `open`/`save` 的路径打开/保存——`FileSystem` 覆盖的是加载器和导出器在此过程中读写的**依赖**文件。

{{% /alert %}}

## **从 ZIP 归档解析依赖文件**

`create_zip_file_system` 让 ZIP 归档充当依赖文件的存储库。这里 `.gltf` 文件在磁盘上,而它的 `buffer.bin` 打包在 `model.zip` 内:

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

## **抑制所有文件访问**

在服务器环境中,加载不受信任的场景时不能允许它读取任意路径。dummy 文件系统让每次依赖文件查找都无害地失败——本会生成外部文件的保存只写出主文件:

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
