---
title: "Cargar y guardar escenas 3D con sistemas de archivos personalizados"
type: docs
weight: 60
url: /es/python-net/use-custom-file-systems/
description: "Aspose.3D for Python via .NET resuelve los archivos de dependencia — búferes externos, materiales y texturas — mediante un FileSystem. Rediríjalos a un archivo ZIP, o suprima por completo el acceso a archivos."
---

# **Cargar y guardar escenas 3D con sistemas de archivos personalizados**

Una escena rara vez vive sola: los archivos glTF referencian un `buffer.bin` externo e imágenes de texturas, los archivos FBX pueden transportar vídeos de texturas. Aspose.3D resuelve todos estos **archivos de dependencia mediante un `FileSystem`**, que las opciones de carga y guardado aceptan a través de su propiedad `file_system`. El binding de Python expone estas fábricas:

| Fábrica | Comportamiento |
|---------|-----------|
| `FileSystem.create_local_file_system(dir)` | Lee/escribe archivos reales bajo `dir` (el valor predeterminado) |
| `FileSystem.create_zip_file_system(fileName)` | Acceso de solo lectura a las entradas de un archivo ZIP |
| `FileSystem.create_dummy_file_system()` | Los archivos faltantes se ignoran silenciosamente — no se lee ni escribe nada |

{{% alert color="primary" %}}

El archivo principal de la escena siempre se abre/guarda en la ruta que pasa a `open`/`save` — el `FileSystem` cubre los archivos de **dependencia** que los cargadores y exportadores leen o escriben por el camino.

{{% /alert %}}

## **Resolver archivos de dependencia desde un archivo ZIP**

`create_zip_file_system` hace que un archivo ZIP actúe como almacén de dependencias. Aquí el archivo `.gltf` está en disco mientras su `buffer.bin` se envía dentro de `model.zip`:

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

## **Suprimir todo acceso a archivos**

En entornos de servidor, cargar una escena no confiable no debe permitirle leer rutas arbitrarias. El sistema de archivos ficticio hace que cada búsqueda de dependencia falle de forma inofensiva — un guardado que produciría archivos externos escribe solo el archivo principal:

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
