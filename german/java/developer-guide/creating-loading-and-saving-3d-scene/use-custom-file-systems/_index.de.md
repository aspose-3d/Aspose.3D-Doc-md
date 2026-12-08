---
title: "3D-Szenen mit benutzerdefinierten Dateisystemen laden und speichern"
type: docs
weight: 60
url: /de/java/use-custom-file-systems/
description: "Aspose.3D for Java löst Abhängigkeitsdateien – externe Buffer, Materialien und Texturen – über ein FileSystem auf. Leiten Sie sie in den Arbeitsspeicher, ein ZIP-Archiv oder nirgendwohin um."
---

# **3D-Szenen mit benutzerdefinierten Dateisystemen laden und speichern**

Eine Szene lebt selten allein: glTF-Dateien verweisen auf eine externe `buffer.bin` und Texturbilder, FBX-Dateien können Textur-Videos mitführen. Aspose.3D löst all diese **Abhängigkeitsdateien über ein `FileSystem`** auf, das die Lade- und Speicheroptionen über ihre Eigenschaft `fileSystem` entgegennehmen. Die eingebauten Fabriken sind:

| Fabrik | Verhalten |
|---------|-----------|
| `FileSystem.createLocalFileSystem(dir)` | Liest/schreibt echte Dateien unter `dir` (die Voreinstellung) |
| `FileSystem.createMemoryFileSystem()` | Leitet Dateien in den Arbeitsspeicher um |
| `FileSystem.createMemoryFileSystem(files)` | Dasselbe, vorbefüllt mit einer Map von `MemoryStream`-Inhalten |
| `FileSystem.createZipFileSystem(fileName)` | Nur-Lese-Zugriff auf die Einträge eines ZIP-Archivs |
| `FileSystem.createDummyFileSystem()` | Fehlende Dateien werden stillschweigend ignoriert — nichts wird gelesen oder geschrieben |

{{% alert color="primary" %}}

Die Haupt-Szenendatei selbst wird immer unter dem Pfad geöffnet/gespeichert, den Sie an `open`/`save` übergeben — das `FileSystem` deckt die **Abhängigkeits**dateien ab, die Loader und Exporteure unterwegs lesen oder schreiben.

{{% /alert %}}

## **Abhängigkeitsdateien aus einem ZIP-Archiv auflösen**

`createZipFileSystem` macht ein ZIP-Archiv zum Abhängigkeitsspeicher. Hier liegt die `.gltf`-Datei auf dem Datenträger, während ihre `buffer.bin` in `model.zip` mitgeliefert wird:

{{< highlight "java" >}}
GltfLoadOptions loadOpt = new GltfLoadOptions();
loadOpt.setFileSystem(FileSystem.createZipFileSystem("model.zip"));
Scene scene = new Scene();
scene.open("model.gltf", loadOpt);
// the buffer was read from the archive, not from disk
System.out.println(scene.getRootNode().getChildNodes().size() + " entities loaded");
{{< /highlight >}}

Derselbe Mechanismus speist die Option `EmbedTextures` des FBX-Exporteurs — liefern Sie die Textur-Bytes über ein vorbefülltes Dateisystem im Speicher, bettet der Exporteur sie in die FBX-Datei ein, statt sie auf dem Datenträger zu suchen:

{{< highlight "java" >}}
byte[] pngBytes = Files.readAllBytes(Paths.get("crate.png"));
HashMap<String, MemoryStream> memFiles = new HashMap<>();
memFiles.put("crate.png", new MemoryStream(pngBytes));

FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setEmbedTextures(true);
opt.setFileSystem(FileSystem.createMemoryFileSystem(memFiles));
scene.save("embedded.fbx", opt);
{{< /highlight >}}

## **Allen Dateizugriff unterdrücken**

In Server-Umgebungen darf das Laden einer nicht vertrauenswürdigen Szene das Lesen beliebiger Pfade nicht erlauben. Das `DummyFileSystem` lässt jede Abhängigkeitssuche harmlos fehlschlagen:

{{< highlight "java" >}}
FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setFileSystem(FileSystem.createDummyFileSystem());
scene.save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}

Die statische Methode `IOConfig.setFileSystemFactory` erlaubt es, das Standard-Dateisystem global auszutauschen — z. B. gegen eines, das nur ein Verzeichnis aus einer Whitelist bereitstellt.
