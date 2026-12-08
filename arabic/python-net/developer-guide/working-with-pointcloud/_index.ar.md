---
title: "العمل مع PointCloud"
type: docs
weight: 150
url: /ar/python-net/working-with-pointcloud/
description: "يتيح Aspose.3D for Python via .NET ترميز وفك ترميز الشبكات وسحب النقاط باستخدام Google Draco وملفات PLY، وتحويل شبكة إلى سحابة نقاط، وتصدير مشهد ثلاثي الأبعاد كامل كسحابة نقاط."
---

# **العمل مع PointCloud**

تخزّن سحابة النقاط مواقع ثلاثية الأبعاد دون أي طوبولوجيا — لا حواف ولا أوجه، فقط نقاط. تمثّلها Aspose.3D بكيان `PointCloud` (فئة فرعية من `Geometry` تحمل نقاط التحكم وعناصر الرؤوس فقط)، ويمكنها توليدها وقراءتها عبر صيغتي Google Draco وPLY.

يعمل `FileFormat.DRACO` و`FileFormat.PLY` مباشرة على الكيان، لذا يمكن ترميز شبكة أو فك ترميزها دون بناء `Scene`.

## **ترميز شبكة في ملف Draco**

يترمّز هذا المثال شبكة كرة مباشرة في ملف Draco دون بناء مشهد:

{{< highlight "python" >}}
from aspose.threed import FileFormat
from aspose.threed.entities import Sphere
from aspose.threed.formats import DracoSaveOptions

FileFormat.DRACO.encode(Sphere(), "Sphere.drc", DracoSaveOptions())
{{< /highlight >}}

## **فك ترميز شبكة من ملف Draco**

يفكّ هذا المثال ترميز شبكة من ملف Draco مباشرة دون بناء مشهد:

{{< highlight "python" >}}
mesh = FileFormat.DRACO.decode("Sphere.drc")
{{< /highlight >}}

يعيد فك الترميز دائمًا `Mesh` — بما في ذلك ملفات Draco المكتوبة كسحب نقاط، لذا لا تعامل النتيجة على أنها `PointCloud`.

## **ترميز شبكة كسحابة نقاط في Draco**

اضبط علم `point_cloud` على `DracoSaveOptions` لأخذ عينات من سطح الكيان وكتابة النتيجة كسحابة نقاط:

{{< highlight "python" >}}
opt = DracoSaveOptions()
opt.point_cloud = True
FileFormat.DRACO.encode(Sphere(), "SpherePointCloud.drc", opt)
{{< /highlight >}}

## **ترميز شبكة في ملف PLY**

{{< highlight "python" >}}
from aspose.threed.formats import PlySaveOptions

FileFormat.PLY.encode(Sphere(), "Sphere.ply", PlySaveOptions())
{{< /highlight >}}

## **فك ترميز شبكة من ملف PLY**

{{< highlight "python" >}}
mesh = FileFormat.PLY.decode("Sphere.ply")
{{< /highlight >}}

## **تصدير شبكة إلى PLY كسحابة نقاط**

اضبط علم `point_cloud` على `PlySaveOptions` لكتابة الكيان كسحابة نقاط بدلًا من سطح مثلث:

{{< highlight "python" >}}
opt = PlySaveOptions()
opt.point_cloud = True
FileFormat.PLY.encode(Sphere(), "SpherePointCloud.ply", opt)
{{< /highlight >}}

## **تحويل شبكة إلى سحابة نقاط**

ينشئ التابع `PointCloud.from_geometry` سحابة نقاط `PointCloud` من أي هندسة. مع وسيط الكثافة تُؤخذ عينات من مثلثات الشبكة — الكثافة هي عدد النقاط المولَّدة لكل مثلث وحدة، حيث مثلث الوحد هو المثلث صاحب أكبر مساحة في الشبكة. يحوّل هذا المثال شبكة صندوق إلى سحابة من 84 نقطة مأخوذة بالعيّنة ويصدّرها إلى OBJ كسحابة نقاط:

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Box, PointCloud
from aspose.threed.formats import ObjSaveOptions

cloud = PointCloud.from_geometry(Box(1.0, 8.0, 1.0).to_mesh(), 10)
print("Points:", len(cloud.control_points))  # 84

scene = Scene(cloud)
opt = ObjSaveOptions()
opt.point_cloud = True
scene.save("Cloud.obj", opt)
{{< /highlight >}}

## **تصدير مشهد ثلاثي الأبعاد كسحابة نقاط**

يمكن تصدير مشهد كامل كسحابة نقاط عبر خاصية `point_cloud` في `ObjSaveOptions` — يُؤخذ سطح كل كيان بالعيّنة في نقاط:

{{< highlight "python" >}}
scene = Scene(Sphere())
opt = ObjSaveOptions()
opt.point_cloud = True
scene.save("ScenePointCloud.obj", opt)
{{< /highlight >}}

## **استيراد سحابة نقاط من ملفات XYZ**

يخزّن صيغة XYZ سطر `x y z` واحدًا لكل نقطة — وهي صيغة التداول الشائعة لمسح الليزر. تحمّل Aspose.3D ملف XYZ مباشرة في كيان `PointCloud`، ويمكنها حفظه مرة أخرى:

{{< highlight "python" >}}
from aspose import pycore

# Load a point cloud from an XYZ file
scene = Scene.from_file("cloud.xyz")
cloud = pycore.as_of(scene.root_node.child_nodes[0].entity, PointCloud)
print(len(cloud.control_points), "points loaded")

# Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.save("cloud-out.xyz", FileFormat.XYZ)
{{< /highlight >}}
