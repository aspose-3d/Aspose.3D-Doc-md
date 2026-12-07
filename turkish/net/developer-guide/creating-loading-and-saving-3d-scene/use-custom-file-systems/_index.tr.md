---
title: 3D sahneleri özel dosya sistemleriyle yükleme ve kaydetme
type: docs
weight: 60
url: /tr/net/use-custom-file-systems/
description: "Aspose.3D for .NET, bağımlılık dosyalarını — harici tamponlar, malzemeler ve dokular — bir FileSystem üzerinden çözer. Bunları belleğe, bir ZIP arşivine veya hiçbir yere yönlendirin."
---

# **3D sahneleri özel dosya sistemleriyle yükleme ve kaydetme**

Bir sahne nadiren yalnız yaşar: glTF dosyaları harici bir `buffer.bin` ve doku görüntülerine referans verir, FBX dosyaları doku videoları taşıyabilir. Aspose.3D tüm bu **bağımlılık dosyalarını bir `FileSystem` üzerinden çözer**; yükleme ve kaydetme seçenekleri bunu `FileSystem` özellikleriyle kabul eder. Yerleşik fabrikalar:

| Fabrika | Davranış |
|---------|-----------|
| `FileSystem.CreateLocalFileSystem(dir)` | `dir` altındaki gerçek dosyaları okur/yazar (varsayılan) |
| `FileSystem.CreateMemoryFileSystem(files)` | Dosyaları bellek içi bir sözlüğe yönlendirir |
| `FileSystem.CreateZipFileSystem(stream, baseDir)` | Bir ZIP arşivinin girdilerine salt-okunur erişim |
| `FileSystem.CreateDummyFileSystem()` | Eksik dosyalar sessizce yok sayılır — hiçbir şey okunmaz veya yazılmaz |

{{% alert color="primary" %}}

Sahnenin ana dosyası her zaman `Open`/`Save`'e geçtiğiniz yolda açılır/kaydedilir — `FileSystem`, yükleyicilerin ve dışa aktarıcıların yol boyunca okuduğu veya yazdığı **bağımlılık dosyalarını** kapsar.

{{% /alert %}}

## **Bağımlılık dosyalarını bellekte yakalama**

Bir glTF 2.0 sahnesini `.gltf` (ASCII) biçiminde kaydetmek geometri tamponunu ayrı bir `buffer.bin` olarak yazar. Bellek içi bir dosya sistemiyle tampon diske değil sizin sözlüğünüze düşer — sahneleri doğrudan bir web uygulamasından sunmak için idealdir:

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

## **Bağımlılık dosyalarını bir ZIP arşivinden çözme**

`CreateZipFileSystem`, bir ZIP arşivini bağımlılık deposu yapar. Burada `.gltf` dosyası diskteyken `buffer.bin`'i `model.zip` içinde sevk edilmiştir:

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

Aynı mekanizma FBX dışa aktarıcısının `EmbedTextures` seçeneğini besler — doku baytlarını bellek içi bir dosya sistemiyle sağlayın, dışa aktarıcı bunları diske bakmak yerine FBX dosyasına gömer:

{{< highlight "csharp" >}}
var memFiles = new Dictionary<string, MemoryStream>();
memFiles["crate.png"] = new MemoryStream(File.ReadAllBytes("crate.png"));

var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.EmbedTextures = true;
opt.FileSystem = FileSystem.CreateMemoryFileSystem(memFiles);
scene.Save("embedded.fbx", opt);
{{< /highlight >}}

## **Tüm dosya erişimini engelleme**

Sunucu ortamlarında güvenilmeyen bir sahnenin yüklenmesi keyfi yolları okuyamamalıdır. `DummyFileSystem`, her bağımlılık aramasının zararsız biçimde başarısız olmasını sağlar; statik `IOConfig.FileSystemFactory` ise varsayılan dosya sistemini global olarak değiştirmenize izin verir — örneğin yalnızca beyaz listeli bir dizine hizmet eden bir sistemle.

{{< highlight "csharp" >}}
var opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.FileSystem = FileSystem.CreateDummyFileSystem();
scene.Save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}
