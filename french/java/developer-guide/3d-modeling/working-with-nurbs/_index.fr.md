---
title: "Utilisation des NURBS"
type: docs
weight: 46
url: /fr/java/working-with-nurbs/
description: "Aspose.3D for Java permet de construire des courbes et des surfaces NURBS — B-splines rationnelles non uniformes — et de tesseler une surface NURBS en maillage polygonal pour l'export."
---

# **Utilisation des NURBS**

Les NURBS (B-splines rationnelles non uniformes) sont la façon standard dont les systèmes CAO représentent la géométrie courbe. Aspose.3D les modélise avec les entités `NurbsCurve` et `NurbsSurface` — points de contrôle, vecteur de nœuds et degré par direction — et peut tesseler une surface NURBS en maillage polygonal pour les formats qui ne stockent que des triangles.

## **Construire une surface NURBS**

Une surface nécessite deux directions (`U` et `V`), chacune avec un degré, un nombre de points de contrôle et un vecteur de nœuds, plus une grille de points de contrôle stockée ligne par ligne. Cet exemple construit une grille 3×3 dont le point central est surélevé pour former une colline :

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

Fournissez le vecteur de nœuds sous **forme développée** (une entrée par répétition, longueur = nombre de points de contrôle + degré). La forme de stockage nœud unique + multiplicité — utilisée par les fichiers STEP/IFC — fait actuellement planter `toMesh()` au lieu de se développer automatiquement.

{{% /alert %}}

## **Tesseler une surface NURBS en maillage**

`toMesh` échantillonne la surface sur son domaine de nœuds valide et produit un maillage polygonal — le résultat s'exporte vers n'importe quel format polygonal :

{{< highlight "java" >}}
Mesh mesh = surface.toMesh();
System.out.println("mesh: " + mesh.getControlPoints().size() + " control points, "
        + mesh.getPolygons().size() + " polygons");
// mesh: 121 control points, 100 polygons

Scene scene = new Scene(surface);
scene.save("nurbs.obj", FileFormat.WAVEFRONTOBJ);
{{< /highlight >}}

La scène conserve également l'entité `NurbsSurface` elle-même — les formats qui comprennent les NURBS (comme FBX) stockent la surface courbe exacte.

## **Courbes NURBS**

`NurbsCurve` suit le même modèle pour la géométrie unidimensionnelle — points de contrôle, degré et vecteur de nœuds. Les courbes effectuent un aller-retour via FBX :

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
