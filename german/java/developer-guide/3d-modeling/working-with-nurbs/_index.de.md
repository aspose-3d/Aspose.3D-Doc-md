---
title: "Arbeiten mit NURBS"
type: docs
weight: 46
url: /de/java/working-with-nurbs/
description: "Mit Aspose.3D for Java können Sie NURBS-Kurven und -Flächen aufbauen – nicht-uniforme rationale B-Splines – und eine NURBS-Fläche für den Export in ein Polygonnetz tessellieren."
---

# **Arbeiten mit NURBS**

NURBS (Non-Uniform Rational B-Splines) sind die Standardmethode, mit der CAD-Systeme gekrümmte Geometrie darstellen. Aspose.3D modelliert sie mit den Entitäten `NurbsCurve` und `NurbsSurface` — Kontrollpunkte, ein Knotenvektor und ein Grad pro Richtung — und kann eine NURBS-Fläche für Formate, die nur Dreiecke speichern, in ein Polygonnetz tessellieren.

## **Eine NURBS-Fläche aufbauen**

Eine Fläche benötigt zwei Richtungen (`U` und `V`), jeweils mit Grad, Kontrollpunktanzahl und Knotenvektor, dazu ein zeilenweise gespeichertes Kontrollpunkt-Gitter. Dieses Beispiel baut ein 3×3-Gitter, dessen mittlerer Punkt zu einem Hügel angehoben ist:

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

Geben Sie den Knotenvektor in **ausgeweiteter Form** an (ein Eintrag pro Wiederholung, Länge = Kontrollpunktanzahl + Grad). Die Speicherform „eindeutiger Knoten + Multiplizität" — verwendet von STEP-/IFC-Dateien — lässt `toMesh()` derzeit abstürzen, statt automatisch auszuweiten.

{{% /alert %}}

## **Eine NURBS-Fläche in ein Mesh tessellieren**

`toMesh` sampelt die Fläche über ihren gültigen Knotenbereich und erzeugt ein Polygonnetz — das Ergebnis lässt sich in jedes Polygonformat exportieren:

{{< highlight "java" >}}
Mesh mesh = surface.toMesh();
System.out.println("mesh: " + mesh.getControlPoints().size() + " control points, "
        + mesh.getPolygons().size() + " polygons");
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.save("nurbs.obj", FileFormat.WAVEFRONTOBJ);
{{< /highlight >}}

Die Szene behält auch die `NurbsSurface`-Entität selbst — Formate, die NURBS verstehen (wie FBX), speichern die exakt gekrümmte Fläche.

## **NURBS-Kurven**

`NurbsCurve` folgt demselben Muster für eindimensionale Geometrie — Kontrollpunkte, ein Grad und ein Knotenvektor. Kurven laufen problemlos durch FBX:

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
