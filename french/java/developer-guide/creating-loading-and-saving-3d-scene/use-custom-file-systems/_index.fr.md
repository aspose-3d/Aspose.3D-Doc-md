---
title: "Charger et enregistrer des scènes 3D avec des systèmes de fichiers personnalisés"
type: docs
weight: 60
url: /fr/java/use-custom-file-systems/
description: "Aspose.3D for Java résout les fichiers de dépendances — buffers externes, matériaux et textures — via un FileSystem. Redirigez-les vers la mémoire, une archive ZIP, ou nulle part."
---

# **Charger et enregistrer des scènes 3D avec des systèmes de fichiers personnalisés**

Une scène vit rarement seule : les fichiers glTF référencent un `buffer.bin` externe et des images de textures, les fichiers FBX peuvent transporter des vidéos de textures. Aspose.3D résout tous ces **fichiers de dépendances via un `FileSystem`**, que les options de chargement et d'enregistrement acceptent par leur propriété `fileSystem`. Les fabriques intégrées sont :

| Fabrique | Comportement |
|---------|-----------|
| `FileSystem.createLocalFileSystem(dir)` | Lit/écrit de vrais fichiers sous `dir` (le comportement par défaut) |
| `FileSystem.createMemoryFileSystem()` | Redirige les fichiers en mémoire |
| `FileSystem.createMemoryFileSystem(files)` | Idem, pré-rempli avec une table de contenus `MemoryStream` |
| `FileSystem.createZipFileSystem(fileName)` | Accès en lecture seule aux entrées d'une archive ZIP |
| `FileSystem.createDummyFileSystem()` | Les fichiers manquants sont ignorés silencieusement — rien n'est lu ni écrit |

{{% alert color="primary" %}}

Le fichier de scène principal lui-même est toujours ouvert/enregistré au chemin que vous passez à `open`/`save` — le `FileSystem` couvre les fichiers de **dépendances** que les chargeurs et exporteurs lisent ou écrivent en chemin.

{{% /alert %}}

## **Résoudre les fichiers de dépendances depuis une archive ZIP**

`createZipFileSystem` fait d'une archive ZIP le magasin de dépendances. Ici le fichier `.gltf` est sur le disque tandis que son `buffer.bin` est livré dans `model.zip` :

{{< highlight "java" >}}
GltfLoadOptions loadOpt = new GltfLoadOptions();
loadOpt.setFileSystem(FileSystem.createZipFileSystem("model.zip"));
Scene scene = new Scene();
scene.open("model.gltf", loadOpt);
// the buffer was read from the archive, not from disk
System.out.println(scene.getRootNode().getChildNodes().size() + " entities loaded");
{{< /highlight >}}

Le même mécanisme alimente l'option `EmbedTextures` de l'exporteur FBX — fournissez les octets de texture via un système de fichiers en mémoire pré-rempli et l'exporteur les intègre dans le fichier FBX au lieu de les chercher sur le disque :

{{< highlight "java" >}}
byte[] pngBytes = Files.readAllBytes(Paths.get("crate.png"));
HashMap<String, MemoryStream> memFiles = new HashMap<>();
memFiles.put("crate.png", new MemoryStream(pngBytes));

FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setEmbedTextures(true);
opt.setFileSystem(FileSystem.createMemoryFileSystem(memFiles));
scene.save("embedded.fbx", opt);
{{< /highlight >}}

## **Supprimer tout accès aux fichiers**

Dans les environnements serveur, charger une scène non fiable ne doit pas lui permettre de lire des chemins arbitraires. Le `DummyFileSystem` fait échouer sans dommage chaque recherche de dépendance :

{{< highlight "java" >}}
FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setFileSystem(FileSystem.createDummyFileSystem());
scene.save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}

La méthode statique `IOConfig.setFileSystemFactory` permet de remplacer globalement le système de fichiers par défaut — par exemple par un système qui ne sert qu'un répertoire en liste blanche.
