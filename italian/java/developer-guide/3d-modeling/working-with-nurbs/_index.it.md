---
title: "Lavorare con NURBS"
type: docs
weight: 46
url: /it/java/working-with-nurbs/
description: "Aspose.3D for Java consente di costruire curve e superfici NURBS — B-spline razionali non uniformi — e di tassellare una superficie NURBS in un mesh poligonale per l'esportazione."
---

# **Lavorare con NURBS**

Le NURBS (B-spline razionali non uniformi) sono il modo standard con cui i sistemi CAD rappresentano la geometria curva. Aspose.3D le modella con le entità `NurbsCurve` e `NurbsSurface` — punti di controllo, un vettore di nodi e un grado per direzione — e può tassellare una superficie NURBS in un mesh poligonale per i formati che memorizzano solo triangoli.

## **Costruire una superficie NURBS**

Una superficie richiede due direzioni (`U` e `V`), ciascuna con un grado, un numero di punti di controllo e un vettore di nodi, più una griglia di punti di controllo memorizzata per righe. Questo esempio costruisce una griglia 3×3 il cui punto centrale è sollevato per formare una collina:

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

Fornire il vettore di nodi in **forma espansa** (una voce per ripetizione, lunghezza = numero di punti di controllo + grado). La forma di memorizzazione nodo unico + molteplicità — usata dai file STEP/IFC — attualmente fa andare in crash `toMesh()` invece di espandersi automaticamente.

{{% /alert %}}

## **Tassellare una superficie NURBS in un mesh**

`toMesh` campiona la superficie sul suo dominio di nodi valido e produce un mesh poligonale — il risultato si esporta in qualsiasi formato poligonale:

{{< highlight "java" >}}
Mesh mesh = surface.toMesh();
System.out.println("mesh: " + mesh.getControlPoints().size() + " control points, "
        + mesh.getPolygons().size() + " polygons");
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.save("nurbs.obj", FileFormat.WAVEFRONTOBJ);
{{< /highlight >}}

La scena conserva anche l'entità `NurbsSurface` stessa — i formati che comprendono le NURBS (come FBX) memorizzano la superficie curva esatta.

## **Curve NURBS**

`NurbsCurve` segue lo stesso schema per la geometria monodimensionale — punti di controllo, un grado e un vettore di nodi. Le curve fanno roundtrip attraverso FBX:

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
