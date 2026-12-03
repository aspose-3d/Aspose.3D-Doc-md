---
title: Load and Save 3D Scenes with Custom File Systems
type: docs
weight: 60
url: /java/use-custom-file-systems/
description: Aspose.3D for Java resolves dependency files - external buffers, materials and textures - through a FileSystem. Redirect them into memory, a ZIP archive, or nowhere at all.
---

# **Load and Save 3D Scenes with Custom File Systems**

A scene rarely lives alone: glTF files reference an external `buffer.bin` and texture images, FBX files can carry texture videos. Aspose.3D resolves all these **dependency files through a `FileSystem`**, which the load and save options accept through their `fileSystem` property. The built-in factories are:

| Factory | Behaviour |
|---------|-----------|
| `FileSystem.createLocalFileSystem(dir)` | Reads/writes real files under `dir` (the default) |
| `FileSystem.createMemoryFileSystem()` | Redirects files into memory |
| `FileSystem.createMemoryFileSystem(files)` | Same, pre-seeded with a map of `MemoryStream` contents |
| `FileSystem.createZipFileSystem(fileName)` | Read-only access to the entries of a ZIP archive |
| `FileSystem.createDummyFileSystem()` | Missing files are silently ignored — nothing is read or written |

{{% alert color="primary" %}}

The main scene file itself is always opened/saved at the path you pass to `open`/`save` — the `FileSystem` covers the **dependency** files the loaders and exporters read or write along the way.

{{% /alert %}}

## **Resolve Dependency Files from a ZIP Archive**

`createZipFileSystem` makes a ZIP archive act as the dependency store. Here the `.gltf` file is on disk while its `buffer.bin` is shipped inside `model.zip`:

{{< highlight "java" >}}
GltfLoadOptions loadOpt = new GltfLoadOptions();
loadOpt.setFileSystem(FileSystem.createZipFileSystem("model.zip"));
Scene scene = new Scene();
scene.open("model.gltf", loadOpt);
// the buffer was read from the archive, not from disk
System.out.println(scene.getRootNode().getChildNodes().size() + " entities loaded");
{{< /highlight >}}

The same mechanism feeds the FBX exporter's `EmbedTextures` option — provide the texture bytes through a pre-seeded memory file system and the exporter embeds them into the FBX file instead of looking for them on disk:

{{< highlight "java" >}}
byte[] pngBytes = Files.readAllBytes(Paths.get("crate.png"));
HashMap<String, MemoryStream> memFiles = new HashMap<>();
memFiles.put("crate.png", new MemoryStream(pngBytes));

FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setEmbedTextures(true);
opt.setFileSystem(FileSystem.createMemoryFileSystem(memFiles));
scene.save("embedded.fbx", opt);
{{< /highlight >}}

## **Suppress All File Access**

In server environments, loading an untrusted scene must not be able to read arbitrary paths. The `DummyFileSystem` makes every dependency lookup fail harmlessly:

{{< highlight "java" >}}
FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setFileSystem(FileSystem.createDummyFileSystem());
scene.save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}

The static `IOConfig.setFileSystemFactory` lets you swap the default file system globally — for example for one that only serves a whitelisted directory.
