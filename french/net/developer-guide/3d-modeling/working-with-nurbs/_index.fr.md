---
title: Travailler avec les NURBS
type: docs
weight: 46
url: /fr/net/working-with-nurbs/
description: "Aspose.3D for .NET permet de construire des courbes et surfaces NURBS — B-splines rationnelles non uniformes — et de tesseller une surface NURBS en maillage polygonal pour l'export."
---

# **Travailler avec les NURBS**

Les NURBS (B-splines rationnelles non uniformes) sont la façon standard dont les systèmes CAD représentent la géométrie courbe. Aspose.3D les modélise avec les entités `NurbsCurve` et `NurbsSurface` — points de contrôle, vecteur nodal et ordre par direction — et peut tesseller une surface NURBS en maillage polygonal pour les formats qui ne stockent que des triangles.

## **Construire une surface NURBS**

Une surface nécessite deux directions (`U` et `V`), chacune avec un degré, un nombre de points de contrôle et un vecteur nodal, plus une grille de points de contrôle stockée par lignes. Cet exemple construit une grille 3×3 dont le point central est surélevé pour former une colline :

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

Fournissez le vecteur nodal sous **forme développée** (une entrée par répétition, longueur = nombre de points de contrôle + ordre). La forme nœud-unique + multiplicité — utilisée par les fichiers STEP/IFC — fait actuellement planter `ToMesh()` au lieu de s'étendre automatiquement.

{{% /alert %}}

## **Tesseller une surface NURBS en maillage**

`ToMesh` échantillonne la surface sur son domaine nodal valide et produit un maillage polygonal — le résultat s'exporte vers n'importe quel format polygonal :

{{< highlight "csharp" >}}
Mesh mesh = surface.ToMesh();
Console.WriteLine("mesh: {0} control points, {1} polygons", mesh.ControlPoints.Count, mesh.Polygons.Count);
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.Save("nurbs.obj", FileFormat.WavefrontOBJ);
{{< /highlight >}}

La scène conserve aussi l'entité `NurbsSurface` elle-même — les formats qui comprennent les NURBS (comme FBX) stockent la surface courbe exacte.

## **Courbes NURBS**

`NurbsCurve` suit le même modèle pour la géométrie unidimensionnelle — points de contrôle, degré et vecteur nodal. Les courbes effectuent un aller-retour via FBX :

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
