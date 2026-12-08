---
title: "Trabajar con PointCloud"
type: docs
weight: 150
url: /es/python-net/working-with-pointcloud/
description: "Aspose.3D for Python via .NET permite codificar y decodificar mallas y nubes de puntos con Google Draco y archivos PLY, convertir una malla en una nube de puntos y exportar una escena 3D completa como nube de puntos."
---

# **Trabajar con PointCloud**

Una nube de puntos almacena posiciones 3D sin ninguna topología — sin aristas ni caras, solo puntos. Aspose.3D las representa con la entidad `PointCloud` (una subclase de `Geometry` que contiene solo puntos de control y elementos de vértices), y puede producirlas y leerlas a través de los formatos Google Draco y PLY.

`FileFormat.DRACO` y `FileFormat.PLY` actúan directamente sobre una entidad, por lo que una malla puede codificarse o decodificarse sin construir una `Scene`.

## **Codificar una malla en un archivo Draco**

Este ejemplo de código codifica directamente una malla de esfera en un archivo Draco, sin construir una escena:

{{< highlight "python" >}}
from aspose.threed import FileFormat
from aspose.threed.entities import Sphere
from aspose.threed.formats import DracoSaveOptions

FileFormat.DRACO.encode(Sphere(), "Sphere.drc", DracoSaveOptions())
{{< /highlight >}}

## **Decodificar una malla desde un archivo Draco**

Este ejemplo de código decodifica directamente una malla desde un archivo Draco, sin construir una escena:

{{< highlight "python" >}}
mesh = FileFormat.DRACO.decode("Sphere.drc")
{{< /highlight >}}

La decodificación siempre devuelve un `Mesh` — esto incluye archivos Draco escritos como nubes de puntos — así que no trate el resultado como un `PointCloud`.

## **Codificar una malla como nube de puntos en Draco**

Establezca el indicador `point_cloud` en `DracoSaveOptions` para muestrear la superficie de la entidad y escribir el resultado como una nube de puntos:

{{< highlight "python" >}}
opt = DracoSaveOptions()
opt.point_cloud = True
FileFormat.DRACO.encode(Sphere(), "SpherePointCloud.drc", opt)
{{< /highlight >}}

## **Codificar una malla en un archivo PLY**

{{< highlight "python" >}}
from aspose.threed.formats import PlySaveOptions

FileFormat.PLY.encode(Sphere(), "Sphere.ply", PlySaveOptions())
{{< /highlight >}}

## **Decodificar una malla desde un archivo PLY**

{{< highlight "python" >}}
mesh = FileFormat.PLY.decode("Sphere.ply")
{{< /highlight >}}

## **Exportar una malla a PLY como nube de puntos**

Establezca el indicador `point_cloud` en `PlySaveOptions` para escribir la entidad como una nube de puntos en lugar de una superficie triangulada:

{{< highlight "python" >}}
opt = PlySaveOptions()
opt.point_cloud = True
FileFormat.PLY.encode(Sphere(), "SpherePointCloud.ply", opt)
{{< /highlight >}}

## **Convertir una malla en una nube de puntos**

El método `PointCloud.from_geometry` crea una `PointCloud` a partir de cualquier geometría. Con un argumento de densidad, los triángulos de la malla se muestrean — la densidad es el número de puntos generados por triángulo unitario, donde un triángulo unitario es el triángulo con la mayor área superficial en la malla. Este ejemplo convierte una malla de caja en una nube de puntos de 84 puntos muestreados y la exporta a OBJ como nube de puntos:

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

## **Exportar una escena 3D como nube de puntos**

Una escena completa puede exportarse como nube de puntos con la propiedad `point_cloud` de `ObjSaveOptions` — la superficie de cada entidad se muestrea en puntos:

{{< highlight "python" >}}
scene = Scene(Sphere())
opt = ObjSaveOptions()
opt.point_cloud = True
scene.save("ScenePointCloud.obj", opt)
{{< /highlight >}}

## **Importar una nube de puntos desde archivos XYZ**

El formato XYZ almacena una línea `x y z` por punto — el formato de intercambio común para escaneos láser. Aspose.3D carga un archivo XYZ directamente en una entidad `PointCloud`, y puede guardar una de vuelta:

{{< highlight "python" >}}
from aspose import pycore

# Load a point cloud from an XYZ file
scene = Scene.from_file("cloud.xyz")
cloud = pycore.as_of(scene.root_node.child_nodes[0].entity, PointCloud)
print(len(cloud.control_points), "points loaded")

# Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.save("cloud-out.xyz", FileFormat.XYZ)
{{< /highlight >}}
