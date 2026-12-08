---
title: 从相机以图像格式渲染 3D 视图
type: docs
weight: 50
url: /zh/python-net/render-3d-view-in-image-format-from-camera/
description: "使用 Aspose.3D for Python via .NET,开发人员可以渲染图像以查看 3D 模型的逼真图像,具有或不具有增强的背景、纹理、阴影,还可以调整图像大小。"
---

{{% alert color="warning" %}}

**Python wheel 限制:**渲染到图像文件需要原生 `libSkiaSharp`,Linux Python wheel 目前不包含它——最后的图像编码步骤会以 `DllNotFoundException` 失败(参见[像素数据](/3d/zh/python-net/access-pixel-data-in-texturedata/)页面的说明)。渲染到 `TextureData` 的内存路径可用。

{{% /alert %}}

{{% alert color="primary" %}}

使用 [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/),开发人员可以渲染图像以查看 3D 模型的逼真图像,具有或不具有增强的背景、纹理、阴影,还可以调整图像大小。

{{% /alert %}}
##  **从相机拍摄 3D 模型的照片**
[`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) 类公开的 `render` 方法可用于从活动相机拍摄图片。开发人员还可以使用几种不同的方式在场景中导航和定位相机。在这个代码示例中,我们在现有的 3D 场景中的位置 (10,10,10) 处创建一个相机,并查看渲染的原点。

渲染选项以 `Vector3` 形式接受背景色(RGB 分量在 0..1 范围内)、以 `Vector2` 形式接受输出尺寸,以及接受像 `"png"` 这样的字符串图像格式:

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

您也可以渲染到内存中的 `TextureData` 而不是文件,这样无需接触磁盘即可对渲染的图像进行后处理或嵌入:

{{< highlight "python" >}}
from aspose.threed.render import PixelFormat, TextureData

# Render into a TextureData with the R8G8B8A8 pixel format
bitmap = TextureData(1024, 1024, PixelFormat.R8G8B8A8)
scene.render(camera, bitmap, opt)
{{< /highlight >}}

{{% alert color="primary" %}}

渲染使用 Vulkan 图形 API,运行渲染的机器上必须有可用的 Vulkan 驱动。

{{% /alert %}}
