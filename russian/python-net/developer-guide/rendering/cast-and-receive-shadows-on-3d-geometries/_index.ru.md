---
title: Бросайте и получайте тени на геометрии 3D
type: docs
weight: 10
url: /ru/python-net/cast-and-receive-shadows-on-3d-geometries/
description: Как правило, некоторые форматы файлов 3D могут хранить настройки, связанные с тенью, в геометрии, например FBX. Используя Aspose.3D for Python via .NET, разработчики могут визуализировать изображение, отображая тени с точки зрения источника света. Качество изображения зависит от источника света, угла возвышения и расстояния между камерой и геометрическими объектами.
---
{{% alert color="warning" %}}

**Ограничение Python-wheel:** рендеринг в файл изображения требует нативной `libSkiaSharp`, которую Linux-версия Python-wheel сейчас не поставляет — последний шаг кодирования изображения завершается с `DllNotFoundException` (см. примечание на странице [данные пикселей](/3d/python-net/access-pixel-data-in-texturedata/)). Рендеринг в `TextureData` по пути в памяти работает.

{{% /alert %}}

{{% alert color="primary" %}}

Как правило, некоторые форматы файлов 3D могут хранить настройки, связанные с тенью, в геометрии, например FBX. Используя [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/), разработчики могут визуализировать изображение, отображая тени с точки зрения источника света. Качество изображения зависит от источника света, угла возвышения и расстояния между камерой и геометрическими объектами.

{{% /alert %}}
##  **В ролях и получайте тень**
По умолчанию все объекты в сцене отбрасывают тени от источника света. Разработчики также могут получать тени на основе каждого объекта на поверхности объекта. Этот пример кода показывает, как установить положение света и объектов камеры. Он также создает плоскость и размещает три объекта с разными цветами и настройками теней.

Все геометрии имеют `cast_shadows = True` и `receive_shadows = True`, тени красного ящика и тора, наложенные на плоскость, красный ящик не будет получать тени, а синий блок не будет отбрасывать тени.
###  **Образец программирования**
Этот пример кода отбрасывает и получает тени на геометрии 3D.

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


**Результат Render**

! [Для: имаге_альт_текст](cast-and-receive-shadows-on-3d-geometries_1.png)
