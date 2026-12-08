---
title: "Renderizar una vista 3D en formato de imagen desde la cámara"
type: docs
weight: 50
url: /es/python-net/render-3d-view-in-image-format-from-camera/
description: "Usando Aspose.3D for Python via .NET, los desarrolladores pueden renderizar una imagen para ver una imagen realista del modelo 3D — con o sin el fondo mejorado, texturas y sombras — y también ajustar el tamaño de la imagen."
---

{{% alert color="warning" %}}

**Limitación de la rueda de Python:** renderizar a un archivo de imagen necesita la `libSkiaSharp` nativa, que la rueda de Python para Linux no incluye actualmente — el último paso de codificación de la imagen falla con `DllNotFoundException` (vea la nota de la página [datos de píxeles](/3d/es/python-net/access-pixel-data-in-texturedata/)). Renderizar a una `TextureData` funciona por la ruta en memoria.

{{% /alert %}}

{{% alert color="primary" %}}

Usando [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/), los desarrolladores pueden renderizar una imagen para ver una imagen realista del modelo 3D — con o sin el fondo mejorado, texturas y sombras — y también ajustar el tamaño de la imagen.

{{% /alert %}}
##  **Tomar una foto del modelo 3D desde la cámara**
El método `render` expuesto por la clase [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) puede usarse para tomar una foto desde la cámara activa. Los desarrolladores también pueden usar varias formas diferentes de navegar y posicionar la cámara en la escena. En este ejemplo de código, creamos una cámara en la posición (10,10,10) en una escena 3D existente, orientada hacia el punto de origen para el renderizado.

Las opciones de renderizado aceptan el color de fondo como un `Vector3` con componentes RGB en el rango 0..1, el tamaño de salida como un `Vector2` y el formato de imagen como una cadena como `"png"`:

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

También puede renderizar a una `TextureData` en memoria en lugar de a un archivo, lo que permite postprocesar o incrustar la imagen renderizada sin tocar el disco:

{{< highlight "python" >}}
from aspose.threed.render import PixelFormat, TextureData

# Render into a TextureData with the R8G8B8A8 pixel format
bitmap = TextureData(1024, 1024, PixelFormat.R8G8B8A8)
scene.render(camera, bitmap, opt)
{{< /highlight >}}

{{% alert color="primary" %}}

El renderizado usa la API gráfica Vulkan — en la máquina donde se ejecuta el renderizado debe haber un controlador Vulkan funcional disponible.

{{% /alert %}}
