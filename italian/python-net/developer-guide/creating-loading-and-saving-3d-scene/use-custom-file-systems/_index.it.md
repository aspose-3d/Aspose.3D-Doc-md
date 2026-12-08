---
title: "Caricare e salvare scene 3D con file system personalizzati"
type: docs
weight: 60
url: /it/python-net/use-custom-file-systems/
description: "Aspose.3D for Python via .NET risolve i file di dipendenza — buffer esterni, materiali e texture — tramite un FileSystem. Reindirizzali in un archivio ZIP, o sopprimi del tutto l'accesso ai file."
---

# **Caricare e salvare scene 3D con file system personalizzati**

Una scena raramente vive da sola: i file glTF riferiscono un `buffer.bin` esterno e immagini di texture, i file FBX possono trasportare video di texture. Aspose.3D risolve tutti questi **file di dipendenza tramite un `FileSystem`**, che le opzioni di caricamento e salvataggio accettano attraverso la loro proprietà `file_system`. Il binding Python espone queste factory:

| Factory | Comportamento |
|---------|-----------|
| `FileSystem.create_local_file_system(dir)` | Legge/scrive file reali sotto `dir` (il valore predefinito) |
| `FileSystem.create_zip_file_system(fileName)` | Accesso in sola lettura alle voci di un archivio ZIP |
| `FileSystem.create_dummy_file_system()` | I file mancanti vengono ignorati silenziosamente — non viene letto o scritto nulla |

{{% alert color="primary" %}}

Il file della scena principale stessa viene sempre aperto/salvato nel percorso che passi a `open`/`save` — il `FileSystem` copre i file di **dipendenza** che i loader e gli esportatori leggono o scrivono lungo il percorso.

{{% /alert %}}

## **Risolvere i file di dipendenza da un archivio ZIP**

`create_zip_file_system` fa agire un archivio ZIP come archivio delle dipendenze. Qui il file `.gltf` è su disco mentre il suo `buffer.bin` è spedito dentro `model.zip`:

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

## **Sopprimere ogni accesso ai file**

Negli ambienti server, caricare una scena non affidabile non deve potere leggere percorsi arbitrari. Il file system fittizio fa fallire innocuamente ogni ricerca di dipendenze — un salvataggio che avrebbe prodotto file esterni scrive solo il file principale:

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
