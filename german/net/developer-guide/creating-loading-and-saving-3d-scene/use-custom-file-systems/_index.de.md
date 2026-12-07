---
title: 3D-Szenen mit benutzerdefinierten Dateisystemen laden und speichern
type: docs
weight: 60
url: /de/net/use-custom-file-systems/
description: "Aspose.3D for .NET löst Abhängigkeitsdateien — externe Buffer, Materialien und Texturen — über ein FileSystem auf. Leiten Sie sie in den Speicher, in ein ZIP-Archiv oder nirgendwohin um."
---

# **3D-Szenen mit benutzerdefinierten Dateisystemen laden und speichern**

Eine Szene lebt selten allein: glTF-Dateien referenzieren einen externen `buffer.bin` und Texturbilder, FBX-Dateien können Textur-Videos mitbringen. Aspose.3D löst all diese **Abhängigkeitsdateien über ein `FileSystem`** auf, das die Lade- und Speicheroptionen über ihre Eigenschaft `FileSystem` entgegennehmen. Die eingebauten Fabriken:

| Fabrik | Verhalten |
|---------|-----------|
| `FileSystem.CreateLocalFileSystem(dir)` | Liest/schreibt echte Dateien unter `dir` (Standard) |
| `FileSystem.CreateMemoryFileSystem(files)` | Leitet Dateien in ein Wörterbuch im Speicher um |
| `FileSystem.CreateZipFileSystem(stream, baseDir)` | Nur-Lese-Zugriff auf die Einträge eines ZIP-Archivs |
| `FileSystem.CreateDummyFileSystem()` | Fehlende Dateien werden stillschweigend ignoriert — es wird nichts gelesen oder geschrieben |

{{% alert color="primary" %}}

Die Haupt-Szenendatei selbst wird immer unter dem Pfad geöffnet/gespeichert, den Sie an `Open`/`Save` übergeben — das `FileSystem` deckt die **Abhängigkeitsdateien** ab, die Loader und Exportierer unterwegs lesen oder schreiben.

{{% /alert %}}

## **Abhängigkeitsdateien im Speicher erfassen**

Das Speichern einer glTF-2.0-Szene als `.gltf` (ASCII) schreibt den Geometrie-Puffer in eine separate `buffer.bin`. Mit einem Speicher-Dateisystem landet der Buffer in Ihrem Wörterbuch statt auf der Festplatte — praktisch, um Szenen direkt aus einer Webanwendung auszuliefern:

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

## **Abhängigkeitsdateien aus einem ZIP-Archiv auflösen**

`CreateZipFileSystem` macht ein ZIP-Archiv zum Abhängigkeitsspeicher. Hier liegt die `.gltf`-Datei auf der Festplatte, während ihr `buffer.bin` in `model.zip` verpackt ist:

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

Derselbe Mechanismus speist die Option `EmbedTextures` des FBX-Exportierers — liefern Sie die Texturbytes über ein Speicher-Dateisystem, bettet der Exportierer sie in die FBX-Datei ein, statt sie auf der Festplatte zu suchen:

{{< highlight "csharp" >}}
var memFiles = new Dictionary<string, MemoryStream>();
memFiles["crate.png"] = new MemoryStream(File.ReadAllBytes("crate.png"));

var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.EmbedTextures = true;
opt.FileSystem = FileSystem.CreateMemoryFileSystem(memFiles);
scene.Save("embedded.fbx", opt);
{{< /highlight >}}

## **Allen Dateizugriff unterbinden**

In Server-Umgebungen darf das Laden einer nicht vertrauenswürdigen Szene keine beliebigen Pfade lesen. Das `DummyFileSystem` lässt jede Abhängigkeitssuche harmlos fehlschlagen, und das statische `IOConfig.FileSystemFactory` erlaubt den globalen Austausch des Standard-Dateisystems — z. B. gegen eines, das nur ein Verzeichnis aus einer Whitelist bedient.

{{< highlight "csharp" >}}
var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.FileSystem = FileSystem.CreateDummyFileSystem();
scene.Save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}
