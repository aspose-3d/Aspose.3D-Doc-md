---
title: "Cargar y guardar escenas 3D con sistemas de archivos personalizados"
type: docs
weight: 60
url: /es/java/use-custom-file-systems/
description: "Aspose.3D for Java resuelve los archivos de dependencia — búferes externos, materiales y texturas — mediante un FileSystem. Rediríjalos a memoria, a un archivo ZIP o a ninguna parte."
---

# **Cargar y guardar escenas 3D con sistemas de archivos personalizados**

Una escena rara vez vive sola: los archivos glTF referencian un `buffer.bin` externo e imágenes de texturas, los archivos FBX pueden transportar vídeos de texturas. Aspose.3D resuelve todos estos **archivos de dependencia mediante un `FileSystem`**, que las opciones de carga y guardado aceptan a través de su propiedad `fileSystem`. Las fábricas integradas son:

| Fábrica | Comportamiento |
|---------|-----------|
| `FileSystem.createLocalFileSystem(dir)` | Lee/escribe archivos reales bajo `dir` (el valor predeterminado) |
| `FileSystem.createMemoryFileSystem()` | Redirige los archivos a memoria |
| `FileSystem.createMemoryFileSystem(files)` | Igual, pre-sembrado con un mapa de contenidos `MemoryStream` |
| `FileSystem.createZipFileSystem(fileName)` | Acceso de solo lectura a las entradas de un archivo ZIP |
| `FileSystem.createDummyFileSystem()` | Los archivos faltantes se ignoran silenciosamente — no se lee ni escribe nada |

{{% alert color="primary" %}}

El archivo principal de la escena siempre se abre/guarda en la ruta que pasa a `open`/`save` — el `FileSystem` cubre los archivos de **dependencia** que los cargadores y exportadores leen o escriben por el camino.

{{% /alert %}}

## **Resolver archivos de dependencia desde un archivo ZIP**

`createZipFileSystem` hace que un archivo ZIP actúe como almacén de dependencias. Aquí el archivo `.gltf` está en disco mientras su `buffer.bin` se envía dentro de `model.zip`:

{{< highlight "java" >}}
GltfLoadOptions loadOpt = new GltfLoadOptions();
loadOpt.setFileSystem(FileSystem.createZipFileSystem("model.zip"));
Scene scene = new Scene();
scene.open("model.gltf", loadOpt);
// the buffer was read from the archive, not from disk
System.out.println(scene.getRootNode().getChildNodes().size() + " entities loaded");
{{< /highlight >}}

El mismo mecanismo alimenta la opción `EmbedTextures` del exportador FBX — proporcione los bytes de la textura mediante un sistema de archivos en memoria pre-sembrado y el exportador los incrusta en el archivo FBX en lugar de buscarlos en disco:

{{< highlight "java" >}}
byte[] pngBytes = Files.readAllBytes(Paths.get("crate.png"));
HashMap<String, MemoryStream> memFiles = new HashMap<>();
memFiles.put("crate.png", new MemoryStream(pngBytes));

FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setEmbedTextures(true);
opt.setFileSystem(FileSystem.createMemoryFileSystem(memFiles));
scene.save("embedded.fbx", opt);
{{< /highlight >}}

## **Suprimir todo acceso a archivos**

En entornos de servidor, cargar una escena no confiable no debe permitirle leer rutas arbitrarias. El `DummyFileSystem` hace que cada búsqueda de dependencia falle de forma inofensiva:

{{< highlight "java" >}}
FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setFileSystem(FileSystem.createDummyFileSystem());
scene.save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}

El método estático `IOConfig.setFileSystemFactory` permite cambiar globalmente el sistema de archivos predeterminado — por ejemplo por uno que solo sirva un directorio de lista blanca.
