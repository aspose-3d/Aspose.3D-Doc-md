---
title: "Работа с NURBS"
type: docs
weight: 46
url: /ru/java/working-with-nurbs/
description: "Aspose.3D for Java позволяет строить NURBS-кривые и поверхности — неоднородные рациональные B-сплайны — и разбивать NURBS-поверхность на полигональный меш для экспорта."
---

# **Работа с NURBS**

NURBS (Non-Uniform Rational B-Splines, неоднородные рациональные B-сплайны) — стандартный способ представления криволинейной геометрии в CAD-системах. Aspose.3D моделирует их сущностями `NurbsCurve` и `NurbsSurface` — контрольные точки, вектор узлов и порядок для каждого направления, — а также может разбить NURBS-поверхность на полигональный меш для форматов, хранящих только треугольники.

## **Построение NURBS-поверхности**

Поверхности нужны два направления (`U` и `V`), каждое со своим порядком, количеством контрольных точек и вектором узлов, плюс сетка контрольных точек, хранящаяся по строкам. Этот пример строит сетку 3×3, у которой средняя точка поднята, образуя холм:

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

Передавайте вектор узлов в **развернутой форме** (один элемент на каждое повторение, длина = количество контрольных точек + порядок). Форма хранения «уникальный узел + кратность», используемая файлами STEP/IFC, сейчас приводит к сбою `toMesh()` вместо автоматического развертывания.

{{% /alert %}}

## **Разбиение NURBS-поверхности на меш**

`toMesh` сэмплирует поверхность по ее допустимому узловому домену и создает полигональный меш — результат экспортируется в любой полигональный формат:

{{< highlight "java" >}}
Mesh mesh = surface.toMesh();
System.out.println("mesh: " + mesh.getControlPoints().size() + " control points, "
        + mesh.getPolygons().size() + " polygons");
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.save("nurbs.obj", FileFormat.WAVEFRONTOBJ);
{{< /highlight >}}

Сцена сохраняет и саму сущность `NurbsSurface` — форматы, понимающие NURBS (например, FBX), хранят точную криволинейную поверхность.

## **NURBS-кривые**

`NurbsCurve` следует тому же шаблону для одномерной геометрии — контрольные точки, порядок и вектор узлов. Кривые проходят полный цикл через FBX:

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
