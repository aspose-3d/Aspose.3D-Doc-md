---
title: "Charger et enregistrer des scènes 3D avec des systèmes de fichiers personnalisés"
type: docs
weight: 60
url: /fr/python-net/use-custom-file-systems/
description: "Aspose.3D for Python via .NET résout les fichiers de dépendances — buffers externes, matériaux et textures — via un FileSystem. Redirigez-les vers une archive ZIP, ou supprimez totalement l'accès aux fichiers."
---

# **Charger et enregistrer des scènes 3D avec des systèmes de fichiers personnalisés**

Une scène vit rarement seule : les fichiers glTF référencent un `buffer.bin` externe et des images de textures, les fichiers FBX peuvent transporter des vidéos de textures. Aspose.3D résout tous ces **fichiers de dépendances via un `FileSystem`**, que les options de chargement et d'enregistrement acceptent par leur propriété `file_system`. Le binding Python expose ces fabriques :

| Fabrique | Comportement |
|---------|-----------|
| `FileSystem.create_local_file_system(dir)` | Lit/écrit de vrais fichiers sous `dir` (le comportement par défaut) |
| `FileSystem.create_zip_file_system(fileName)` | Accès en lecture seule aux entrées d'une archive ZIP |
| `FileSystem.create_dummy_file_system()` | Les fichiers manquants sont ignorés silencieusement — rien n'est lu ni écrit |

{{% alert color="primary" %}}

Le fichier de scène principal lui-même est toujours ouvert/enregistré au chemin que vous passez à `open`/`save` — le `FileSystem` couvre les fichiers de **dépendances** que les chargeurs et exporteurs lisent ou écrivent en chemin.

{{% /alert %}}

## **Résoudre les fichiers de dépendances depuis une archive ZIP**

`create_zip_file_system` fait d'une archive ZIP le magasin de dépendances. Ici le fichier `.gltf` est sur le disque tandis que son `buffer.bin` est livré dans `model.zip` :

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

## **Supprimer tout accès aux fichiers**

Dans les environnements serveur, charger une scène non fiable ne doit pas lui permettre de lire des chemins arbitraires. Le système de fichiers factice fait échouer sans dommage chaque recherche de dépendance — un enregistrement qui aurait produit des fichiers externes n'écrit que le fichier principal :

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
