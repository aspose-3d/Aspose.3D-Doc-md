---
title: يلقي الظلال ويتلقيها على أشكال أشكال حرف 3D
type: docs
weight: 10
url: /ar/python-net/cast-and-receive-shadows-on-3d-geometries/
description: بشكل عام ، يمكن لبعض تنسيقات الملفات 3D تخزين الإعدادات المتعلقة بالظل في الهندسة مثل FBX. باستخدام Aspose.3D for Python via .NET ، يمكن للمطورين عرض صورة عن طريق تعيين الظلال من وجهة نظر مصدر الضوء. تعتمد جودة الصورة على مصدر الضوء وزاوية الارتفاع والمسافة بين الكاميرا والكائنات الهندسية.
---
{{% alert color="warning" %}}

**قيد حزمة Python:** يتطلب العرض إلى ملف صورة المكتبة الأصلية `libSkiaSharp`، التي لا تتضمنها حزمة Python على Linux حاليًا — تفشل خطوة ترميز الصورة الأخيرة بخطأ `DllNotFoundException` (انظر ملاحظة صفحة [بيانات البكسل](/3d/python-net/access-pixel-data-in-texturedata/)). العرض إلى `TextureData` عبر المسار داخل الذاكرة يعمل.

{{% /alert %}}

{{% alert color="primary" %}}

بشكل عام ، يمكن لبعض تنسيقات الملفات 3D تخزين الإعدادات المتعلقة بالظل في الهندسة مثل FBX. باستخدام [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) ، يمكن للمطورين عرض صورة عن طريق تعيين الظلال من وجهة نظر مصدر الضوء. تعتمد جودة الصورة على مصدر الضوء وزاوية الارتفاع والمسافة بين الكاميرا والكائنات الهندسية.

{{% /alert %}}
##  **Cast و ecechadow hadow**
By الافتراضي ، كل الكائنات في المشهد يلقي الظلال من مصدر الضوء. قد تتلقى أيضا الظلال على أساس كل كائن في سطح الكائن. Tمثال له رمز يكشف كيفية تعيين موقف الأشياء الخفيفة والكاميرا. It أيضا يخلق طائرة ويضع ثلاثة كائنات بألوان مختلفة وإعدادات الظل.

تحتوي جميع الأشكال الجندرية على `cast_shadows = True` و `receive_shadows = True` ، وظلال الصندوق الأحمر والنتوء المصبوب على الطائرة ، ولن يتلقى الصندوق الأحمر ظلالًا ولن يلقي الصندوق الأزرق ظلالًا.
###  **Pروغرامينغ ple وافرة**
هذا المثال البرمجي يلقي الظلال ويتلقى الظلال على 3D geumetries.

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


**Render R**

! [Todo: image_ altttext](cast-and-receive-shadows-on-3d-geometries_1.png)
