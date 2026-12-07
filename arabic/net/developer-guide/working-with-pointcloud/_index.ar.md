---
title: العمل مع سحابة النقاط
type: docs
weight: 110
url: /ar/net/working-with-pointcloud/
description: "Aspose.3D for .NET يتيح ترميز وفك ترميز الشبكات وسحب النقاط باستخدام ملفات Google Draco و PLY، وتحويل شبكة إلى سحابة نقاط، وتصدير مشهد ثلاثي الأبعاد كامل كسحابة نقاط."
---

# **العمل مع سحابة النقاط**

تخزن سحابة النقاط مواضع ثلاثية الأبعاد دون أي معلومات طوبولوجية — لا حواف ولا أوجه، فقط نقاط. يمثلها Aspose.3D من خلال كيان `PointCloud` (فئة فرعية من `Geometry` تحمل نقاط التحكم وعناصر الرؤوس فقط)، ويمكن إنتاجها وقراءتها عبر تنسيقات Google Draco و PLY.

يعمل `DracoFormat` و `PlyFormat` مباشرة على الكيان، لذا يمكن ترميز الشبكة أو فك ترميزها دون بناء `Scene`.

## **ترميز شبكة إلى ملف Draco**

يوضح هذا المثال ترميز شبكة كرة مباشرة إلى ملف Draco دون بناء مشهد:

{{< highlight "csharp" >}}
FileFormat.Draco.Encode(new Sphere(), "Sphere.drc");
{{< /highlight >}}

## **فك ترميز شبكة من ملف Draco**

يوضح هذا المثال فك ترميز شبكة من ملف Draco مباشرة دون بناء مشهد:

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.Draco.Decode("Sphere.drc");
{{< /highlight >}}

يعيد فك الترميز دائماً `Mesh` — ويشمل ذلك ملفات Draco المكتوبة كسحابة نقاط، لذا لا تُحوِّل النتيجة إلى `PointCloud`.

## **ترميز شبكة كسحابة نقاط في Draco**

اضبط علم `PointCloud` في `DracoSaveOptions` لأخذ عينات من سطح الكيان وكتابة النتيجة كسحابة نقاط:

{{< highlight "csharp" >}}
DracoSaveOptions opt = new DracoSaveOptions();
opt.PointCloud = true;
FileFormat.Draco.Encode(new Sphere(), "SpherePointCloud.drc", opt);
{{< /highlight >}}

## **ترميز شبكة إلى ملف PLY**

{{< highlight "csharp" >}}
FileFormat.PLY.Encode(new Sphere(), "Sphere.ply");
{{< /highlight >}}

## **فك ترميز شبكة من ملف PLY**

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.PLY.Decode("Sphere.ply");
{{< /highlight >}}

## **تصدير شبكة إلى PLY كسحابة نقاط**

اضبط علم `PointCloud` في `PlySaveOptions` لكتابة الكيان كسحابة نقاط بدلاً من سطح مثلث:

{{< highlight "csharp" >}}
PlySaveOptions opt = new PlySaveOptions();
opt.PointCloud = true;
FileFormat.PLY.Encode(new Sphere(), "SpherePointCloud.ply", opt);
{{< /highlight >}}

## **تحويل شبكة إلى سحابة نقاط**

ينشئ الأسلوب `PointCloud.FromGeometry` كائن `PointCloud` من أي هندسة. مع وسيط الكثافة تُؤخذ عينات من مثلثات الشبكة — الكثافة هي عدد النقاط المولدة لكل مثلث وحدة، حيث مثلث الوحدة هو المثلث ذو المساحة الأكبر في الشبكة. يحول هذا المثال شبكة صندوق إلى سحابة من 84 نقطة مأخوذة بالعينات ويصدّرها إلى OBJ كسحابة نقاط:

{{< highlight "csharp" >}}
PointCloud cloud = PointCloud.FromGeometry(new Box(1, 8, 1).ToMesh(), 10);
Console.WriteLine("Points: " + cloud.ControlPoints.Count); // 84

Scene scene = new Scene(cloud);
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("Cloud.obj", opt);
{{< /highlight >}}

## **تصدير مشهد ثلاثي الأبعاد كامل كسحابة نقاط**

يمكن تصدير مشهد كامل كسحابة نقاط باستخدام خاصية `PointCloud` في `ObjSaveOptions` — تُؤخذ عينات من سطح كل كيان إلى نقاط:

{{< highlight "csharp" >}}
Scene scene = new Scene(new Sphere());
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("ScenePointCloud.obj", opt);
{{< /highlight >}}

## **استيراد سحابة نقاط من ملفات XYZ**

يخزن تنسيق XYZ نقطة `x y z` واحدة في كل سطر — وهو صيغة التداول الشائعة للمسح بالليزر. يمكن لـ Aspose.3D تحميل ملف XYZ مباشرة ككيان `PointCloud` وحفظه مرة أخرى:

{{< highlight "csharp" >}}
// Load a point cloud from an XYZ file
Scene scene = Scene.FromFile("cloud.xyz");
PointCloud cloud = (PointCloud)scene.RootNode.ChildNodes[0].Entity;
Console.WriteLine("{0} points loaded", cloud.ControlPoints.Count);

// Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.Save("cloud-out.xyz", FileFormat.Xyz);
{{< /highlight >}}
