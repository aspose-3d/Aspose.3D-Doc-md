---
title: Arbeiten mit Punktwolken
type: docs
weight: 110
url: /de/net/working-with-pointcloud/
description: "Aspose.3D for .NET ermöglicht das Codieren und Decodieren von Meshes und Punktwolken mit Google-Draco- und PLY-Dateien, die Umwandlung eines Meshes in eine Punktwolke und den Export einer ganzen 3D-Szene als Punktwolke."
---

# **Arbeiten mit Punktwolken**

Eine Punktwolke speichert 3D-Positionen ohne Topologie — keine Kanten oder Flächen, nur Punkte. Aspose.3D repräsentiert sie mit der `PointCloud`-Entität (einer `Geometry`-Unterklasse, die nur Kontrollpunkte und Vertex-Elemente enthält) und kann sie über die Formate Google Draco und PLY erzeugen und lesen.

`DracoFormat` und `PlyFormat` arbeiten direkt auf einer Entität, daher kann ein Mesh ohne Aufbau einer `Scene` codiert und decodiert werden.

## **Ein Mesh in eine Draco-Datei codieren**

Dieses Codebeispiel codiert ein Kugel-Mesh direkt in eine Draco-Datei, ohne eine Szene aufzubauen:

{{< highlight "csharp" >}}
FileFormat.Draco.Encode(new Sphere(), "Sphere.drc");
{{< /highlight >}}

## **Ein Mesh aus einer Draco-Datei decodieren**

Dieses Codebeispiel decodiert ein Mesh direkt aus einer Draco-Datei, ohne eine Szene aufzubauen:

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.Draco.Decode("Sphere.drc");
{{< /highlight >}}

Die Decodierung gibt immer ein `Mesh` zurück — auch für Draco-Dateien, die als Punktwolke geschrieben wurden, wandeln Sie das Ergebnis also nicht in `PointCloud` um.

## **Ein Mesh als Punktwolke in Draco codieren**

Setzen Sie das `PointCloud`-Flag in `DracoSaveOptions`, um die Oberfläche der Entität abzutasten und das Ergebnis als Punktwolke zu schreiben:

{{< highlight "csharp" >}}
DracoSaveOptions opt = new DracoSaveOptions();
opt.PointCloud = true;
FileFormat.Draco.Encode(new Sphere(), "SpherePointCloud.drc", opt);
{{< /highlight >}}

## **Ein Mesh in eine PLY-Datei codieren**

{{< highlight "csharp" >}}
FileFormat.PLY.Encode(new Sphere(), "Sphere.ply");
{{< /highlight >}}

## **Ein Mesh aus einer PLY-Datei decodieren**

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.PLY.Decode("Sphere.ply");
{{< /highlight >}}

## **Ein Mesh als Punktwolke nach PLY exportieren**

Setzen Sie das `PointCloud`-Flag in `PlySaveOptions`, um die Entität als Punktwolke statt als triangulierte Oberfläche zu schreiben:

{{< highlight "csharp" >}}
PlySaveOptions opt = new PlySaveOptions();
opt.PointCloud = true;
FileFormat.PLY.Encode(new Sphere(), "SpherePointCloud.ply", opt);
{{< /highlight >}}

## **Ein Mesh in eine Punktwolke umwandeln**

Die Methode `PointCloud.FromGeometry` erzeugt eine `PointCloud` aus beliebiger Geometrie. Mit einem Dichte-Argument werden die Dreiecke des Meshes abgetastet — die Dichte ist die Anzahl der Punkte pro Einheitsdreieck, wobei ein Einheitsdreieck das Dreieck mit der größten Fläche im Mesh ist. Dieses Beispiel wandelt ein Würfel-Mesh in eine Punktwolke aus 84 abgetasteten Punkten um und exportiert sie als OBJ-Punktwolke:

{{< highlight "csharp" >}}
PointCloud cloud = PointCloud.FromGeometry(new Box(1, 8, 1).ToMesh(), 10);
Console.WriteLine("Points: " + cloud.ControlPoints.Count); // 84

Scene scene = new Scene(cloud);
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("Cloud.obj", opt);
{{< /highlight >}}

## **Eine ganze 3D-Szene als Punktwolke exportieren**

Eine ganze Szene kann mit der Eigenschaft `PointCloud` von `ObjSaveOptions` als Punktwolke exportiert werden — die Oberfläche jeder Entität wird in Punkte abgetastet:

{{< highlight "csharp" >}}
Scene scene = new Scene(new Sphere());
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("ScenePointCloud.obj", opt);
{{< /highlight >}}

## **Eine Punktwolke aus XYZ-Dateien importieren**

Das XYZ-Format speichert einen `x y z`-Punkt pro Zeile — das gängige Austauschformat für Laserscans. Aspose.3D lädt eine XYZ-Datei direkt als `PointCloud`-Entität und kann sie auch zurückspeichern:

{{< highlight "csharp" >}}
// Load a point cloud from an XYZ file
Scene scene = Scene.FromFile("cloud.xyz");
PointCloud cloud = (PointCloud)scene.RootNode.ChildNodes[0].Entity;
Console.WriteLine("{0} points loaded", cloud.ControlPoints.Count);

// Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.Save("cloud-out.xyz", FileFormat.Xyz);
{{< /highlight >}}
