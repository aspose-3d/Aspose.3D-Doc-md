---
title: "Rendera en 3D-vy i bildformat från kameran"
type: docs
weight: 50
url: /sv/python-net/render-3d-view-in-image-format-from-camera/
description: "Med Aspose.3D for Python via .NET kan utvecklare rendera en bild för att se en verklighetstrogen bild av 3D-modellen — med eller utan förbättrad bakgrund, texturer och skuggor — och även justera bildstorleken."
---

{{% alert color="warning" %}}

**Begränsning i Python-hjulet:** rendering till en bildfil kräver den nativa `libSkiaSharp`, som Linux-Python-hjulet för närvarande inte levererar — det sista bildkodningssteget misslyckas med `DllNotFoundException` (se noteringen på sidan [pixeldata](/3d/sv/python-net/access-pixel-data-in-texturedata/)). Rendering till en `TextureData` fungerar via minnessökvägen.

{{% /alert %}}

{{% alert color="primary" %}}

Med [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) kan utvecklare rendera en bild för att se en verklighetstrogen bild av 3D-modellen — med eller utan förbättrad bakgrund, texturer och skuggor — och även justera bildstorleken.

{{% /alert %}}
##  **Ta ett foto av 3D-modellen från kameran**
Metoden `render` som exponeras av klassen [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) kan användas för att ta ett foto från den aktiva kameran. Utvecklare kan också använda flera olika sätt att navigera och positionera kameran i scenen. I detta kodexempel skapar vi en kamera på position (10,10,10) i en befintlig 3D-scen, riktad mot origopunkten för rendering.

Renderingsalternativen tar bakgrundsfärgen som en `Vector3` med RGB-komponenter i intervallet 0..1, utdatastorleken som en `Vector2` och bildformatet som en sträng som `"png"`:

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

Du kan också rendera till en `TextureData` i minnet i stället för till en fil, vilket låter dig efterbehandla eller bädda in den renderade bilden utan att röra disken:

{{< highlight "python" >}}
from aspose.threed.render import PixelFormat, TextureData

# Render into a TextureData with the R8G8B8A8 pixel format
bitmap = TextureData(1024, 1024, PixelFormat.R8G8B8A8)
scene.render(camera, bitmap, opt)
{{< /highlight >}}

{{% alert color="primary" %}}

Rendering använder grafik-API:et Vulkan — en fungerande Vulkan-drivrutin måste vara tillgänglig på maskinen där renderingen körs.

{{% /alert %}}
