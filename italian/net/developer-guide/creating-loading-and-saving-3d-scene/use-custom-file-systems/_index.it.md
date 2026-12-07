---
title: Caricare e salvare scene 3D con file system personalizzati
type: docs
weight: 60
url: /it/net/use-custom-file-systems/
description: "Aspose.3D for .NET risolve i file di dipendenza — buffer esterni, materiali e texture — attraverso un FileSystem. Reindirizzali in memoria, in un archivio ZIP o da nessuna parte."
---

# **Caricare e salvare scene 3D con file system personalizzati**

Una scena vive raramente da sola: i file glTF referenziano un `buffer.bin` esterno e immagini di texture, i file FBX possono trasportare video di texture. Aspose.3D risolve tutti questi **file di dipendenza attraverso un `FileSystem`**, che le opzioni di caricamento e salvataggio accettano tramite la loro proprietà `FileSystem`. Le fabbriche integrate:

| Fabbrica | Comportamento |
|---------|-----------|
| `FileSystem.CreateLocalFileSystem(dir)` | Legge/scrive file reali sotto `dir` (predefinito) |
| `FileSystem.CreateMemoryFileSystem(files)` | Reindirizza i file in un dizionario in memoria |
| `FileSystem.CreateZipFileSystem(stream, baseDir)` | Accesso in sola lettura alle voci di un archivio ZIP |
| `FileSystem.CreateDummyFileSystem()` | I file mancanti vengono ignorati silenziosamente — nulla viene letto o scritto |

{{% alert color="primary" %}}

Il file della scena stessa viene sempre aperto/salvato nel percorso passato a `Open`/`Save` — il `FileSystem` copre i **file di dipendenza** che i loader e gli esportatori leggono o scrivono lungo il percorso.

{{% /alert %}}

## **Catturare i file di dipendenza in memoria**

Salvare una scena glTF 2.0 in forma `.gltf` (ASCII) scrive il buffer della geometria come `buffer.bin` separato. Con un file system in memoria il buffer atterra nel tuo dizionario invece che sul disco — utile per servire scene direttamente da un'applicazione web:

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

## **Risolvere i file di dipendenza da un archivio ZIP**

`CreateZipFileSystem` fa di un archivio ZIP lo store delle dipendenze. Qui il file `.gltf` è su disco mentre il suo `buffer.bin` è spedito dentro `model.zip`:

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

Lo stesso meccanismo alimenta l'opzione `EmbedTextures` dell'esportatore FBX — fornisci i byte della texture attraverso un file system in memoria e l'esportatore li incorpora nel file FBX invece di cercarli sul disco:

{{< highlight "csharp" >}}
var memFiles = new Dictionary<string, MemoryStream>();
memFiles["crate.png"] = new MemoryStream(File.ReadAllBytes("crate.png"));

var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.EmbedTextures = true;
opt.FileSystem = FileSystem.CreateMemoryFileSystem(memFiles);
scene.Save("embedded.fbx", opt);
{{< /highlight >}}

## **Sopprimere ogni accesso ai file**

Negli ambienti server, caricare una scena non fidata non deve poter leggere percorsi arbitrari. Il `DummyFileSystem` fa fallire inoffensivamente ogni ricerca di dipendenze, e il `IOConfig.FileSystemFactory` statico permette di sostituire globalmente il file system predefinito — per esempio con uno che serve solo una directory in whitelist.

{{< highlight "csharp" >}}
var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.FileSystem = FileSystem.CreateDummyFileSystem();
scene.Save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}
