---
title: Arbeta med NURBS
type: docs
weight: 46
url: /sv/net/working-with-nurbs/
description: "Aspose.3D for .NET låter dig bygga NURBS-kurvor och -ytor — icke-uniforma rationella B-splines — och tessellera en NURBS-yta till ett polygonmesh för export."
---

# **Arbeta med NURBS**

NURBS (icke-uniforma rationella B-splines) är standardsättet för CAD-system att representera böjd geometri. Aspose.3D modellerar dem med entiteterna `NurbsCurve` och `NurbsSurface` — kontrollpunkter, en knutvektor och en ordning per riktning — och kan tessellera en NURBS-yta till ett polygonmesh för format som bara lagrar trianglar.

## **Bygga en NURBS-yta**

En yta behöver två riktningar (`U` och `V`), var och en med en grad, ett antal kontrollpunkter och en knutvektor, plus ett kontrollpunktsnät lagrat radvis. Detta exempel bygger ett 3×3-nät vars mittpegel är höjd för att bilda en kulle:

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

Ange knutvektorn i **expanderad form** (en post per upprepning, längd = antal kontrollpunkter + ordning). Formen unik-knut + multiplicitet — används av STEP/IFC-filer — kraschar för närvarande `ToMesh()` istället för att expandera automatiskt.

{{% /alert %}}

## **Tessellera en NURBS-yta till ett mesh**

`ToMesh` samplar ytan över sitt giltiga knutdomän och producerar ett polygonmesh — resultatet exporteras till vilket polygonformat som helst:

{{< highlight "csharp" >}}
Mesh mesh = surface.ToMesh();
Console.WriteLine("mesh: {0} control points, {1} polygons", mesh.ControlPoints.Count, mesh.Polygons.Count);
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.Save("nurbs.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}

Scenen behåller också själva `NurbsSurface`-entiteten — format som förstår NURBS (som FBX) lagrar den exakta böjda ytan.

## **NURBS-kurvor**

`NurbsCurve` följer samma mönster för endimensionell geometri — kontrollpunkter, en grad och en knutvektor. Kurvor gör en tur och retur via FBX:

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
