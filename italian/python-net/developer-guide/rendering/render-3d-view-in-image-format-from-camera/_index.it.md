---
title: "Renderizzare una vista 3D in formato immagine dalla camera"
type: docs
weight: 50
url: /it/python-net/render-3d-view-in-image-format-from-camera/
description: "Usando Aspose.3D for Python via .NET, gli sviluppatori possono renderizzare un'immagine per vedere un'immagine realistica del modello 3D — con o senza sfondo migliorato, texture e ombre — e regolare la dimensione dell'immagine."
---

{{% alert color="warning" %}}

**Limitazione della wheel Python:** il rendering su un file immagine richiede la `libSkiaSharp` nativa, che la wheel Python per Linux attualmente non include — l'ultimo passaggio di codifica dell'immagine fallisce con `DllNotFoundException` (vedi la nota nella pagina [dati dei pixel](/3d/it/python-net/access-pixel-data-in-texturedata/)). Il rendering in una `TextureData` funziona tramite il percorso in memoria.

{{% /alert %}}

{{% alert color="primary" %}}

Usando [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/), gli sviluppatori possono renderizzare un'immagine per vedere un'immagine realistica del modello 3D — con o senza sfondo migliorato, texture e ombre — e regolare la dimensione dell'immagine.

{{% /alert %}}
##  **Scattare una foto del modello 3D dalla camera**
Il metodo `render` esposto dalla classe [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) può essere usato per scattare una foto dalla camera attiva. Gli sviluppatori possono anche usare diversi modi per navigare e posizionare la camera nella scena. In questo esempio di codice creiamo una camera nella posizione (10,10,10) in una scena 3D esistente, rivolta verso il punto di origine per il rendering.

Le opzioni di rendering accettano il colore di sfondo come `Vector3` con componenti RGB nell'intervallo 0..1, la dimensione di output come `Vector2` e il formato immagine come stringa come `"png"`:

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

Puoi anche eseguire il rendering in una `TextureData` in memoria invece che su file, permettendo di post-elaborare o incorporare l'immagine renderizzata senza toccare il disco:

{{< highlight "python" >}}
from aspose.threed.render import PixelFormat, TextureData

# Render into a TextureData with the R8G8B8A8 pixel format
bitmap = TextureData(1024, 1024, PixelFormat.R8G8B8A8)
scene.render(camera, bitmap, opt)
{{< /highlight >}}

{{% alert color="primary" %}}

Il rendering utilizza l'API grafica Vulkan — sulla macchina dove viene eseguito il rendering deve essere disponibile un driver Vulkan funzionante.

{{% /alert %}}
