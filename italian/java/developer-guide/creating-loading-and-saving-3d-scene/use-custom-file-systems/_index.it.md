---
title: "Caricare e salvare scene 3D con file system personalizzati"
type: docs
weight: 60
url: /it/java/use-custom-file-systems/
description: "Aspose.3D for Java risolve i file di dipendenza — buffer esterni, materiali e texture — tramite un FileSystem. Reindirizzali in memoria, in un archivio ZIP o in nessun posto."
---

# **Caricare e salvare scene 3D con file system personalizzati**

Una scena raramente vive da sola: i file glTF riferiscono un `buffer.bin` esterno e immagini di texture, i file FBX possono trasportare video di texture. Aspose.3D risolve tutti questi **file di dipendenza tramite un `FileSystem`**, che le opzioni di caricamento e salvataggio accettano attraverso la loro proprietà `fileSystem`. Le factory integrate sono:

| Factory | Comportamento |
|---------|-----------|
| `FileSystem.createLocalFileSystem(dir)` | Legge/scrive file reali sotto `dir` (il valore predefinito) |
| `FileSystem.createMemoryFileSystem()` | Reindirizza i file in memoria |
| `FileSystem.createMemoryFileSystem(files)` | Come sopra, prepopolato con una mappa di contenuti `MemoryStream` |
| `FileSystem.createZipFileSystem(fileName)` | Accesso in sola lettura alle voci di un archivio ZIP |
| `FileSystem.createDummyFileSystem()` | I file mancanti vengono ignorati silenziosamente — non viene letto o scritto nulla |

{{% alert color="primary" %}}

Il file della scena principale stessa viene sempre aperto/salvato nel percorso che passi a `open`/`save` — il `FileSystem` copre i file di **dipendenza** che i loader e gli esportatori leggono o scrivono lungo il percorso.

{{% /alert %}}

## **Risolvere i file di dipendenza da un archivio ZIP**

`createZipFileSystem` fa agire un archivio ZIP come archivio delle dipendenze. Qui il file `.gltf` è su disco mentre il suo `buffer.bin` è spedito dentro `model.zip`:

{{< highlight "java" >}}
GltfLoadOptions loadOpt = new GltfLoadOptions();
loadOpt.setFileSystem(FileSystem.createZipFileSystem("model.zip"));
Scene scene = new Scene();
scene.open("model.gltf", loadOpt);
// the buffer was read from the archive, not from disk
System.out.println(scene.getRootNode().getChildNodes().size() + " entities loaded");
{{< /highlight >}}

Lo stesso meccanismo alimenta l'opzione `EmbedTextures` dell'esportatore FBX — fornisci i byte della texture tramite un file system in memoria prepopolato e l'esportatore li incorpora nel file FBX invece di cercarli su disco:

{{< highlight "java" >}}
byte[] pngBytes = Files.readAllBytes(Paths.get("crate.png"));
HashMap<String, MemoryStream> memFiles = new HashMap<>();
memFiles.put("crate.png", new MemoryStream(pngBytes));

FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setEmbedTextures(true);
opt.setFileSystem(FileSystem.createMemoryFileSystem(memFiles));
scene.save("embedded.fbx", opt);
{{< /highlight >}}

## **Sopprimere ogni accesso ai file**

Negli ambienti server, caricare una scena non affidabile non deve potere leggere percorsi arbitrari. Il `DummyFileSystem` fa fallire innocuamente ogni ricerca di dipendenze:

{{< highlight "java" >}}
FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setFileSystem(FileSystem.createDummyFileSystem());
scene.save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}

Il metodo statico `IOConfig.setFileSystemFactory` permette di sostituire globalmente il file system predefinito — per esempio con uno che serve solo una directory in whitelist.
