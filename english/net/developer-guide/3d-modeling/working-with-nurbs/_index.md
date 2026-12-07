---
title: Working with NURBS
type: docs
weight: 46
url: /net/working-with-nurbs/
description: Aspose.3D for .NET lets you build NURBS curves and surfaces - non-uniform rational B-splines - and tessellate a NURBS surface into a polygon mesh for export.
---

# **Working with NURBS**

NURBS (Non-Uniform Rational B-Splines) are the standard way CAD systems represent curved geometry. Aspose.3D models them with the `NurbsCurve` and `NurbsSurface` entities — control points, a knot vector and an order per direction — and can tessellate a NURBS surface into a polygon mesh for the formats that only store triangles.

## **Build a NURBS Surface**

A surface needs two directions (`U` and `V`), each with a degree, a control-point count and a knot vector, plus a control-point grid stored row-major. This example builds a 3×3 grid whose middle point is raised to form a hill:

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

Provide the knot vector in **expanded form** (one entry per repetition, length = control point count + order). The unique-knot + multiplicity storage form — used by STEP/IFC files — currently crashes `ToMesh()` instead of expanding automatically.

{{% /alert %}}

## **Tessellate a NURBS Surface to a Mesh**

`ToMesh` samples the surface over its valid knot domain and produces a polygon mesh — the result exports to any polygon format:

{{< highlight "csharp" >}}
Mesh mesh = surface.ToMesh();
Console.WriteLine("mesh: {0} control points, {1} polygons", mesh.ControlPoints.Count, mesh.Polygons.Count);
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.Save("nurbs.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}

The scene keeps the `NurbsSurface` entity itself as well — formats that understand NURBS (like FBX) store the exact curved surface.

## **NURBS Curves**

`NurbsCurve` follows the same pattern for one-dimensional geometry — control points, a degree and a knot vector. Curves roundtrip through FBX:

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
