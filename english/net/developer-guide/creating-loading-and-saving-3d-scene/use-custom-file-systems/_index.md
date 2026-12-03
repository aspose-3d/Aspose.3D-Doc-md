---
title: Load and Save 3D Scenes with Custom File Systems
type: docs
weight: 60
url: /net/use-custom-file-systems/
description: Aspose.3D for .NET resolves dependency files - external buffers, materials and textures - through a FileSystem. Redirect them into memory, a ZIP archive, or nowhere at all.
---

# **Load and Save 3D Scenes with Custom File Systems**

A scene rarely lives alone: glTF files reference an external `.bin` buffer and texture images, FBX files can carry texture videos, OBJ files reference `.mtl` libraries. Aspose.3D resolves all these **dependency files through a `FileSystem`**, which the load and save options accept through their `FileSystem` property. The built-in factories are:

| Factory | Behaviour |
|---------|-----------|
| `FileSystem.CreateLocalFileSystem(dir)` | Reads/writes real files under `dir` (the default) |
| `FileSystem.CreateMemoryFileSystem(files)` | Redirects files into an in-memory dictionary |
| `FileSystem.CreateZipFileSystem(stream, baseDir)` | Read-only access to the entries of a ZIP archive |
| `FileSystem.CreateDummyFileSystem()` | Missing files are silently ignored — nothing is read or written |

{{% alert color="primary" %}}

The main scene file itself is always opened/saved at the path you pass to `Open`/`Save` — the `FileSystem` covers the **dependency** files the loaders and exporters read or write along the way.

{{% /alert %}}

## **Capture Dependency Files in Memory**

Saving a glTF 2.0 scene in `.gltf` (ASCII) form writes the geometry buffer as a separate `buffer.bin`. With a memory file system the buffer lands in your dictionary instead of on disk — useful for serving scenes straight from a web application:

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

## **Resolve Dependency Files from a ZIP Archive**

`CreateZipFileSystem` makes a ZIP archive act as the dependency store. Here the `.gltf` file is on disk while its `buffer.bin` is shipped inside `model.zip`:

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

The same mechanism feeds the FBX exporter's `EmbedTextures` option — provide the texture bytes through a memory file system and the exporter embeds them into the FBX file instead of looking for them on disk:

{{< highlight "csharp" >}}
var memFiles = new Dictionary<string, MemoryStream>();
memFiles["crate.png"] = new MemoryStream(File.ReadAllBytes("crate.png"));

var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.EmbedTextures = true;
opt.FileSystem = FileSystem.CreateMemoryFileSystem(memFiles);
scene.Save("embedded.fbx", opt);
{{< /highlight >}}

## **Suppress All File Access**

In server environments, loading an untrusted scene must not be able to read arbitrary paths. The `DummyFileSystem` makes every dependency lookup fail harmlessly, and the static `IOConfig.FileSystemFactory` lets you swap the default file system globally — for example for one that only serves a whitelisted directory.

{{< highlight "csharp" >}}
var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.FileSystem = FileSystem.CreateDummyFileSystem();
scene.Save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}
