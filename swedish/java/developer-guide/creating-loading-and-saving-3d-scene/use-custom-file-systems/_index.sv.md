---
title: "Läsa in och spara 3D-scener med anpassade filsystem"
type: docs
weight: 60
url: /sv/java/use-custom-file-systems/
description: "Aspose.3D for Java löser beroendefiler – externa buffertar, material och texturer – via ett FileSystem. Omdirigera dem till minnet, ett ZIP-arkiv eller ingenstans."
---

# **Läsa in och spara 3D-scener med anpassade filsystem**

En scen lever sällan ensam: glTF-filer refererar till en extern `buffer.bin` och texturbilder, FBX-filer kan bära texturvideor. Aspose.3D löser alla dessa **beroendefiler via ett `FileSystem`**, som läs- och sparningsalternativen tar emot genom sin egenskap `fileSystem`. De inbyggda fabrikerna är:

| Fabrik | Beteende |
|---------|-----------|
| `FileSystem.createLocalFileSystem(dir)` | Läser/skriver verkliga filer under `dir` (standard) |
| `FileSystem.createMemoryFileSystem()` | Omdirigerar filer till minnet |
| `FileSystem.createMemoryFileSystem(files)` | Detsamma, förutsådd med en karta över `MemoryStream`-innehåll |
| `FileSystem.createZipFileSystem(fileName)` | Skrivskyddad åtkomst till posterna i ett ZIP-arkiv |
| `FileSystem.createDummyFileSystem()` | Saknade filer ignoreras tyst – inget läses eller skrivs |

{{% alert color="primary" %}}

Huvudscenfilen själv öppnas/sparas alltid på sökvägen du skickar till `open`/`save` – `FileSystem` täcker **beroende**filerna som laddare och exportörer läser eller skriver på vägen.

{{% /alert %}}

## **Lösa beroendefiler från ett ZIP-arkiv**

`createZipFileSystem` får ett ZIP-arkiv att fungera som beroendelager. Här ligger `.gltf`-filen på disk medan dess `buffer.bin` medföljer i `model.zip`:

{{< highlight "java" >}}
GltfLoadOptions loadOpt = new GltfLoadOptions();
loadOpt.setFileSystem(FileSystem.createZipFileSystem("model.zip"));
Scene scene = new Scene();
scene.open("model.gltf", loadOpt);
// the buffer was read from the archive, not from disk
System.out.println(scene.getRootNode().getChildNodes().size() + " entities loaded");
{{< /highlight >}}

Samma mekanism matar FBX-exportörens `EmbedTextures`-alternativ – tillhandahåll texturbytena via ett förutsått filsystem i minnet så bäddar exportören in dem i FBX-filen i stället för att leta efter dem på disken:

{{< highlight "java" >}}
byte[] pngBytes = Files.readAllBytes(Paths.get("crate.png"));
HashMap<String, MemoryStream> memFiles = new HashMap<>();
memFiles.put("crate.png", new MemoryStream(pngBytes));

FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setEmbedTextures(true);
opt.setFileSystem(FileSystem.createMemoryFileSystem(memFiles));
scene.save("embedded.fbx", opt);
{{< /highlight >}}

## **Undertrycka all filåtkomst**

I servermiljöer får inläsning av en opålitlig scen inte kunna läsa godtyckliga sökvägar. `DummyFileSystem` gör att varje beroendesökning misslyckas harmlöst:

{{< highlight "java" >}}
FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setFileSystem(FileSystem.createDummyFileSystem());
scene.save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}

Den statiska `IOConfig.setFileSystemFactory` låter dig byta ut standardfilsystemet globalt – till exempel mot ett som bara serverar en vitlistad katalog.
