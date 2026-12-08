---
title: "عرض مشهد ثلاثي الأبعاد بصيغة صورة من الكاميرا"
type: docs
weight: 50
url: /ar/python-net/render-3d-view-in-image-format-from-camera/
description: "باستخدام Aspose.3D for Python via .NET يمكن للمطورين عرض صورة لرؤية صورة واقعية للنموذج ثلاثي الأبعاد، مع الخلفية المحسّنة والأنسجة والظلال أو بدونها، كما يمكنهم ضبط حجم الصورة."
---

{{% alert color="warning" %}}

**قيد حزمة Python:** يتطلب العرض إلى ملف صورة المكتبة الأصلية `libSkiaSharp`، التي لا تتضمنها حزمة Python على Linux حاليًا — تفشل خطوة ترميز الصورة الأخيرة بخطأ `DllNotFoundException` (انظر ملاحظة صفحة [بيانات البكسل](/3d/ar/python-net/access-pixel-data-in-texturedata/)). العرض إلى `TextureData` عبر المسار داخل الذاكرة يعمل.

{{% /alert %}}

{{% alert color="primary" %}}

باستخدام [Aspose.3D for Python via .NET](https://products.aspose.com/3d/python-net/) يمكن للمطورين عرض صورة لرؤية صورة واقعية للنموذج ثلاثي الأبعاد، مع الخلفية المحسّنة والأنسجة والظلال أو بدونها، كما يمكنهم ضبط حجم الصورة.

{{% /alert %}}
##  **التقاط صورة للنموذج ثلاثي الأبعاد من الكاميرا**
يمكن استخدام التابع `render` الذي تكشفه الفئة [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) لالتقاط صورة من الكاميرا النشطة. يمكن للمطورين أيضًا استخدام عدة طرق مختلفة للتنقل ووضع الكاميرا في المشهد. في هذا المثال ننشئ كاميرا في الموضع (10,10,10) داخل مشهد ثلاثي الأبعاد موجود ووجهناها إلى نقطة الأصل للعرض.

تقبل خيارات العرض لون الخلفية كـ `Vector3` بمكونات RGB في النطاق 0..1، وحجم المخرجات كـ `Vector2`، وصيغة الصورة كسلسلة مثل `"png"`:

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

يمكنك أيضًا العرض إلى `TextureData` داخل الذاكرة بدلًا من ملف، مما يتيح معالجة الصورة المعروضة لاحقًا أو تضمينها دون لمس القرص:

{{< highlight "python" >}}
from aspose.threed.render import PixelFormat, TextureData

# Render into a TextureData with the R8G8B8A8 pixel format
bitmap = TextureData(1024, 1024, PixelFormat.R8G8B8A8)
scene.render(camera, bitmap, opt)
{{< /highlight >}}

{{% alert color="primary" %}}

يستخدم العرض واجهة الرسومات Vulkan، ويجب أن يكون برنامج تشغيل Vulkan عاملًا متاحًا على الجهاز الذي يُنفَّذ فيه العرض.

{{% /alert %}}
