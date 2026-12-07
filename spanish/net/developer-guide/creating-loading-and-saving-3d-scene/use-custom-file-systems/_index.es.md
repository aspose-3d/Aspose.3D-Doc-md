---
title: Cargar y guardar escenas 3D con sistemas de archivos personalizados
type: docs
weight: 60
url: /es/net/use-custom-file-systems/
description: "Aspose.3D for .NET resuelve los archivos de dependencia — búferes externos, materiales y texturas — a través de un FileSystem. Rediríjalos a memoria, a un archivo ZIP o a ninguna parte."
---

# **Cargar y guardar escenas 3D con sistemas de archivos personalizados**

Una escena rara vez vive sola: los archivos glTF referencian un `buffer.bin` externo e imágenes de textura, los archivos FBX pueden llevar videos de textura. Aspose.3D resuelve todos estos **archivos de dependencia a través de un `FileSystem`**, que las opciones de carga y guardado aceptan mediante su propiedad `FileSystem`. Las fábricas integradas:

| Fábrica | Comportamiento |
|---------|-----------|
| `FileSystem.CreateLocalFileSystem(dir)` | Lee/escribe archivos reales bajo `dir` (por defecto) |
| `FileSystem.CreateMemoryFileSystem(files)` | Redirige los archivos a un diccionario en memoria |
| `FileSystem.CreateZipFileSystem(stream, baseDir)` | Acceso de solo lectura a las entradas de un archivo ZIP |
| `FileSystem.CreateDummyFileSystem()` | Los archivos faltantes se ignoran silenciosamente — no se lee ni escribe nada |

{{% alert color="primary" %}}

El propio archivo de la escena siempre se abre/guarda en la ruta que pasa a `Open`/`Save` — el `FileSystem` cubre los **archivos de dependencia** que los cargadores y exportadores leen o escriben por el camino.

{{% /alert %}}

## **Capturar archivos de dependencia en memoria**

Guardar una escena glTF 2.0 en forma `.gltf` (ASCII) escribe el búfer de geometría como un `buffer.bin` separado. Con un sistema de archivos en memoria el búfer aterriza en su diccionario en lugar del disco — útil para servir escenas directamente desde una aplicación web:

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

## **Resolver archivos de dependencia desde un archivo ZIP**

`CreateZipFileSystem` convierte un archivo ZIP en el almacén de dependencias. Aquí el archivo `.gltf` está en el disco mientras su `buffer.bin` va empaquetado dentro de `model.zip`:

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

El mismo mecanismo alimenta la opción `EmbedTextures` del exportador FBX — proporcione los bytes de la textura mediante un sistema de archivos en memoria y el exportador los incrusta en el archivo FBX en lugar de buscarlos en el disco:

{{< highlight "csharp" >}}
var memFiles = new Dictionary<string, MemoryStream>();
memFiles["crate.png"] = new MemoryStream(File.ReadAllBytes("crate.png"));

var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.EmbedTextures = true;
opt.FileSystem = FileSystem.CreateMemoryFileSystem(memFiles);
scene.Save("embedded.fbx", opt);
{{< /highlight >}}

## **Suprimir todo acceso a archivos**

En entornos de servidor, cargar una escena no confiable no debe leer rutas arbitrarias. El `DummyFileSystem` hace que cada búsqueda de dependencia falle sin dañino, y el `IOConfig.FileSystemFactory` estático permite reemplazar globalmente el sistema de archivos predeterminado — por ejemplo por uno que solo sirva un directorio en lista blanca.

{{< highlight "csharp" >}}
var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.FileSystem = FileSystem.CreateDummyFileSystem();
scene.Save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}
