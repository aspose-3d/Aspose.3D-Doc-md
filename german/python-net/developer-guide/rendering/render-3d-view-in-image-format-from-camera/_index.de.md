---
title: "3D-Ansicht im Bildformat von der Kamera rendern"
type: docs
weight: 50
url: /de/python-net/render-3d-view-in-image-format-from-camera/
description: "Mit Aspose.3D for Python via .NET können Entwickler ein Bild rendern, um eine realistische Darstellung des 3D-Modells zu sehen – mit oder ohne erweiterten Hintergrund, Texturen und Schatten – und die Bildgröße anpassen."
---

{{% alert color="warning" %}}

**Einschränkung des Python-Rads:** Das Rendern in eine Bilddatei benötigt das native `libSkiaSharp`, das das Linux-Python-Rad derzeit nicht mitliefert — der letzte Bildcodierungsschritt schlägt mit `DllNotFoundException` fehl (siehe die Notiz auf der Seite [Pixel-Daten](/3d/de/python-net/access-pixel-data-in-texturedata/)). Das Rendern in eine `TextureData` funktioniert über den Speicherpfad.

{{% /alert %}}

{{% alert color="primary" %}}

Mit [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) können Entwickler ein Bild rendern, um eine realistische Darstellung des 3D-Modells zu sehen — mit oder ohne erweiterten Hintergrund, Texturen und Schatten — und die Bildgröße anpassen.

{{% /alert %}}
##  **Ein Foto des 3D-Modells von der Kamera aufnehmen**
Die von der Klasse [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) bereitgestellte Methode `render` kann verwendet werden, um ein Foto aus der aktiven Kamera aufzunehmen. Entwickler können die Kamera auch auf verschiedene Arten in der Szene navigieren und positionieren. In diesem Codebeispiel erstellen wir eine Kamera an der Position (10,10,10) in einer vorhandenen 3D-Szene, die für das Rendern auf den Ursprungspunkt gerichtet ist.

Die Renderoptionen nehmen die Hintergrundfarbe als `Vector3` mit RGB-Komponenten im Bereich 0..1, die Ausgabegröße als `Vector2` und das Bildformat als Zeichenfolge wie `"png"` entgegen:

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

Sie können auch in eine `TextureData` im Arbeitsspeicher statt in eine Datei rendern — so lässt sich das gerenderte Bild nachbearbeiten oder einbetten, ohne den Datenträger zu berühren:

{{< highlight "python" >}}
from aspose.threed.render import PixelFormat, TextureData

# Render into a TextureData with the R8G8B8A8 pixel format
bitmap = TextureData(1024, 1024, PixelFormat.R8G8B8A8)
scene.render(camera, bitmap, opt)
{{< /highlight >}}

{{% alert color="primary" %}}

Das Rendern verwendet die Grafikschnittstelle Vulkan — auf dem Rechner, auf dem das Rendern ausgeführt wird, muss ein funktionierender Vulkan-Treiber verfügbar sein.

{{% /alert %}}
