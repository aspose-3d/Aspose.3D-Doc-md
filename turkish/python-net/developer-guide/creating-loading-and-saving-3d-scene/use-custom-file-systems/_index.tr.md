---
title: "Özel Dosya Sistemleriyle 3D Sahne Yükleme ve Kaydetme"
type: docs
weight: 60
url: /tr/python-net/use-custom-file-systems/
description: "Aspose.3D for Python via .NET, bağımlılık dosyalarını — harici tamponlar, materyaller ve dokular — bir FileSystem üzerinden çözer. Bunları bir ZIP arşivine yönlendirin veya dosya erişimini tamamen bastırın."
---

# **Özel Dosya Sistemleriyle 3D Sahne Yükleme ve Kaydetme**

Bir sahne nadiren yalnız yaşar: glTF dosyaları harici bir `buffer.bin` ve doku görsellerine referans verir, FBX dosyaları doku videoları taşıyabilir. Aspose.3D tüm bu **bağımlılık dosyalarını bir `FileSystem` üzerinden çözer**; yükleme ve kaydetme seçenekleri bunu `file_system` özellikleriyle kabul eder. Python bağlayıcısı şu fabrikaları sunar:

| Fabrik | Davranış |
|---------|-----------|
| `FileSystem.create_local_file_system(dir)` | `dir` altındaki gerçek dosyaları okur/yazar (varsayılan) |
| `FileSystem.create_zip_file_system(fileName)` | Bir ZIP arşivinin girişlerine salt okunur erişim |
| `FileSystem.create_dummy_file_system()` | Eksik dosyalar sessizce yok sayılır — hiçbir şey okunmaz veya yazılmaz |

{{% alert color="primary" %}}

Ana sahne dosyasının kendisi her zaman `open`/`save` metodlarına geçirdiğiniz yolda açılır/kaydedilir — `FileSystem`, yükleyicilerin ve dışa aktarıcıların yol boyunca okuduğu veya yazdığı **bağımlılık** dosyalarını kapsar.

{{% /alert %}}

## **Bağımlılık dosyalarını bir ZIP arşivinden çözme**

`create_zip_file_system`, bir ZIP arşivinin bağımlılık deposu olarak işlev görmesini sağlar. Burada `.gltf` dosyası diskteyken onun `buffer.bin`'i `model.zip` içindedir:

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

## **Tüm dosya erişimini bastırma**

Sunucu ortamlarında, güvenilmeyen bir sahnenin yüklenmesi keyfi yolları okuyabilmemelidir. Sahte dosya sistemi, her bağımlılık aramasının zararsız biçimde başarısız olmasını sağlar — harici dosyalar üretecek bir kaydetme yalnızca ana dosyayı yazar:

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
