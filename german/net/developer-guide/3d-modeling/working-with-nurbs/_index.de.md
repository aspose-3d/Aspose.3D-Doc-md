---
title: Arbeiten mit NURBS
type: docs
weight: 46
url: /de/net/working-with-nurbs/
description: "Aspose.3D for .NET ermöglicht den Aufbau von NURBS-Kurven und -Flächen — nicht-uniforme rationale B-Splines — und die Tessellierung einer NURBS-Fläche in ein Polygon-Mesh für den Export."
---

# **Arbeiten mit NURBS**

NURBS (nicht-uniforme rationale B-Splines) sind die Standardweise, wie CAD-Systeme gekrümmte Geometrie darstellen. Aspose.3D modelliert sie mit den Entitäten `NurbsCurve` und `NurbsSurface` — Kontrollpunkte, ein Knotenvektor und eine Ordnung pro Richtung — und kann eine NURBS-Fläche in ein Polygon-Mesh tessellieren, für Formate, die nur Dreiecke speichern.

## **Eine NURBS-Fläche aufbauen**

Eine Fläche benötigt zwei Richtungen (`U` und `V`), jeweils mit Grad, Kontrollpunktanzahl und Knotenvektor, plus ein zeilenweise gespeichertes Kontrollpunktgitter. Dieses Beispiel baut ein 3×3-Gitter, dessen mittiger Punkt zu einem Hügel angehoben ist:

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

Liefern Sie den Knotenvektor in **ausgerichteter Form** (ein Eintrag pro Wiederholung, Länge = Kontrollpunktanzahl + Ordnung). Die Form „einzigartiger Knoten + Multiplizität" — verwendet von STEP/IFC-Dateien — bringt `ToMesh()` derzeit zum Absturz, statt sich automatisch zu entfalten.

{{% /alert %}}

## **Eine NURBS-Fläche in ein Mesh tessellieren**

`ToMesh` sampelt die Fläche über ihren gültigen Knotendomäne und erzeugt ein Polygon-Mesh — das Ergebnis exportiert in jedes Polygon-Format:

{{< highlight "csharp" >}}
Mesh mesh = surface.ToMesh();
Console.WriteLine("mesh: {0} control points, {1} polygons", mesh.ControlPoints.Count, mesh.Polygons.Count);
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.Save("nurbs.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}

Die Szene behält auch die Entität `NurbsSurface` selbst — Formate, die NURBS verstehen (wie FBX), speichern die exakte gekrümmte Fläche.

## **NURBS-Kurven**

`NurbsCurve` folgt demselben Muster für eindimensionale Geometrie — Kontrollpunkte, Grad und Knotenvektor. Kurven laufen über FBX hin und zurück:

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
