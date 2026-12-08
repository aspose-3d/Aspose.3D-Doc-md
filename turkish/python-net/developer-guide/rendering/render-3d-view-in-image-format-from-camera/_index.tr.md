---
title: "Kameradan 3D Görünümü Görüntü Formatında Render Etme"
type: docs
weight: 50
url: /tr/python-net/render-3d-view-in-image-format-from-camera/
description: "Aspose.3D for Python via .NET kullanarak geliştiriciler, 3D modelin gerçekçi bir görüntüsünü görmek için bir görüntü render edebilir — gelişmiş arka plan, dokular ve gölgelerle veya bunlar olmadan — ayrıca görüntü boyutunu ayarlayabilir."
---

{{% alert color="warning" %}}

**Python wheel kısıtlaması:** bir görüntü dosyasına render işlemi, yerel `libSkiaSharp` kütüphanesine ihtiyaç duyar; Linux Python wheel'ı şu anda bunu sağlamıyor — son görüntü kodlama adımı `DllNotFoundException` ile başarısız oluyor ([piksel verileri](/3d/tr/python-net/access-pixel-data-in-texturedata/) sayfasındaki nota bakın). Bellek içi yol üzerinden `TextureData`'ya render çalışır.

{{% /alert %}}

{{% alert color="primary" %}}

[Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) kullanarak geliştiriciler, 3D modelin gerçekçi bir görüntüsünü görmek için bir görüntü render edebilir — gelişmiş arka plan, dokular ve gölgelerle veya bunlar olmadan — ayrıca görüntü boyutunu ayarlayabilir.

{{% /alert %}}
##  **Kameradan 3D Modelin Fotoğrafını Çekme**
[`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) sınıfının sunduğu `render` metodu, aktif kameradan bir fotoğraf çekmek için kullanılabilir. Geliştiriciler ayrıca sahnedeki kamerayı gezinmek ve konumlandırmak için birkaç farklı yol kullanabilir. Bu kod örneğinde, mevcut bir 3D sahnede (10,10,10) konumunda, render için başlangıç noktasına bakan bir kamera oluşturuyoruz.

Render seçenekleri arka plan rengini RGB bileşenleri 0..1 aralığında bir `Vector3` olarak, çıktı boyutunu bir `Vector2` olarak ve görüntü formatını `"png"` gibi bir dizi olarak kabul eder:

{{< highlight "python" >}}
from aspose.threed import ImageRenderOptions, Scene
from aspose.threed.entities import Camera
from aspose.threed.utilities import Vector2, Vector3

# Load scene from file
scene = Scene.from_file("camera.usdz")
# Create a camera at (10,10,10) and look at the origin point for rendering,
# It must be attached to the scene before render
camera = Camera()
scene.root_node.create_child_node("camera", camera)
camera.parent_node.transform.translation = Vector3(10.0, 10.0, 10.0)
camera.look_at = Vector3(0.0, 0.0, 0.0)
# Specify the image render option
opt = ImageRenderOptions()
# Set the background color, RGB components in the 0..1 range
opt.background_color = Vector3(0.941, 0.973, 1.0)
# Tells renderer where the it can find textures
opt.asset_directories.append("textures")
# Turn on shadow
opt.enable_shadows = True
# Render the scene in given camera's perspective into specified png file with size 1024x1024
scene.render(camera, "Render3DModelImageFromCamera.png", Vector2(1024.0, 1024.0), "png", opt)
{{< /highlight >}}

Diske dokunmadan render edilen görüntüyü son işlemek veya gömmek için, dosya yerine bellek içi bir `TextureData`'ya da render edebilirsiniz:

{{< highlight "python" >}}
from aspose.threed.render import PixelFormat, TextureData

# Render into a TextureData with the R8G8B8A8 pixel format
bitmap = TextureData(1024, 1024, PixelFormat.R8G8B8A8)
scene.render(camera, bitmap, opt)
{{< /highlight >}}

{{% alert color="primary" %}}

Render işlemi Vulkan grafik API'sini kullanır — render işleminin çalıştırıldığı makinede çalışan bir Vulkan sürücüsü bulunmalıdır.

{{% /alert %}}
