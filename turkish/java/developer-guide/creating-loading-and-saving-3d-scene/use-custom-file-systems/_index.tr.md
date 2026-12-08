---
title: "Özel Dosya Sistemleriyle 3D Sahne Yükleme ve Kaydetme"
type: docs
weight: 60
url: /tr/java/use-custom-file-systems/
description: "Aspose.3D for Java, bağımlılık dosyalarını — harici tamponlar, materyaller ve dokular — bir FileSystem üzerinden çözer. Bunları belleğe, bir ZIP arşivine veya hiçbir yere yönlendirin."
---

# **Özel Dosya Sistemleriyle 3D Sahne Yükleme ve Kaydetme**

Bir sahne nadiren yalnız yaşar: glTF dosyaları harici bir `buffer.bin` ve doku görsellerine referans verir, FBX dosyaları doku videoları taşıyabilir. Aspose.3D tüm bu **bağımlılık dosyalarını bir `FileSystem` üzerinden çözer**; yükleme ve kaydetme seçenekleri bunu `fileSystem` özellikleriyle kabul eder. Yerleşik fabrikalar şunlardır:

| Fabrik | Davranış |
|---------|-----------|
| `FileSystem.createLocalFileSystem(dir)` | `dir` altındaki gerçek dosyaları okur/yazar (varsayılan) |
| `FileSystem.createMemoryFileSystem()` | Dosyaları belleğe yönlendirir |
| `FileSystem.createMemoryFileSystem(files)` | Aynı, `MemoryStream` içeriklerinden oluşan bir harita ile önceden doldurulmuş |
| `FileSystem.createZipFileSystem(fileName)` | Bir ZIP arşivinin girişlerine salt okunur erişim |
| `FileSystem.createDummyFileSystem()` | Eksik dosyalar sessizce yok sayılır — hiçbir şey okunmaz veya yazılmaz |

{{% alert color="primary" %}}

Ana sahne dosyasının kendisi her zaman `open`/`save` metodlarına geçirdiğiniz yolda açılır/kaydedilir — `FileSystem`, yükleyicilerin ve dışa aktarıcıların yol boyunca okuduğu veya yazdığı **bağımlılık** dosyalarını kapsar.

{{% /alert %}}

## **Bağımlılık dosyalarını bir ZIP arşivinden çözme**

`createZipFileSystem`, bir ZIP arşivinin bağımlılık deposu olarak işlev görmesini sağlar. Burada `.gltf` dosyası diskteyken onun `buffer.bin`'i `model.zip` içindedir:

{{< highlight "java" >}}
GltfLoadOptions loadOpt = new GltfLoadOptions();
loadOpt.setFileSystem(FileSystem.createZipFileSystem("model.zip"));
Scene scene = new Scene();
scene.open("model.gltf", loadOpt);
// the buffer was read from the archive, not from disk
System.out.println(scene.getRootNode().getChildNodes().size() + " entities loaded");
{{< /highlight >}}

Aynı mekanizma FBX dışa aktarıcısının `EmbedTextures` seçeneğini besler — doku baytlarını önceden doldurulmuş bir bellek içi dosya sistemi üzerinden sağlayın, dışa aktarıcı bunları diskte aramak yerine FBX dosyasına gömer:

{{< highlight "java" >}}
byte[] pngBytes = Files.readAllBytes(Paths.get("crate.png"));
HashMap<String, MemoryStream> memFiles = new HashMap<>();
memFiles.put("crate.png", new MemoryStream(pngBytes));

FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setEmbedTextures(true);
opt.setFileSystem(FileSystem.createMemoryFileSystem(memFiles));
scene.save("embedded.fbx", opt);
{{< /highlight >}}

## **Tüm dosya erişimini bastırma**

Sunucu ortamlarında, güvenilmeyen bir sahnenin yüklenmesi keyfi yolları okuyabilmemelidir. `DummyFileSystem`, her bağımlılık aramasının zararsız biçimde başarısız olmasını sağlar:

{{< highlight "java" >}}
FbxSaveOptions opt = new FbxSaveOptions(FileFormat.FBX7400ASCII);
opt.setFileSystem(FileSystem.createDummyFileSystem());
scene.save("no-io.fbx", opt); // succeeds, no external files are touched
{{< /highlight >}}

Statik `IOConfig.setFileSystemFactory`, varsayılan dosya sistemini global olarak değiştirmenizi sağlar — örneğin yalnızca beyaz listeli bir dizine hizmet eden bir sistemle.
