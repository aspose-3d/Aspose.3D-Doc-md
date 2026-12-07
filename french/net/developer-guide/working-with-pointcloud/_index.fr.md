---
title: Travailler avec les nuages de points
type: docs
weight: 110
url: /fr/net/working-with-pointcloud/
description: "Aspose.3D for .NET permet d'encoder et de décoder des maillages et des nuages de points avec les fichiers Google Draco et PLY, de convertir un maillage en nuage de points et d'exporter une scène 3D entière en nuage de points."
---

# **Travailler avec les nuages de points**

Un nuage de points stocke des positions 3D sans topologie — ni arêtes ni faces, uniquement des points. Aspose.3D les représente avec l'entité `PointCloud` (une sous-classe de `Geometry` ne contenant que des points de contrôle et des éléments de sommets) et sait les produire et les consommer via les formats Google Draco et PLY.

`DracoFormat` et `PlyFormat` travaillent directement sur une entité : un maillage peut être encodé ou décodé sans construire de `Scene`.

## **Encoder un maillage dans un fichier Draco**

Cet exemple de code encode directement un maillage de sphère dans un fichier Draco, sans construire de scène :

{{< highlight "csharp" >}}
FileFormat.Draco.Encode(new Sphere(), "Sphere.drc");
{{< /highlight >}}

## **Décoder un maillage depuis un fichier Draco**

Cet exemple de code décode un maillage directement depuis un fichier Draco, sans construire de scène :

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.Draco.Decode("Sphere.drc");
{{< /highlight >}}

Le décodage renvoie toujours un `Mesh` — y compris pour les fichiers Draco écrits sous forme de nuage de points, ne convertissez donc pas le résultat en `PointCloud`.

## **Encoder un maillage en nuage de points dans Draco**

Définissez l'indicateur `PointCloud` de `DracoSaveOptions` pour échantillonner la surface de l'entité et écrire le résultat sous forme de nuage de points :

{{< highlight "csharp" >}}
DracoSaveOptions opt = new DracoSaveOptions();
opt.PointCloud = true;
FileFormat.Draco.Encode(new Sphere(), "SpherePointCloud.drc", opt);
{{< /highlight >}}

## **Encoder un maillage dans un fichier PLY**

{{< highlight "csharp" >}}
FileFormat.PLY.Encode(new Sphere(), "Sphere.ply");
{{< /highlight >}}

## **Décoder un maillage depuis un fichier PLY**

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.PLY.Decode("Sphere.ply");
{{< /highlight >}}

## **Exporter un maillage vers PLY en nuage de points**

Définissez l'indicateur `PointCloud` de `PlySaveOptions` pour écrire l'entité sous forme de nuage de points plutôt que de surface triangulée :

{{< highlight "csharp" >}}
PlySaveOptions opt = new PlySaveOptions();
opt.PointCloud = true;
FileFormat.PLY.Encode(new Sphere(), "SpherePointCloud.ply", opt);
{{< /highlight >}}

## **Convertir un maillage en nuage de points**

La méthode `PointCloud.FromGeometry` crée un `PointCloud` à partir de n'importe quelle géométrie. Avec un argument de densité, les triangles du maillage sont échantillonnés — la densité est le nombre de points générés par triangle unité, le triangle unité étant le triangle de plus grande surface du maillage. Cet exemple convertit un maillage de boîte en nuage de 84 points échantillonnés et l'exporte en OBJ sous forme de nuage de points :

{{< highlight "csharp" >}}
PointCloud cloud = PointCloud.FromGeometry(new Box(1, 8, 1).ToMesh(), 10);
Console.WriteLine("Points: " + cloud.ControlPoints.Count); // 84

Scene scene = new Scene(cloud);
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("Cloud.obj", opt);
{{< /highlight >}}

## **Exporter une scène 3D entière en nuage de points**

Une scène entière peut être exportée en nuage de points avec la propriété `PointCloud` de `ObjSaveOptions` — la surface de chaque entité est échantillonnée en points :

{{< highlight "csharp" >}}
Scene scene = new Scene(new Sphere());
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("ScenePointCloud.obj", opt);
{{< /highlight >}}

## **Importer un nuage de points depuis des fichiers XYZ**

Le format XYZ stocke un point `x y z` par ligne — c'est le format d'échange courant pour la numérisation laser. Aspose.3D charge un fichier XYZ directement dans une entité `PointCloud` et peut également l'enregistrer :

{{< highlight "csharp" >}}
// Load a point cloud from an XYZ file
Scene scene = Scene.FromFile("cloud.xyz");
PointCloud cloud = (PointCloud)scene.RootNode.ChildNodes[0].Entity;
Console.WriteLine("{0} points loaded", cloud.ControlPoints.Count);

// Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.Save("cloud-out.xyz", FileFormat.Xyz);
{{< /highlight >}}
