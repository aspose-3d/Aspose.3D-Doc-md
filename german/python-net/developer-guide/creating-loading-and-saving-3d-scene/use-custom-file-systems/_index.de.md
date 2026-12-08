---
title: "3D-Szenen mit benutzerdefinierten Dateisystemen laden und speichern"
type: docs
weight: 60
url: /de/python-net/use-custom-file-systems/
description: "Aspose.3D for Python via .NET löst Abhängigkeitsdateien – externe Buffer, Materialien und Texturen – über ein FileSystem auf. Leiten Sie sie in ein ZIP-Archiv um, oder unterdrücken Sie den Dateizugriff vollständig."
---

# **3D-Szenen mit benutzerdefinierten Dateisystemen laden und speichern**

Eine Szene lebt selten allein: glTF-Dateien verweisen auf eine externe `buffer.bin` und Texturbilder, FBX-Dateien können Textur-Videos mitführen. Aspose.3D löst all diese **Abhängigkeitsdateien über ein `FileSystem`** auf, das die Lade- und Speicheroptionen über ihre Eigenschaft `file_system` entgegennehmen. Das Python-Binding stellt diese Fabriken bereit:

| Fabrik | Verhalten |
|---------|-----------|
| `FileSystem.create_local_file_system(dir)` | Liest/schreibt echte Dateien unter `dir` (die Voreinstellung) |
| `FileSystem.create_zip_file_system(fileName)` | Nur-Lese-Zugriff auf die Einträge eines ZIP-Archivs |
| `FileSystem.create_dummy_file_system()` | Fehlende Dateien werden stillschweigend ignoriert — nichts wird gelesen oder geschrieben |

{{% alert color="primary" %}}

Die Haupt-Szenendatei selbst wird immer unter dem Pfad geöffnet/gespeichert, den Sie an `open`/`save` übergeben — das `FileSystem` deckt die **Abhängigkeits**dateien ab, die Loader und Exporteure unterwegs lesen oder schreiben.

{{% /alert %}}

## **Abhängigkeitsdateien aus einem ZIP-Archiv auflösen**

`create_zip_file_system` macht ein ZIP-Archiv zum Abhängigkeitsspeicher. Hier liegt die `.gltf`-Datei auf dem Datenträger, während ihre `buffer.bin` in `model.zip` mitgeliefert wird:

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

## **Allen Dateizugriff unterdrücken**

In Server-Umgebungen darf das Laden einer nicht vertrauenswürdigen Szene das Lesen beliebiger Pfade nicht erlauben. Das Dummy-Dateisystem lässt jede Abhängigkeitssuche harmlos fehlschlagen — ein Speichern, das externe Dateien erzeugen würde, schreibt nur die Hauptdatei:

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
