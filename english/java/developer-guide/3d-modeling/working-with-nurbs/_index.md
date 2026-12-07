---
title: Working with NURBS
type: docs
weight: 46
url: /java/working-with-nurbs/
description: Aspose.3D for Java lets you build NURBS curves and surfaces - non-uniform rational B-splines - and tessellate a NURBS surface into a polygon mesh for export.
---

# **Working with NURBS**

NURBS (Non-Uniform Rational B-Splines) are the standard way CAD systems represent curved geometry. Aspose.3D models them with the `NurbsCurve` and `NurbsSurface` entities — control points, a knot vector and an order per direction — and can tessellate a NURBS surface into a polygon mesh for the formats that only store triangles.

## **Build a NURBS Surface**

A surface needs two directions (`U` and `V`), each with a degree, a control-point count and a knot vector, plus a control-point grid stored row-major. This example builds a 3×3 grid whose middle point is raised to form a hill:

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

Provide the knot vector in **expanded form** (one entry per repetition, length = control point count + order). The unique-knot + multiplicity storage form — used by STEP/IFC files — currently crashes `toMesh()` instead of expanding automatically.

{{% /alert %}}

## **Tessellate a NURBS Surface to a Mesh**

`toMesh` samples the surface over its valid knot domain and produces a polygon mesh — the result exports to any polygon format:

{{< highlight "java" >}}
Mesh mesh = surface.toMesh();
System.out.println("mesh: " + mesh.getControlPoints().size() + " control points, "
        + mesh.getPolygons().size() + " polygons");
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.save("nurbs.obj", FileFormat.WAVEFRONTOBJ);
{{< /highlight >}}

The scene keeps the `NurbsSurface` entity itself as well — formats that understand NURBS (like FBX) store the exact curved surface.

## **NURBS Curves**

`NurbsCurve` follows the same pattern for one-dimensional geometry — control points, a degree and a knot vector. Curves roundtrip through FBX:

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
