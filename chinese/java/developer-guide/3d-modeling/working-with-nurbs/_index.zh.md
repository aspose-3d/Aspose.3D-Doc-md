---
title: 使用 NURBS
type: docs
weight: 46
url: /zh/java/working-with-nurbs/
description: "Aspose.3D for Java 允许您构建 NURBS 曲线和曲面——非均匀有理 B 样条——并将 NURBS 曲面细分为多边形网格以便导出。"
---

# **使用 NURBS**

NURBS(非均匀有理 B 样条)是 CAD 系统表示曲面几何的标准方式。Aspose.3D 用 `NurbsCurve` 和 `NurbsSurface` 实体对其建模——每个方向有控制点、knot 矢量和阶数——并可以将 NURBS 曲面细分为多边形网格,供只存储三角形的格式使用。

## **构建 NURBS 曲面**

曲面需要两个方向(`U` 和 `V`),每个方向有阶数、控制点数量和 knot 矢量,外加按行存储的控制点网格。本示例构建一个 3×3 网格,中间点抬升形成小山:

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

请以**展开形式**提供 knot 矢量(每个重复一项,长度 = 控制点数量 + 阶数)。唯一 knot + 重数的存储形式——STEP/IFC 文件使用的形式——目前会使 `toMesh()` 崩溃,而不是自动展开。

{{% /alert %}}

## **将 NURBS 曲面细分为网格**

`toMesh` 在有效的 knot 域上对曲面采样并生成多边形网格——结果可导出为任何多边形格式:

{{< highlight "java" >}}
Mesh mesh = surface.toMesh();
System.out.println("mesh: " + mesh.getControlPoints().size() + " control points, "
        + mesh.getPolygons().size() + " polygons");
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.save("nurbs.obj", FileFormat.WAVEFRONTOBJ);
{{< /highlight >}}

场景同时保留了 `NurbsSurface` 实体本身——理解 NURBS 的格式(如 FBX)会存储精确的曲面。

## **NURBS 曲线**

`NurbsCurve` 对一维几何遵循同样的模式——控制点、阶数和 knot 矢量。曲线可通过 FBX 往返:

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
