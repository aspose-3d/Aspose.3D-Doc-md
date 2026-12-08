---
title: "Рендеринг 3D-вида в формате изображения с камеры"
type: docs
weight: 50
url: /ru/python-net/render-3d-view-in-image-format-from-camera/
description: "Используя Aspose.3D for Python via .NET, разработчики могут рендерить изображение, чтобы увидеть реалистичную картинку 3D-модели — с расширенным фоном, текстурами и тенями или без них, а также настраивать размер изображения."
---

{{% alert color="warning" %}}

**Ограничение Python-wheel:** рендеринг в файл изображения требует нативной `libSkiaSharp`, которую Linux-версия Python-wheel сейчас не поставляет — последний шаг кодирования изображения завершается с `DllNotFoundException` (см. примечание на странице [данные пикселей](/3d/ru/python-net/access-pixel-data-in-texturedata/)). Рендеринг в `TextureData` по пути в памяти работает.

{{% /alert %}}

{{% alert color="primary" %}}

Используя [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/), разработчики могут рендерить изображение, чтобы увидеть реалистичную картинку 3D-модели — с расширенным фоном, текстурами и тенями или без них, а также настраивать размер изображения.

{{% /alert %}}
##  **Снимок 3D-модели с камеры**
Метод `render`, предоставляемый классом [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene), позволяет сделать снимок с активной камеры. Разработчики могут также использовать несколько различных способов навигации и позиционирования камеры в сцене. В этом примере кода мы создаем камеру в позиции (10,10,10) в существующей 3D-сцене, направленной на точку начала координат для рендеринга.

Параметры рендеринга принимают цвет фона как `Vector3` с компонентами RGB в диапазоне 0..1, размер вывода как `Vector2` и формат изображения как строку вроде `"png"`:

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

Вы также можете выполнить рендеринг в находящиеся в памяти `TextureData` вместо файла — это позволяет пост-обрабатывать или встраивать отрендеренное изображение, не обращаясь к диску:

{{< highlight "python" >}}
from aspose.threed.render import PixelFormat, TextureData

# Render into a TextureData with the R8G8B8A8 pixel format
bitmap = TextureData(1024, 1024, PixelFormat.R8G8B8A8)
scene.render(camera, bitmap, opt)
{{< /highlight >}}

{{% alert color="primary" %}}

Рендеринг использует графический API Vulkan — на машине, где выполняется рендеринг, должен быть доступен работающий драйвер Vulkan.

{{% /alert %}}
