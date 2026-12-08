---
title: "Utilisation de PointCloud"
type: docs
weight: 150
url: /fr/python-net/working-with-pointcloud/
description: "Aspose.3D for Python via .NET permet d'encoder et de décoder des maillages et des nuages de points avec Google Draco et les fichiers PLY, de convertir un maillage en nuage de points et d'exporter une scène 3D entière en nuage de points."
---

# **Utilisation de PointCloud**

Un nuage de points stocke des positions 3D sans aucune topologie — ni arêtes ni faces, uniquement des points. Aspose.3D les représente avec l'entité `PointCloud` (une sous-classe de `Geometry` ne portant que des points de contrôle et des éléments de sommets), et peut les produire comme les lire via les formats Google Draco et PLY.

`FileFormat.DRACO` et `FileFormat.PLY` agissent directement sur une entité, un maillage peut donc être encodé ou décodé sans construire de `Scene`.

## **Encoder un maillage dans un fichier Draco**

Cet exemple de code encode directement un maillage de sphère dans un fichier Draco, sans construire de scène :

{{< highlight "python" >}}
from aspose.threed import FileFormat
from aspose.threed.entities import Sphere
from aspose.threed.formats import DracoSaveOptions

FileFormat.DRACO.encode(Sphere(), "Sphere.drc", DracoSaveOptions())
{{< /highlight >}}

## **Décoder un maillage depuis un fichier Draco**

Cet exemple de code décode directement un maillage depuis un fichier Draco, sans construire de scène :

{{< highlight "python" >}}
mesh = FileFormat.DRACO.decode("Sphere.drc")
{{< /highlight >}}

Le décodage renvoie toujours un `Mesh` — y compris pour les fichiers Draco écrits sous forme de nuages de points — ne traitez donc pas le résultat comme un `PointCloud`.

## **Encoder un maillage en nuage de points dans Draco**

Définissez le drapeau `point_cloud` sur `DracoSaveOptions` pour échantillonner la surface de l'entité et écrire le résultat sous forme de nuage de points :

{{< highlight "python" >}}
opt = DracoSaveOptions()
opt.point_cloud = True
FileFormat.DRACO.encode(Sphere(), "SpherePointCloud.drc", opt)
{{< /highlight >}}

## **Encoder un maillage dans un fichier PLY**

{{< highlight "python" >}}
from aspose.threed.formats import PlySaveOptions

FileFormat.PLY.encode(Sphere(), "Sphere.ply", PlySaveOptions())
{{< /highlight >}}

## **Décoder un maillage depuis un fichier PLY**

{{< highlight "python" >}}
mesh = FileFormat.PLY.decode("Sphere.ply")
{{< /highlight >}}

## **Exporter un maillage vers PLY sous forme de nuage de points**

Définissez le drapeau `point_cloud` sur `PlySaveOptions` pour écrire l'entité sous forme de nuage de points plutôt que de surface triangulée :

{{< highlight "python" >}}
opt = PlySaveOptions()
opt.point_cloud = True
FileFormat.PLY.encode(Sphere(), "SpherePointCloud.ply", opt)
{{< /highlight >}}

## **Convertir un maillage en nuage de points**

La méthode `PointCloud.from_geometry` crée un `PointCloud` à partir de n'importe quelle géométrie. Avec un argument de densité, les triangles du maillage sont échantillonnés — la densité est le nombre de points générés par triangle unitaire, où un triangle unitaire est le triangle de plus grande surface du maillage. Cet exemple convertit un maillage de boîte en un nuage de 84 points échantillonnés et l'exporte vers OBJ sous forme de nuage de points :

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

## **Exporter une scène 3D sous forme de nuage de points**

Une scène entière peut être exportée sous forme de nuage de points avec la propriété `point_cloud` de `ObjSaveOptions` — la surface de chaque entité est échantillonnée en points :

{{< highlight "python" >}}
scene = Scene(Sphere())
opt = ObjSaveOptions()
opt.point_cloud = True
scene.save("ScenePointCloud.obj", opt)
{{< /highlight >}}

## **Importer un nuage de points depuis des fichiers XYZ**

Le format XYZ stocke une ligne `x y z` par point — c'est le format d'échange courant des scans laser. Aspose.3D charge un fichier XYZ directement dans une entité `PointCloud`, et peut en enregistrer une :

{{< highlight "python" >}}
from aspose import pycore

# Load a point cloud from an XYZ file
scene = Scene.from_file("cloud.xyz")
cloud = pycore.as_of(scene.root_node.child_nodes[0].entity, PointCloud)
print(len(cloud.control_points), "points loaded")

# Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.save("cloud-out.xyz", FileFormat.XYZ)
{{< /highlight >}}
