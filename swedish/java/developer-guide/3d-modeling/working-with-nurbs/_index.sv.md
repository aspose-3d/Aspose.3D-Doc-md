---
title: "Arbeta med NURBS"
type: docs
weight: 46
url: /sv/java/working-with-nurbs/
description: "Aspose.3D for Java låter dig bygga NURBS-kurvor och -ytor — icke-uniforma rationella B-splines — och tessellera en NURBS-yta till ett polygonnät för export."
---

# **Arbeta med NURBS**

NURBS (Non-Uniform Rational B-Splines) är det standardiserade sätt som CAD-system representerar krökt geometri på. Aspose.3D modellerar dem med entiteterna `NurbsCurve` och `NurbsSurface` — kontrollpunkter, en knutvektor och en grad per riktning — och kan tessellera en NURBS-yta till ett polygonnät för format som bara lagrar trianglar.

## **Bygga en NURBS-yta**

En yta behöver två riktningar (`U` och `V`), vardera med en grad, ett antal kontrollpunkter och en knutvektor, plus ett kontrollpunktsrutnät som lagras radvis. Detta exempel bygger ett 3×3-rutnät vars mitt punkt är upphöjd för att bilda en kulle:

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

Ange knutvektorn i **expanderad form** (en post per upprepning, längd = antal kontrollpunkter + grad). Lagringsformen unik knut + multiplitet — används av STEP/IFC-filer — får för närvarande `toMesh()` att krascha i stället för att expandera automatiskt.

{{% /alert %}}

## **Tessellera en NURBS-yta till ett mesh**

`toMesh` samplar ytan över dess giltiga knutområde och producerar ett polygonnät — resultatet exporteras till vilket polygonformat som helst:

{{< highlight "java" >}}
Mesh mesh = surface.toMesh();
System.out.println("mesh: " + mesh.getControlPoints().size() + " control points, "
        + mesh.getPolygons().size() + " polygons");
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.save("nurbs.obj", FileFormat.WAVEFRONTOBJ);
{{< /highlight >}}

Scenen behåller även själva entiteten `NurbsSurface` — format som förstår NURBS (som FBX) lagrar den exakta krökta ytan.

## **NURBS-kurvor**

`NurbsCurve` följer samma mönster för endimensionell geometri — kontrollpunkter, en grad och en knutvektor. Kurvor roundtrar genom FBX:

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
