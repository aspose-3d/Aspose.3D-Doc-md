---
title: "Arbeiten mit PointCloud"
type: docs
weight: 150
url: /de/python-net/working-with-pointcloud/
description: "Aspose.3D for Python via .NET ermöglicht das Codieren und Decodieren von Meshes und Punktwolken mit Google Draco und PLY-Dateien, die Umwandlung eines Meshes in eine Punktwolke und den Export einer ganzen 3D-Szene als Punktwolke."
---

# **Arbeiten mit PointCloud**

Eine Punktwolke speichert 3D-Positionen ohne jegliche Topologie — keine Kanten oder Flächen, nur Punkte. Aspose.3D stellt sie mit der Entität `PointCloud` dar (eine `Geometry`-Unterklasse, die nur Kontrollpunkte und Vertex-Elemente enthält), und kann sie sowohl über die Formate Google Draco und PLY erzeugen als auch lesen.

`FileFormat.DRACO` und `FileFormat.PLY` wirken direkt auf einer Entität, sodass ein Mesh ohne Aufbau einer `Scene` codiert oder decodiert werden kann.

## **Ein Mesh in eine Draco-Datei codieren**

Dieses Codebeispiel codiert ein Kugel-Mesh direkt in eine Draco-Datei, ohne eine Szene aufzubauen:

{{< highlight "python" >}}
from aspose.threed import FileFormat
from aspose.threed.entities import Sphere
from aspose.threed.formats import DracoSaveOptions

FileFormat.DRACO.encode(Sphere(), "Sphere.drc", DracoSaveOptions())
{{< /highlight >}}

## **Ein Mesh aus einer Draco-Datei decodieren**

Dieses Codebeispiel decodiert ein Mesh direkt aus einer Draco-Datei, ohne eine Szene aufzubauen:

{{< highlight "python" >}}
mesh = FileFormat.DRACO.decode("Sphere.drc")
{{< /highlight >}}

Die Decodierung liefert immer ein `Mesh` zurück — auch für Draco-Dateien, die als Punktwolken geschrieben wurden. Behandeln Sie das Ergebnis daher nicht als `PointCloud`.

## **Ein Mesh als Punktwolke in Draco codieren**

Setzen Sie das Flag `point_cloud` auf `DracoSaveOptions`, um die Oberfläche der Entität abzutasten und das Ergebnis als Punktwolke zu schreiben:

{{< highlight "python" >}}
opt = DracoSaveOptions()
opt.point_cloud = True
FileFormat.DRACO.encode(Sphere(), "SpherePointCloud.drc", opt)
{{< /highlight >}}

## **Ein Mesh in eine PLY-Datei codieren**

{{< highlight "python" >}}
from aspose.threed.formats import PlySaveOptions

FileFormat.PLY.encode(Sphere(), "Sphere.ply", PlySaveOptions())
{{< /highlight >}}

## **Ein Mesh aus einer PLY-Datei decodieren**

{{< highlight "python" >}}
mesh = FileFormat.PLY.decode("Sphere.ply")
{{< /highlight >}}

## **Ein Mesh als Punktwolke nach PLY exportieren**

Setzen Sie das Flag `point_cloud` auf `PlySaveOptions`, um die Entität als Punktwolke statt als triangulierte Oberfläche zu schreiben:

{{< highlight "python" >}}
opt = PlySaveOptions()
opt.point_cloud = True
FileFormat.PLY.encode(Sphere(), "SpherePointCloud.ply", opt)
{{< /highlight >}}

## **Ein Mesh in eine Punktwolke umwandeln**

Die Methode `PointCloud.from_geometry` erzeugt eine `PointCloud` aus beliebiger Geometrie. Mit einem Dichteargument werden die Dreiecke des Meshes abgetastet — die Dichte ist die Anzahl der Punkte, die pro Einheitsdreieck erzeugt werden, wobei ein Einheitsdreieck das Dreieck mit der größten Fläche im Mesh ist. Dieses Beispiel wandelt ein Box-Mesh in eine Punktwolke aus 84 abgetasteten Punkten um und exportiert sie als Punktwolke nach OBJ:

{{< highlight "python" >}}
from aspose.threed import Scene
from aspose.threed.entities import Box, PointCloud
from aspose.threed.formats import ObjSaveOptions

cloud = PointCloud.from_geometry(Box(1.0, 8.0, 1.0).to_mesh(), 10)
print("Points:", len(cloud.control_points))  # 84

scene = Scene(cloud)
opt = ObjSaveOptions()
opt.point_cloud = True
scene.save("Cloud.obj", opt)
{{< /highlight >}}

## **Eine 3D-Szene als Punktwolke exportieren**

Eine ganze Szene kann über die Eigenschaft `point_cloud` von `ObjSaveOptions` als Punktwolke exportiert werden — die Oberfläche jeder Entität wird in Punkte abgetastet:

{{< highlight "python" >}}
scene = Scene(Sphere())
opt = ObjSaveOptions()
opt.point_cloud = True
scene.save("ScenePointCloud.obj", opt)
{{< /highlight >}}

## **Eine Punktwolke aus XYZ-Dateien importieren**

Das XYZ-Format speichert eine `x y z`-Zeile pro Punkt — das übliche Austauschformat für Laserscans. Aspose.3D lädt eine XYZ-Datei direkt in eine `PointCloud`-Entität und kann sie auch zurückspeichern:

{{< highlight "python" >}}
from aspose import pycore

# Load a point cloud from an XYZ file
scene = Scene.from_file("cloud.xyz")
cloud = pycore.as_of(scene.root_node.child_nodes[0].entity, PointCloud)
print(len(cloud.control_points), "points loaded")

# Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.save("cloud-out.xyz", FileFormat.XYZ)
{{< /highlight >}}
