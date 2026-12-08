---
title: "العمل مع NURBS"
type: docs
weight: 46
url: /ar/java/working-with-nurbs/
description: "يتيح Aspose.3D for Java بناء منحنيات وأسطح NURBS — شرائح B النسبية غير المنتظمة — وتقسيم سطح NURBS إلى شبكة مضلعات للتصدير."
---

# **العمل مع NURBS**

NURBS (شرائح B النسبية غير المنتظمة) هي الطريقة القياسية التي تمثل بها أنظمة CAD الهندسة المنحنية. تصممها Aspose.3D بكيانات `NurbsCurve` و`NurbsSurface` — نقاط تحكم، ومتجه عُقد، ورتبة لكل اتجاه — ويمكنها تقسيم سطح NURBS إلى شبكة مضلعات للصيغ التي تخزن المثلثات فقط.

## **بناء سطح NURBS**

يحتاج السطح إلى اتجاهين (`U` و`V`)، لكل منهما رتبة وعدد نقاط تحكم ومتجه عُقد، إضافة إلى شبكة نقاط تحكم مخزنة بالصفوف. يبني هذا المثال شبكة 3×3 ترتفع نقطة الوسط فيها لتشكّل تلة:

{{< highlight "java" >}}
NurbsSurface surface = new NurbsSurface();
surface.getU().setDegree(2);
surface.getU().setCount(3);
for (double k : new double[]{0, 0, 0, 1, 1, 1}) surface.getU().getKnotVectors().add(k);
surface.getV().setDegree(2);
surface.getV().setCount(3);
for (double k : new double[]{0, 0, 0, 1, 1, 1}) surface.getV().getKnotVectors().add(k);

// The 3x3 control point grid, raised in the middle to form a hill
for (int i = 0; i < 3; i++)
    for (int j = 0; j < 3; j++)
        surface.getControlPoints().add(new Vector4(i * 4 - 4, (i == 1 && j == 1) ? 3 : 0, j * 4 - 4, 1));
{{< /highlight >}}

{{% alert color="primary" %}}

قدّم متجه العُقد بصيغة **موسَّعة** (إدخال واحد لكل تكرار، والطول = عدد نقاط التحكم + الرتبة). صيغة التخزين «عقدة فريدة + مضاعفة» — التي تستخدمها ملفات STEP/IFC — تسبب حاليًا انهيار `toMesh()` بدلًا من التوسيع تلقائيًا.

{{% /alert %}}

## **تقسيم سطح NURBS إلى شبكة**

يأخذ `toMesh` عينات من السطح عبر نطاق العُقد الصالح ويُنتج شبكة مضلعات — النتيجة تُصدَّر إلى أي صيغة مضلعات:

{{< highlight "java" >}}
Mesh mesh = surface.toMesh();
System.out.println("mesh: " + mesh.getControlPoints().size() + " control points, "
        + mesh.getPolygons().size() + " polygons");
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.save("nurbs.obj", FileFormat.WAVEFRONTOBJ);
{{< /highlight >}}

يحتفظ المشهد أيضًا بكيان `NurbsSurface` نفسه — الصيغ التي تفهم NURBS (مثل FBX) تخزن السطح المنحني الدقيق.

## **منحنيات NURBS**

يتبع `NurbsCurve` النمط نفسه للهندسة أحادية البعد — نقاط تحكم ورتبة ومتجه عُقد. المنحنيات تدور وتعود عبر FBX:

{{< highlight "java" >}}
NurbsCurve curve = new NurbsCurve();
curve.setDegree(2);
for (int i = 0; i < 4; i++)
    curve.getControlPoints().add(new Vector4(i * 3, Math.sin(i * Math.PI / 3), 0, 1));
for (double k : new double[]{0, 0, 0, 1, 1, 1, 2, 2, 2}) curve.getKnotVectors().add(k);

Scene scene = new Scene(curve);
scene.save("nurbs-curve.fbx", FileFormat.FBX7400ASCII);

// the curve reloads as a NurbsCurve, not as a tessellated mesh
Scene back = Scene.fromFile("nurbs-curve.fbx");
System.out.println(back.getRootNode().getChildNodes().get(0).getEntity().getClass().getName()); // NurbsCurve
{{< /highlight >}}
