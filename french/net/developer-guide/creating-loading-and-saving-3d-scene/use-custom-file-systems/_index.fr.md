---
title: Charger et enregistrer des scènes 3D avec des systèmes de fichiers personnalisés
type: docs
weight: 60
url: /fr/net/use-custom-file-systems/
description: "Aspose.3D for .NET résout les fichiers de dépendances — tampons externes, matériaux et textures — via un FileSystem. Redirigez-les vers la mémoire, une archive ZIP ou nulle part."
---

# **Charger et enregistrer des scènes 3D avec des systèmes de fichiers personnalisés**

Une scène vit rarement seule : les fichiers glTF référencent un `buffer.bin` externe et des images de texture, les fichiers FBX peuvent embarquer des vidéos de texture. Aspose.3D résout tous ces **fichiers de dépendances via un `FileSystem`**, que les options de chargement et d'enregistrement acceptent via leur propriété `FileSystem`. Les fabriques intégrées :

| Fabrique | Comportement |
|---------|-----------|
| `FileSystem.CreateLocalFileSystem(dir)` | Lit/écrit de vrais fichiers sous `dir` (par défaut) |
| `FileSystem.CreateMemoryFileSystem(files)` | Redirige les fichiers vers un dictionnaire en mémoire |
| `FileSystem.CreateZipFileSystem(stream, baseDir)` | Accès en lecture seule aux entrées d'une archive ZIP |
| `FileSystem.CreateDummyFileSystem()` | Les fichiers manquants sont ignorés silencieusement — rien n'est lu ni écrit |

{{% alert color="primary" %}}

Le fichier de scène lui-même est toujours ouvert/enregistré au chemin passé à `Open`/`Save` — le `FileSystem` couvre les **fichiers de dépendances** que les chargeurs et exportateurs lisent ou écrivent en chemin.

{{% /alert %}}

## **Capturer les fichiers de dépendances en mémoire**

L'enregistrement d'une scène glTF 2.0 sous forme `.gltf` (ASCII) écrit le tampon de géométrie dans un `buffer.bin` séparé. Avec un système de fichiers en mémoire, le tampon atterrit dans votre dictionnaire au lieu du disque — pratique pour servir des scènes directement depuis une application web :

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

## **Résoudre les fichiers de dépendances depuis une archive ZIP**

`CreateZipFileSystem` fait d'une archive ZIP le magasin de dépendances. Ici le fichier `.gltf` est sur le disque tandis que son `buffer.bin` est expédié dans `model.zip` :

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

Le même mécanisme alimente l'option `EmbedTextures` de l'exportateur FBX — fournissez les octets de texture via un système de fichiers en mémoire et l'exportateur les intègre dans le fichier FBX au lieu de les chercher sur le disque :

{{< highlight "csharp" >}}
var memFiles = new Dictionary<string, MemoryStream>();
memFiles["crate.png"] = new MemoryStream(File.ReadAllBytes("crate.png"));

var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.EmbedTextures = true;
opt.FileSystem = FileSystem.CreateMemoryFileSystem(memFiles);
scene.Save("embedded.fbx", opt);
{{< /highlight >}}

## **Supprimer tout accès aux fichiers**

Dans les environnements serveur, charger une scène non fiable ne doit pas lire de chemins arbitraires. Le `DummyFileSystem` fait échouer inoffensivement chaque recherche de dépendance, et le `IOConfig.FileSystemFactory` statique permet de remplacer globalement le système de fichiers par défaut — par exemple par un système qui ne sert qu'un répertoire en liste blanche.

{{< highlight "csharp" >}}
var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.FileSystem = FileSystem.CreateDummyFileSystem();
scene.Save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}
