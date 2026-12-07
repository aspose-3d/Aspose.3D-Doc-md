---
title: Trabajar con NURBS
type: docs
weight: 46
url: /es/net/working-with-nurbs/
description: "Aspose.3D for .NET permite construir curvas y superficies NURBS — B-splines racionales no uniformes — y teselar una superficie NURBS en una malla poligonal para la exportación."
---

# **Trabajar con NURBS**

Las NURBS (B-splines racionales no uniformes) son la forma estándar en que los sistemas CAD representan la geometría curva. Aspose.3D las modela con las entidades `NurbsCurve` y `NurbsSurface` — puntos de control, un vector de nudos y un orden por dirección — y puede teselar una superficie NURBS en una malla poligonal para los formatos que solo almacenan triángulos.

## **Construir una superficie NURBS**

Una superficie necesita dos direcciones (`U` y `V`), cada una con un grado, un número de puntos de control y un vector de nudos, más una cuadrícula de puntos de control almacenada por filas. Este ejemplo construye una cuadrícula de 3×3 cuyo punto central se eleva para formar una colina:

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

Proporcione el vector de nudos en **forma expandida** (una entrada por repetición, longitud = número de puntos de control + orden). La forma nodo-único + multiplicidad — usada por los archivos STEP/IFC — actualmente hace fallar `ToMesh()` en lugar de expandirse automáticamente.

{{% /alert %}}

## **Teselar una superficie NURBS en una malla**

`ToMesh` muestrea la superficie sobre su dominio de nudos válido y produce una malla poligonal — el resultado se exporta a cualquier formato poligonal:

{{< highlight "csharp" >}}
Mesh mesh = surface.ToMesh();
Console.WriteLine("mesh: {0} control points, {1} polygons", mesh.ControlPoints.Count, mesh.Polygons.Count);
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.Save("nurbs.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}

La escena conserva también la entidad `NurbsSurface` en sí — los formatos que entienden NURBS (como FBX) almacenan la superficie curva exacta.

## **Curvas NURBS**

`NurbsCurve` sigue el mismo patrón para geometría unidimensional — puntos de control, un grado y un vector de nudos. Las curvas hacen un viaje de ida y vuelta a través de FBX:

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
