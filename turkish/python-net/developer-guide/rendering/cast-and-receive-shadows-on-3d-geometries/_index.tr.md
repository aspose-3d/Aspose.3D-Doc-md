---
title: Cast and Receive Shadows on 3D Geometries
type: docs
weight: 10
url: /tr/python-net/cast-and-receive-shadows-on-3d-geometries/
description: Generally, some 3D file formats can store shadow related settings in geometry like FBX. Using Aspose.3D for Python via .NET, developers can render an image by mapping shadows from the viewpoint of a light source. The image quality depends on the light source, elevation angle and distance between the camera and geometric objects.
---
{{% alert color="warning" %}}

**Python wheel kısıtlaması:** bir görüntü dosyasına render işlemi, yerel `libSkiaSharp` kütüphanesine ihtiyaç duyar; Linux Python wheel'ı şu anda bunu sağlamıyor — son görüntü kodlama adımı `DllNotFoundException` ile başarısız oluyor ([piksel verileri](/3d/python-net/access-pixel-data-in-texturedata/) sayfasındaki nota bakın). Bellek içi yol üzerinden `TextureData`'ya render çalışır.

{{% /alert %}}

{{% alert color="primary" %}}

Generally, some 3D file formats can store shadow related settings in geometry like FBX. Using [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/), developers can render an image by mapping shadows from the viewpoint of a light source. The image quality depends on the light source, elevation angle and distance between the camera and geometric objects.

{{% /alert %}}
##  **Cast ve Reeve Shadow**
Varsayılan olarak, sahnedeki tüm nesneler bir ışık kaynağından gölgeler döküyor. Developers, nesne yüzeyinde nesne bazında da gölgeler alabilir. Tkod örneği, ışık ve kamera nesnelerinin konumunu nasıl ayarlayacağını gösterir. It ayrıca bir uçak oluşturur ve farklı renkler ve gölge ayarları ile üç nesne yerleştirir.

All geometries has `cast_shadows = True` and `receive_shadows = True`, the shadows of red box and torus casted to the plane, the red box won't receive shadows and blue box won't cast shadows.
###  **Programming ample ample**
This code example casts and Receives shadows on 3D geometries.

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


**Render esuesult**

! [Todo: image_alt_text](cast-and-receive-shadows-on-3d-geometries_1.png)
