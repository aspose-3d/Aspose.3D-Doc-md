---
title: 使用自定义文件系统加载和保存 3D 场景
type: docs
weight: 60
url: /zh/java/use-custom-file-systems/
description: "Aspose.3D for Java 通过 FileSystem 解析依赖文件——外部缓冲区、材质和纹理。可将它们重定向到内存、ZIP 归档,或完全忽略。"
---

# **使用自定义文件系统加载和保存 3D 场景**

场景很少独立存在:glTF 文件引用外部 `buffer.bin` 和纹理图像,FBX 文件可以携带纹理视频。Aspose.3D 通过 **`FileSystem` 解析所有这些依赖文件**,加载和保存选项通过其 `fileSystem` 属性接受它。内置工厂有:

| 工厂 | 行为 |
|---------|-----------|
| `FileSystem.createLocalFileSystem(dir)` | 读写 `dir` 下的真实文件(默认) |
| `FileSystem.createMemoryFileSystem()` | 将文件重定向到内存 |
| `FileSystem.createMemoryFileSystem(files)` | 同上,预先注入一个 `MemoryStream` 内容映射 |
| `FileSystem.createZipFileSystem(fileName)` | 对 ZIP 归档条目的只读访问 |
| `FileSystem.createDummyFileSystem()` | 缺失的文件被静默忽略——不读取也不写入任何内容 |

{{% alert color="primary" %}}

主场景文件本身始终以您传给 `open`/`save` 的路径打开/保存——`FileSystem` 覆盖的是加载器和导出器在此过程中读写的**依赖**文件。

{{% /alert %}}

## **从 ZIP 归档解析依赖文件**

`createZipFileSystem` 让 ZIP 归档充当依赖文件的存储库。这里 `.gltf` 文件在磁盘上,而它的 `buffer.bin` 打包在 `model.zip` 内:

{{< highlight "java" >}}
GltfLoadOptions loadOpt = new GltfLoadOptions();
loadOpt.setFileSystem(FileSystem.createZipFileSystem("model.zip"));
Scene scene = new Scene();
scene.open("model.gltf", loadOpt);
// the buffer was read from the archive, not from disk
System.out.println(scene.getRootNode().getChildNodes().size() + " entities loaded");
{{< /highlight >}}

同样的机制也服务于 FBX 导出器的 `EmbedTextures` 选项——通过预注入的内存文件系统提供纹理字节,导出器就会把它们嵌入 FBX 文件,而不是到磁盘上寻找:

{{< highlight "java" >}}
byte[] pngBytes = Files.readAllBytes(Paths.get("crate.png"));
HashMap<String, MemoryStream> memFiles = new HashMap<>();
memFiles.put("crate.png", new MemoryStream(pngBytes));

FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setEmbedTextures(true);
opt.setFileSystem(FileSystem.createMemoryFileSystem(memFiles));
scene.save("embedded.fbx", opt);
{{< /highlight >}}

## **抑制所有文件访问**

在服务器环境中,加载不受信任的场景时不能允许它读取任意路径。`DummyFileSystem` 让每次依赖文件查找都无害地失败:

{{< highlight "java" >}}
FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setFileSystem(FileSystem.createDummyFileSystem());
scene.save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}

静态方法 `IOConfig.setFileSystemFactory` 允许全局替换默认文件系统——例如换成只服务于白名单目录的文件系统。
