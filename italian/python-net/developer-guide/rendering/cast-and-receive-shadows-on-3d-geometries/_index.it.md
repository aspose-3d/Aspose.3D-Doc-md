---
title: Lanciare e ricevere ombre su 3D geometrie
type: docs
weight: 10
url: /it/python-net/cast-and-receive-shadows-on-3d-geometries/
description: In generale, alcuni formati di file 3D possono memorizzare le impostazioni relative alle ombre in geometria come FBX. Utilizzando Aspose.3D for Python via .NET, gli sviluppatori possono eseguire il rendering di un'immagine mappando le ombre dal punto di vista di una sorgente luminosa. La qualità dell'immagine dipende dalla sorgente luminosa, dall'angolo di elevazione e dalla distanza tra la fotocamera e gli oggetti geometrici.
---
{{% alert color="warning" %}}

**Limitazione della wheel Python:** il rendering su un file immagine richiede la `libSkiaSharp` nativa, che la wheel Python per Linux attualmente non include — l'ultimo passaggio di codifica dell'immagine fallisce con `DllNotFoundException` (vedi la nota nella pagina [dati dei pixel](/3d/python-net/access-pixel-data-in-texturedata/)). Il rendering in una `TextureData` funziona tramite il percorso in memoria.

{{% /alert %}}

{{% alert color="primary" %}}

In generale, alcuni formati di file 3D possono memorizzare le impostazioni relative alle ombre in geometria come FBX. Utilizzando [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/), gli sviluppatori possono eseguire il rendering di un'immagine mappando le ombre dal punto di vista di una sorgente luminosa. La qualità dell'immagine dipende dalla sorgente luminosa, dall'angolo di elevazione e dalla distanza tra la fotocamera e gli oggetti geometrici.

{{% /alert %}}
##  **Trasmetti e ricevi l'ombra**
Per impostazione predefinita, tutti gli oggetti nella scena proiettano ombre da una sorgente luminosa. Gli sviluppatori possono anche ricevere ombre su base per oggetto nella superficie dell'oggetto. Questo esempio di codice rivela come impostare la posizione della luce e degli oggetti della fotocamera. Crea anche un piano e posiziona tre oggetti con diversi colori e impostazioni dell'ombra.

Tutte le geometrie hanno `cast_shadows = True` e `receive_shadows = True`, le ombre della scatola rossa e del toro gettate sull'aereo, la scatola rossa non riceverà ombre e la scatola blu non proietterà ombre.
###  **Campione di programmazione**
Questo esempio di codice proietta e riceve ombre su geometrie 3D.

{{< highlight "python" >}}
from aspose.threed import Scene, ImageRenderOptions
from aspose.threed.entities import Camera, Light, Mesh, Plane, Torus, Box
from aspose.threed.shading import PhongMaterial
from aspose.threed.utilities import Vector2, Vector3

scene = Scene()
camera = Camera()
camera.near_plane = 0.1
scene.root_node.create_child_node("camera", camera)
light = Light()
light.near_plane = 0.1
light.cast_shadows = True
light.color = Vector3(1.0, 1.0, 1.0)
light_node = scene.root_node.create_child_node("light", light)
light_node.transform.translation = Vector3(9.4785, 5.0, 3.18)
light.look_at = Vector3(0.0, 0.0, 0.0)
light.falloff = 90.0

# Create a plane
plane_material = PhongMaterial()
plane_material.diffuse_color = Vector3(1.0, 0.549, 0.039)
plane = scene.root_node.create_child_node("plane", Plane(20.0, 20.0))
plane.material = plane_material
plane.transform.translation = Vector3(0.0, 0.0, 0.0)

# Create a torus for casting shadows
torus_material = PhongMaterial()
torus_material.diffuse_color = Vector3(1.0, 0.973, 0.863)
torus_mesh = Torus().to_mesh()
torus = scene.root_node.create_child_node("torus", torus_mesh)
torus.material = torus_material
torus.transform.translation = Vector3(2.0, 1.0, 1.0)

# Create a blue box that won't cast shadows
blue_material = PhongMaterial()
blue_material.diffuse_color = Vector3(0.0, 0.0, 1.0)
blue_mesh = Box().to_mesh()
blue_mesh.cast_shadows = False
blue_box = scene.root_node.create_child_node("blue box", blue_mesh)
blue_box.material = blue_material
blue_box.transform.translation = Vector3(2.0, 1.0, -1.0)

# Create a red box that won't receive shadows but casts them
red_material = PhongMaterial()
red_material.diffuse_color = Vector3(1.0, 0.0, 0.0)
red_mesh = Box().to_mesh()
red_mesh.receive_shadows = False
red_box = scene.root_node.create_child_node("red box", red_mesh)
red_box.material = red_material
red_box.transform.translation = Vector3(-2.0, 1.0, 1.0)

camera.parent_node.transform.translation = Vector3(10.0, 10.0, 10.0)
camera.look_at = Vector3(0.0, 0.0, 0.0)
opt = ImageRenderOptions()
opt.enable_shadows = True
# Render the scene into an image with shadows enabled
scene.render(camera, "CastAndReceiveShadow_out.png", Vector2(1024.0, 1024.0), "png", opt)
{{< /highlight >}}


**Risultato di rendering**

! [Todo: image_alt_text](cast-and-receive-shadows-on-3d-geometries_1.png)
