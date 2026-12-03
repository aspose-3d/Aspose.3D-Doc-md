---
title: Load and Save 3D Scenes with Custom File Systems
type: docs
weight: 60
url: /python-net/use-custom-file-systems/
description: Aspose.3D for Python via .NET resolves dependency files - external buffers, materials and textures - through a FileSystem. Redirect them into a ZIP archive, or suppress file access entirely.
---

# **Load and Save 3D Scenes with Custom File Systems**

A scene rarely lives alone: glTF files reference an external `buffer.bin` and texture images, FBX files can carry texture videos. Aspose.3D resolves all these **dependency files through a `FileSystem`**, which the load and save options accept through their `file_system` property. The Python binding exposes these factories:

| Factory | Behaviour |
|---------|-----------|
| `FileSystem.create_local_file_system(dir)` | Reads/writes real files under `dir` (the default) |
| `FileSystem.create_zip_file_system(fileName)` | Read-only access to the entries of a ZIP archive |
| `FileSystem.create_dummy_file_system()` | Missing files are silently ignored — nothing is read or written |

{{% alert color="primary" %}}

The main scene file itself is always opened/saved at the path you pass to `open`/`save` — the `FileSystem` covers the **dependency** files the loaders and exporters read or write along the way.

{{% /alert %}}

## **Resolve Dependency Files from a ZIP Archive**

`create_zip_file_system` makes a ZIP archive act as the dependency store. Here the `.gltf` file is on disk while its `buffer.bin` is shipped inside `model.zip`:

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

## **Suppress All File Access**

In server environments, loading an untrusted scene must not be able to read arbitrary paths. The dummy file system makes every dependency lookup fail harmlessly — a save that would produce external files writes only the main file:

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
