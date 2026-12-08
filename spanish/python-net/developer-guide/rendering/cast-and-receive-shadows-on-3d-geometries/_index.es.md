---
title: Reparto y recepción de sombras en geometrías 3D
type: docs
weight: 10
url: /es/python-net/cast-and-receive-shadows-on-3d-geometries/
description: En general, algunos formatos de archivo 3D pueden almacenar configuraciones relacionadas con la sombra en geometría como FBX. Usando Aspose.3D for Python via .NET, los desarrolladores pueden renderizar una imagen mapeando sombras desde el punto de vista de una fuente de luz. La calidad de la imagen depende de la fuente de luz, el ángulo de elevación y la distancia entre la cámara y los objetos geométricos.
---
{{% alert color="warning" %}}

**Limitación de la rueda de Python:** renderizar a un archivo de imagen necesita la `libSkiaSharp` nativa, que la rueda de Python para Linux no incluye actualmente — el último paso de codificación de la imagen falla con `DllNotFoundException` (vea la nota de la página [datos de píxeles](/3d/python-net/access-pixel-data-in-texturedata/)). Renderizar a una `TextureData` funciona por la ruta en memoria.

{{% /alert %}}

{{% alert color="primary" %}}

En general, algunos formatos de archivo 3D pueden almacenar configuraciones relacionadas con la sombra en geometría como FBX. Usando [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/), los desarrolladores pueden renderizar una imagen mapeando sombras desde el punto de vista de una fuente de luz. La calidad de la imagen depende de la fuente de luz, el ángulo de elevación y la distancia entre la cámara y los objetos geométricos.

{{% /alert %}}
##  **Reparto y recepción de sombra**
Por defecto, todos los objetos de la escena proyectan sombras desde una fuente de luz. Los desarrolladores también pueden recibir sombras por objeto en la superficie del objeto. Este ejemplo de código revela cómo establecer la posición de la luz y los objetos de la cámara. También crea un plano y coloca tres objetos con diferentes colores y configuraciones de sombra.

Todas las geometrías tienen `cast_shadows = True` y `receive_shadows = True`, las sombras de la caja roja y el toro se proyectan en el plano, la caja roja no recibirá sombras y la caja azul no proyectará sombras.
###  **Muestra de programación**
Este ejemplo de código proyecta y recibe sombras en geometrías 3D.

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


**Resultado de renderizado**

¡! [Todo: image_alt_text](cast-and-receive-shadows-on-3d-geometries_1.png)
