---
title: "Lavorare con PointCloud"
type: docs
weight: 150
url: /it/python-net/working-with-pointcloud/
description: "Aspose.3D for Python via .NET consente di codificare e decodificare mesh e nuvole di punti con Google Draco e file PLY, convertire una mesh in una nuvola di punti ed esportare un'intera scena 3D come nuvola di punti."
---

# **Lavorare con PointCloud**

Una nuvola di punti memorizza posizioni 3D senza alcuna topologia — niente spigoli o facce, solo punti. Aspose.3D le rappresenta con l'entità `PointCloud` (una sottoclasse di `Geometry` che contiene solo punti di controllo ed elementi vertice), e può produrle e leggerle attraverso i formati Google Draco e PLY.

`FileFormat.DRACO` e `FileFormat.PLY` agiscono direttamente su un'entità, quindi una mesh può essere codificata o decodificata senza costruire una `Scene`.

## **Codificare una mesh in un file Draco**

Questo esempio di codice codifica direttamente una mesh di sfera in un file Draco, senza costruire una scena:

{{< highlight "python" >}}
from aspose.threed import FileFormat
from aspose.threed.entities import Sphere
from aspose.threed.formats import DracoSaveOptions

FileFormat.DRACO.encode(Sphere(), "Sphere.drc", DracoSaveOptions())
{{< /highlight >}}

## **Decodificare una mesh da un file Draco**

Questo esempio di codice decodifica direttamente una mesh da un file Draco, senza costruire una scena:

{{< highlight "python" >}}
mesh = FileFormat.DRACO.decode("Sphere.drc")
{{< /highlight >}}

La decodifica restituisce sempre un `Mesh` — questo vale anche per i file Draco scritti come nuvole di punti — quindi non trattare il risultato come un `PointCloud`.

## **Codificare una mesh come nuvola di punti in Draco**

Impostare il flag `point_cloud` su `DracoSaveOptions` per campionare la superficie dell'entità e scrivere il risultato come nuvola di punti:

{{< highlight "python" >}}
opt = DracoSaveOptions()
opt.point_cloud = True
FileFormat.DRACO.encode(Sphere(), "SpherePointCloud.drc", opt)
{{< /highlight >}}

## **Codificare una mesh in un file PLY**

{{< highlight "python" >}}
from aspose.threed.formats import PlySaveOptions

FileFormat.PLY.encode(Sphere(), "Sphere.ply", PlySaveOptions())
{{< /highlight >}}

## **Decodificare una mesh da un file PLY**

{{< highlight "python" >}}
mesh = FileFormat.PLY.decode("Sphere.ply")
{{< /highlight >}}

## **Esportare una mesh in PLY come nuvola di punti**

Impostare il flag `point_cloud` su `PlySaveOptions` per scrivere l'entità come nuvola di punti invece che come superficie triangolata:

{{< highlight "python" >}}
opt = PlySaveOptions()
opt.point_cloud = True
FileFormat.PLY.encode(Sphere(), "SpherePointCloud.ply", opt)
{{< /highlight >}}

## **Convertire una mesh in una nuvola di punti**

Il metodo `PointCloud.from_geometry` crea un `PointCloud` da qualsiasi geometria. Con un argomento di densità, i triangoli della mesh vengono campionati — la densità è il numero di punti generati per triangolo unitario, dove un triangolo unitario è il triangolo con la superficie più grande nella mesh. Questo esempio converte una mesh a box in una nuvola di punti di 84 punti campionati e la esporta in OBJ come nuvola di punti:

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

## **Esportare una scena 3D come nuvola di punti**

Un'intera scena può essere esportata come nuvola di punti con la proprietà `point_cloud` di `ObjSaveOptions` — la superficie di ogni entità viene campionata in punti:

{{< highlight "python" >}}
scene = Scene(Sphere())
opt = ObjSaveOptions()
opt.point_cloud = True
scene.save("ScenePointCloud.obj", opt)
{{< /highlight >}}

## **Importare una nuvola di punti da file XYZ**

Il formato XYZ memorizza una riga `x y z` per punto — il formato di scambio comune per le scansioni laser. Aspose.3D carica un file XYZ direttamente in un'entità `PointCloud` e può salvarne una:

{{< highlight "python" >}}
from aspose import pycore

# Load a point cloud from an XYZ file
scene = Scene.from_file("cloud.xyz")
cloud = pycore.as_of(scene.root_node.child_nodes[0].entity, PointCloud)
print(len(cloud.control_points), "points loaded")

# Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.save("cloud-out.xyz", FileFormat.XYZ)
{{< /highlight >}}
