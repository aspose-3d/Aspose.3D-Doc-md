---
title: العمل مع NURBS
type: docs
weight: 46
url: /ar/net/working-with-nurbs/
description: "Aspose.3D for .NET يتيح بناء منحنيات وأسطح NURBS — B-splines غير المنتظمة العقلانية — وتجزئة سطح NURBS إلى شبكة مضلعات للتصدير."
---

# **العمل مع NURBS**

تمثل NURBS (B-splines غير المنتظمة العقلانية) الطريقة القياسية التي تمثل بها أنظمة CAD الهندسة المنحنية. يصممها Aspose.3D بكياني `NurbsCurve` و `NurbsSurface` — نقاط تحقق ومتجه عقدي ورتبة لكل اتجاه — ويمكنه تجزئة سطح NURBS إلى شبكة مضلعات للتنسيقات التي تخزن المثلثات فقط.

## **بناء سطح NURBS**

يحتاج السطح إلى اتجاهين (`U` و `V`)، لكل منهما رتبة وعدد نقاط تحقق ومتجه عقدي، بالإضافة إلى شبكة نقاط تحقق مخزنة صفاً بصف. يبني هذا المثال شبكة 3×3 تُرفع نقطتها الوسطى لتشكيل تلة:

{{< highlight "csharp" >}}
NurbsSurface surface = new NurbsSurface();
surface.U.Degree = 2;
surface.U.Count = 3;
foreach (var k in new double[] { 0, 0, 0, 1, 1, 1 }) surface.U.KnotVectors.Add(k);
surface.V.Degree = 2;
surface.V.Count = 3;
foreach (var k in new double[] { 0, 0, 0, 1, 1, 1 }) surface.V.KnotVectors.Add(k);

// The 3x3 control point grid, raised in the middle to form a hill
for (int i = 0; i < 3; i++)
    for (int j = 0; j < 3; j++)
        surface.ControlPoints.Add(new Vector4(i * 4 - 4, (i == 1 && j == 1) ? 3 : 0, j * 4 - 4, 1));
{{< /highlight >}}

{{% alert color="primary" %}}

قدّم المتجه العقدي بصيغة **موسعة** (إدخال لكل تكرار، الطول = عدد نقاط التحكم + الرتبة). صيغة العقدة الفريدة + التعدد — المستخدمة في ملفات STEP/IFC — تُسقط `ToMesh()` حالياً بدلاً من توسيعها تلقائياً.

{{% /alert %}}

## **تجزئة سطح NURBS إلى شبكة**

يأخذ `ToMesh` عينات من السطح عبر نطاقه العقدي الصالح وينتج شبكة مضلعات — النتيجة تُصدَّر إلى أي تنسيق مضلعات:

{{< highlight "csharp" >}}
Mesh mesh = surface.ToMesh();
Console.WriteLine("mesh: {0} control points, {1} polygons", mesh.ControlPoints.Count, mesh.Polygons.Count);
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.Save("nurbs.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}

يحتفظ المشهد بكيان `NurbsSurface` نفسه أيضاً — التنسيقات التي تفهم NURBS (مثل FBX) تخزن السطح المنحني الدقيق.

## **منحنيات NURBS**

يتبع `NurbsCurve` النمط نفسه للهندسة أحادية البعد — نقاط تحقق ورتبة ومتجه عقدي. تدور المنحنيات عبر FBX:

{{< highlight "csharp" >}}
NurbsCurve curve = new NurbsCurve();
curve.Degree = 2;
for (int i = 0; i < 4; i++)
    curve.ControlPoints.Add(new Vector4(i * 3, Math.Sin(i * Math.PI / 3), 0, 1));
foreach (var k in new double[] { 0, 0, 0, 1, 1, 1, 2, 2, 2 }) curve.KnotVectors.Add(k);

var scene = new Scene(curve);
scene.Save("nurbs-curve.fbx", FileFormat.FBX7400ASCII);

// the curve reloads as a NurbsCurve, not as a tessellated mesh
var back = Scene.FromFile("nurbs-curve.fbx");
Console.WriteLine(back.RootNode.ChildNodes[0].Entity.GetType().Name); // NurbsCurve
{{< /highlight >}}
