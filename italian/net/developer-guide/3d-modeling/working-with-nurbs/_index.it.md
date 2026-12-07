---
title: Lavorare con NURBS
type: docs
weight: 46
url: /it/net/working-with-nurbs/
description: "Aspose.3D for .NET consente di costruire curve e superfici NURBS — B-spline razionali non uniformi — e di tessellare una superficie NURBS in un mesh poligonale per l'export."
---

# **Lavorare con NURBS**

Le NURBS (B-spline razionali non uniformi) sono il modo standard con cui i sistemi CAD rappresentano la geometria curva. Aspose.3D le modella con le entità `NurbsCurve` e `NurbsSurface` — punti di controllo, un vettore dei nodi e un ordine per direzione — e può tessellare una superficie NURBS in un mesh poligonale per i formati che memorizzano solo triangoli.

## **Costruire una superficie NURBS**

Una superficie richiede due direzioni (`U` e `V`), ciascuna con grado, numero di punti di controllo e vettore dei nodi, più una griglia di punti di controllo memorizzata per righe. Questo esempio costruisce una griglia 3×3 il cui punto centrale è sollevato per formare una collina:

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

Fornire il vettore dei nodi in **forma espansa** (una voce per ripetizione, lunghezza = numero di punti di controllo + ordine). La forma nodo-unico + molteplicità — usata dai file STEP/IFC — attualmente fa crashare `ToMesh()` invece di espandersi automaticamente.

{{% /alert %}}

## **Tessellare una superficie NURBS in un mesh**

`ToMesh` campiona la superficie sul suo dominio nodale valido e produce un mesh poligonale — il risultato si esporta in qualsiasi formato poligonale:

{{< highlight "csharp" >}}
Mesh mesh = surface.ToMesh();
Console.WriteLine("mesh: {0} control points, {1} polygons", mesh.ControlPoints.Count, mesh.Polygons.Count);
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.Save("nurbs.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}

La scena conserva anche l'entità `NurbsSurface` stessa — i formati che comprendono NURBS (come FBX) memorizzano la superficie curva esatta.

## **Curve NURBS**

`NurbsCurve` segue lo stesso schema per la geometria unidimensionale — punti di controllo, grado e vettore dei nodi. Le curve fanno un roundtrip attraverso FBX:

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
