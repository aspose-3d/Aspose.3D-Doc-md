---
title: "Arbeta med PointCloud"
type: docs
weight: 150
url: /sv/python-net/working-with-pointcloud/
description: "Aspose.3D for Python via .NET låter dig koda och avkoda meshar och punktmoln med Google Draco och PLY-filer, konvertera en mesh till ett punktmoln och exportera en hel 3D-scen som ett punktmoln."
---

# **Arbeta med PointCloud**

Ett punktmoln lagrar 3D-positioner utan någon topologi — inga kanter eller ytor, bara punkter. Aspose.3D representerar dem med entiteten `PointCloud` (en `Geometry`-underklass som bara innehåller kontrollpunkter och vertexelement) och kan både producera och läsa dem via formaten Google Draco och PLY.

`FileFormat.DRACO` och `FileFormat.PLY` arbetar direkt på en entitet, så en mesh kan kodas eller avkodas utan att bygga en `Scene`.

## **Koda en mesh till en Draco-fil**

Detta kodexempel kodar en sfärisk mesh direkt till en Draco-fil, utan att bygga en scen:

{{< highlight "python" >}}
from aspose.threed import FileFormat
from aspose.threed.entities import Sphere
from aspose.threed.formats import DracoSaveOptions

FileFormat.DRACO.encode(Sphere(), "Sphere.drc", DracoSaveOptions())
{{< /highlight >}}

## **Avkoda en mesh från en Draco-fil**

Detta kodexempel avkodar en mesh direkt från en Draco-fil, utan att bygga en scen:

{{< highlight "python" >}}
mesh = FileFormat.DRACO.decode("Sphere.drc")
{{< /highlight >}}

Avkodning returnerar alltid en `Mesh` — detta gäller även Draco-filer som skrevs som punktmoln, så behandla inte resultatet som ett `PointCloud`.

## **Koda en mesh som ett punktmoln i Draco**

Ställ in flaggan `point_cloud` på `DracoSaveOptions` för att sampla entitetens yta och skriva resultatet som ett punktmoln:

{{< highlight "python" >}}
opt = DracoSaveOptions()
opt.point_cloud = True
FileFormat.DRACO.encode(Sphere(), "SpherePointCloud.drc", opt)
{{< /highlight >}}

## **Koda en mesh till en PLY-fil**

{{< highlight "python" >}}
from aspose.threed.formats import PlySaveOptions

FileFormat.PLY.encode(Sphere(), "Sphere.ply", PlySaveOptions())
{{< /highlight >}}

## **Avkoda en mesh från en PLY-fil**

{{< highlight "python" >}}
mesh = FileFormat.PLY.decode("Sphere.ply")
{{< /highlight >}}

## **Exportera en mesh till PLY som ett punktmoln**

Ställ in flaggan `point_cloud` på `PlySaveOptions` för att skriva entiteten som ett punktmoln i stället för en triangulerad yta:

{{< highlight "python" >}}
opt = PlySaveOptions()
opt.point_cloud = True
FileFormat.PLY.encode(Sphere(), "SpherePointCloud.ply", opt)
{{< /highlight >}}

## **Konvertera en mesh till ett punktmoln**

Metoden `PointCloud.from_geometry` skapar ett `PointCloud` från valfri geometri. Med ett densitetsargument samplas meshens trianglar — densiteten är antalet punkter som genereras per enhetstriangel, där en enhetstriangel är triangeln med den största arean i meshen. Detta exempel konverterar en lådmesh till ett punktmoln med 84 sampelde punkter och exporterar det till OBJ som ett punktmoln:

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

## **Exportera en 3D-scen som ett punktmoln**

En hel scen kan exporteras som ett punktmoln med egenskapen `point_cloud` på `ObjSaveOptions` — varje entitets yta samplas till punkter:

{{< highlight "python" >}}
scene = Scene(Sphere())
opt = ObjSaveOptions()
opt.point_cloud = True
scene.save("ScenePointCloud.obj", opt)
{{< /highlight >}}

## **Importera ett punktmoln från XYZ-filer**

XYZ-formatet lagrar en `x y z`-rad per punkt — det vanliga utbytesformatet för laserskanningar. Aspose.3D läser in en XYZ-fil direkt som en `PointCloud`-entitet och kan spara en tillbaka:

{{< highlight "python" >}}
from aspose import pycore

# Load a point cloud from an XYZ file
scene = Scene.from_file("cloud.xyz")
cloud = pycore.as_of(scene.root_node.child_nodes[0].entity, PointCloud)
print(len(cloud.control_points), "points loaded")

# Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.save("cloud-out.xyz", FileFormat.XYZ)
{{< /highlight >}}
