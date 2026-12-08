---
title: إضافة خاصية الرسوم المتحركة وإعداد الكاميرا المستهدفة في مستند 3D
type: docs
weight: 10
url: /ar/python-net/add-animation-property-and-setup-target-camera-in-3d-document/
description: في Aspose.3D ، الرسوم المتحركة للكائن هي في الواقع رسوم متحركة بإطار رئيسي يتم حركتها على الخصائص. لتنشيط الخصائص ، تحتاج إلى مثيل انحناء يحدد مكونات خاصية إلى منحنيات مختلفة ، على سبيل المثال ، يمكن أن تحتوي خاصية Vector3 على 3 مكونات X/Y/Z ، والتي ستضع ثلاث قنوات في رسم الخرائط المنحنية ، يمكن أن تحتوي كل قناة على مجموعة من المنحنيات.
---
##  **إضافة خاصية الرسوم المتحركة في مستند 3D**
يدعم Aspose.3D for Python via .NET عرض مشهد متحرك. تشرح هذه المقالة المتطلبات الأساسية لنقل كائن ما.
###  **Sition ove sition sition sition**
{{% alert color="primary" %}}

كائن الفئة [`Mesh`](https://reference.aspose.com/3d/net/aspose.threed.entities/mesh) قيد الاستخدام في الرمز. يمكننا [إنشاء كائن فئة Mesh كما روى هناك](/3d/ar/net/create-and-read-an-existing-3d-scene/) ويجب أن نتحرك خاصية الترجمة المحلية للعقدة أيضًا: [Aدينغ رانسوفورميشن إلى oode](/3d/ar/net/adding-transformation-to-the-node/).

{{% /alert %}}

In Aspose.3D, object animation is actually key-frame animation that animates on properties. To animate properties, you need a `CurveMapping` instance which maps components of a property to different curves, for example, a `Vector3` property can have 3 components `X`/`Y`/`Z`, which will set up three channels in `CurveMapping`, every channel can have a set of `Curve`.

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.animation import BindPoint, KeyframeSequence, Interpolation
from aspose.threed.entities import Box

# Initialize scene object
scene = Scene()

# Create a cube node
mesh = Box().to_mesh()
cube1 = scene.root_node.create_child_node("cube1", mesh)

# Find translation property on node's transform object
translation = cube1.transform.find_property("Translation")

# Create a bind point based on translation property
bind_point = BindPoint(scene, translation)

# Create the animation curve on X component of the translation
keyframes = KeyframeSequence()
# Move node's translation X to 10 at 0 sec using bezier interpolation
keyframes.add(0.0, 10.0, Interpolation.BEZIER)
# Move node's translation X to 20 at 3 sec
keyframes.add(3.0, 20.0, Interpolation.BEZIER)
# Move node's translation X to 30 at 5 sec
keyframes.add(5.0, 30.0, Interpolation.LINEAR)
bind_point.bind_keyframe_sequence("X", keyframes)

# Create the animation curve on Z component of the translation
keyframes = KeyframeSequence()
# Move node's translation Z to 10 at 0 sec using bezier interpolation
keyframes.add(0.0, 10.0, Interpolation.BEZIER)
# Move node's translation Z to -10 at 3 sec
keyframes.add(3.0, -10.0, Interpolation.BEZIER)
# Move node's translation Z to 0 at 5 sec
keyframes.add(5.0, 0.0, Interpolation.LINEAR)
bind_point.bind_keyframe_sequence("Z", keyframes)

# Save 3D scene in the supported file formats
scene.save("PropertyToDocument.fbx")
{{< /highlight >}}
##  **إعداد الكاميرا المستهدفة في ملف 3D**
يعرض Aspose.3D for Python via .NET إعداد الكاميرا المستهدفة في ملف 3D. في بعض تنسيقات الملفات ، يدعم الضوء/الكاميرا الهدف ، مما يسمح للضوء/الكاميرا دائمًا بمواجهة عقدة محددة ، وهذا مفيد في الرسوم المتحركة.

{{% alert color="primary" %}}

يتم استخدام فئات [`Scene`](https://reference.aspose.com/3d/net/aspose.threed/scene) و [`Camera`](https://reference.aspose.com/3d/net/aspose.threed.entities/camera) و [`Node`](https://reference.aspose.com/3d/net/aspose.threed/node) و [`Transform`](https://reference.aspose.com/3d/net/aspose.threed/transform) في الرمز. لحفظ مشهد ، يتم استخدام طريقة [`Scene.Save`](https://reference.aspose.com/3d/net/aspose.threed/scene/methods/save) ، وهي تقبل اسم ملف بمسار كامل ومعلمة [`FileFormat`](https://reference.aspose.com/3d/net/aspose.threed/fileformat).

{{% /alert %}}

في المثال أدناه ، تم إعداد الهدف والكاميرا في ملف 3D:

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Camera
from aspose.threed.utilities import Vector3

# Initialize scene object
scene = Scene()
# Get a child node object
camera = Camera()
camera_node = scene.root_node.create_child_node("camera", camera)
# Set camera node translation
camera_node.transform.translation = Vector3(100.0, 20.0, 0.0)
# Setup the target the camera always looks at
camera.target = scene.root_node.create_child_node("target")
# Save the scene
scene.save("camera-test.3ds")
{{< /highlight >}}
