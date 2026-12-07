---
title: 使用自定义文件系统加载和保存 3D 场景
type: docs
weight: 60
url: /zh/net/use-custom-file-systems/
description: "Aspose.3D for .NET 通过 FileSystem 解析依赖文件——外部缓冲区、材质和纹理。可将它们重定向到内存、ZIP 压缩包,或完全不访问。"
---

# **使用自定义文件系统加载和保存 3D 场景**

场景很少孤立存在:glTF 文件引用外部 `buffer.bin` 和纹理图像,FBX 文件可以携带纹理视频。Aspose.3D 通过一个 `FileSystem` 解析所有这些**依赖文件**,加载和保存选项通过其 `FileSystem` 属性接受它。内置工厂有:

| 工厂 | 行为 |
|---------|-----------|
| `FileSystem.CreateLocalFileSystem(dir)` | 读写 `dir` 下的真实文件(默认) |
| `FileSystem.CreateMemoryFileSystem(files)` | 将文件重定向到内存字典 |
| `FileSystem.CreateZipFileSystem(stream, baseDir)` | 对 ZIP 压缩包条目的只读访问 |
| `FileSystem.CreateDummyFileSystem()` | 缺失文件被静默忽略——不读取也不写入任何内容 |

{{% alert color="primary" %}}

主场景文件本身总是在您传给 `Open`/`Save` 的路径处打开/保存——`FileSystem` 覆盖的是加载器和导出器在此过程中读取或写入的**依赖**文件。

{{% /alert %}}

## **在内存中捕获依赖文件**

将 glTF 2.0 场景保存为 `.gltf`(ASCII)形式时,几何缓冲区会写为单独的 `buffer.bin`。使用内存文件系统,该缓冲区会进入您的字典而不是磁盘——非常适合从 Web 应用程序直接提供场景:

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

## **从 ZIP 压缩包解析依赖文件**

`CreateZipFileSystem` 让 ZIP 压缩包充当依赖存储。这里 `.gltf` 文件在磁盘上,而其 `buffer.bin` 打包在 `model.zip` 内:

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

同一机制为 FBX 导出器的 `EmbedTextures` 选项提供支持——通过内存文件系统提供纹理字节,导出器会将它们嵌入 FBX 文件而不是在磁盘上查找:

{{< highlight "csharp" >}}
var memFiles = new Dictionary<string, MemoryStream>();
memFiles["crate.png"] = new MemoryStream(File.ReadAllBytes("crate.png"));

var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.EmbedTextures = true;
opt.FileSystem = FileSystem.CreateMemoryFileSystem(memFiles);
scene.Save("embedded.fbx", opt);
{{< /highlight >}}

## **禁止所有文件访问**

在服务器环境中,加载不受信任的场景不得读取任意路径。`DummyFileSystem` 让每次依赖查找都无害地失败,而静态的 `IOConfig.FileSystemFactory` 允许您全局替换默认文件系统——例如替换为只服务白名单目录的文件系统。

{{< highlight "csharp" >}}
var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.FileSystem = FileSystem.CreateDummyFileSystem();
scene.Save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}
