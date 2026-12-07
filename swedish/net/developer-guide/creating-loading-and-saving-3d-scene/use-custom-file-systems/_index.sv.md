---
title: Läsa in och spara 3D-scener med anpassade filsystem
type: docs
weight: 60
url: /sv/net/use-custom-file-systems/
description: "Aspose.3D for .NET löser beroendefiler — externa buffertar, material och texturer — via ett FileSystem. Omdirigera dem till minnet, ett ZIP-arkiv eller ingenstans."
---

# **Läsa in och spara 3D-scener med anpassade filsystem**

En scen lever sällan ensam: glTF-filer refererar till en extern `buffer.bin` och texturbilder, FBX-filer kan bära texturvideor. Aspose.3D löser alla dessa **beroendefiler via ett `FileSystem`**, som ladd- och sparningsalternativen tar emot genom sin egenskap `FileSystem`. De inbyggda fabrikerna:

| Fabrik | Beteende |
|---------|-----------|
| `FileSystem.CreateLocalFileSystem(dir)` | Läser/skriver riktiga filer under `dir` (standard) |
| `FileSystem.CreateMemoryFileSystem(files)` | Omdirigerar filer till en ordlista i minnet |
| `FileSystem.CreateZipFileSystem(stream, baseDir)` | Skrivskyddad åtkomst till posterna i ett ZIP-arkiv |
| `FileSystem.CreateDummyFileSystem()` | Saknade filer ignoreras tyst — inget läses eller skrivs |

{{% alert color="primary" %}}

Schemafilen själv öppnas/sparas alltid på sökvägen du skickar till `Open`/`Save` — `FileSystem` täcker **beroendefilerna** som laddare och exportörer läser eller skriver på vägen.

{{% /alert %}}

## **Fånga beroendefiler i minnet**

Att spara en glTF 2.0-scen i `.gltf`-form (ASCII) skriver geometribufferten som en separat `buffer.bin`. Med ett filsystem i minnet hamnar bufferten i din ordlista istället för på disken — praktiskt för att servera scener direkt från en webbapplikation:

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

## **Lösa beroendefiler från ett ZIP-arkiv**

`CreateZipFileSystem` gör ett ZIP-arkiv till beroendelagret. Här ligger `.gltf`-filen på disken medan dess `buffer.bin` Packas in i `model.zip`:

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

Samma mekanism matar FBX-exportörens `EmbedTextures`-alternativ — tillhandahåll texturbytena via ett filsystem i minnet så bäddar exportören in dem i FBX-filen istället för att leta på disken:

{{< highlight "csharp" >}}
var memFiles = new Dictionary<string, MemoryStream>();
memFiles["crate.png"] = new MemoryStream(File.ReadAllBytes("crate.png"));

var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.EmbedTextures = true;
opt.FileSystem = FileSystem.CreateMemoryFileSystem(memFiles);
scene.Save("embedded.fbx", opt);
{{< /highlight >}}

## **Undertrycka all filåtkomst**

I servermiljöer får inläsning av en otillförlitlig scen inte läsa godtyckliga sökvägar. `DummyFileSystem` gör varje beroendesökning harmlöst misslyckad, och den statiska `IOConfig.FileSystemFactory` låter dig byta standardfilsystemet globalt — till exempel mot ett som bara serverar en vitlistad katalog.

{{< highlight "csharp" >}}
var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.FileSystem = FileSystem.CreateDummyFileSystem();
scene.Save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}
