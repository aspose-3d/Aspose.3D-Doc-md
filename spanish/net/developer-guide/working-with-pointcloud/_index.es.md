---
title: Trabajar con nubes de puntos
type: docs
weight: 110
url: /es/net/working-with-pointcloud/
description: "Aspose.3D for .NET permite codificar y decodificar mallas y nubes de puntos con archivos Google Draco y PLY, convertir una malla en una nube de puntos y exportar una escena 3D completa como nube de puntos."
---

# **Trabajar con nubes de puntos**

Una nube de puntos almacena posiciones 3D sin topología — sin aristas ni caras, solo puntos. Aspose.3D las representa con la entidad `PointCloud` (una subclase de `Geometry` que contiene solo puntos de control y elementos de vértice) y puede producirlas y consumirlas mediante los formatos Google Draco y PLY.

`DracoFormat` y `PlyFormat` trabajan directamente sobre una entidad, por lo que una malla puede codificarse o decodificarse sin construir una `Scene`.

## **Codificar una malla en un archivo Draco**

Este ejemplo de código codifica una malla de esfera directamente en un archivo Draco, sin construir una escena:

{{< highlight "csharp" >}}
FileFormat.Draco.Encode(new Sphere(), "Sphere.drc");
{{< /highlight >}}

## **Decodificar una malla desde un archivo Draco**

Este ejemplo de código decodifica una malla directamente desde un archivo Draco, sin construir una escena:

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.Draco.Decode("Sphere.drc");
{{< /highlight >}}

La decodificación siempre devuelve una `Mesh` — esto incluye archivos Draco escritos como nubes de puntos, así que no convierta el resultado a `PointCloud`.

## **Codificar una malla como nube de puntos en Draco**

Establezca la propiedad `PointCloud` de `DracoSaveOptions` para muestrear la superficie de la entidad y escribir el resultado como nube de puntos:

{{< highlight "csharp" >}}
DracoSaveOptions opt = new DracoSaveOptions();
opt.PointCloud = true;
FileFormat.Draco.Encode(new Sphere(), "SpherePointCloud.drc", opt);
{{< /highlight >}}

## **Codificar una malla en un archivo PLY**

{{< highlight "csharp" >}}
FileFormat.PLY.Encode(new Sphere(), "Sphere.ply");
{{< /highlight >}}

## **Decodificar una malla desde un archivo PLY**

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.PLY.Decode("Sphere.ply");
{{< /highlight >}}

## **Exportar una malla a PLY como nube de puntos**

Establezca la propiedad `PointCloud` de `PlySaveOptions` para escribir la entidad como nube de puntos en lugar de una superficie triangulada:

{{< highlight "csharp" >}}
PlySaveOptions opt = new PlySaveOptions();
opt.PointCloud = true;
FileFormat.PLY.Encode(new Sphere(), "SpherePointCloud.ply", opt);
{{< /highlight >}}

## **Convertir una malla en una nube de puntos**

El método `PointCloud.FromGeometry` crea una `PointCloud` a partir de cualquier geometría. Con un argumento de densidad se muestrean los triángulos de la malla — la densidad es el número de puntos generados por triángulo unidad, donde el triángulo unidad es el de mayor superficie de la malla. Este ejemplo convierte una malla de caja en una nube de 84 puntos muestreados y la exporta a OBJ como nube de puntos:

{{< highlight "csharp" >}}
PointCloud cloud = PointCloud.FromGeometry(new Box(1, 8, 1).ToMesh(), 10);
Console.WriteLine("Points: " + cloud.ControlPoints.Count); // 84

Scene scene = new Scene(cloud);
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("Cloud.obj", opt);
{{< /highlight >}}

## **Exportar una escena 3D completa como nube de puntos**

Una escena completa puede exportarse como nube de puntos con la propiedad `PointCloud` de `ObjSaveOptions` — la superficie de cada entidad se muestrea en puntos:

{{< highlight "csharp" >}}
Scene scene = new Scene(new Sphere());
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("ScenePointCloud.obj", opt);
{{< /highlight >}}

## **Importar una nube de puntos desde archivos XYZ**

El formato XYZ almacena un punto `x y z` por línea — es el formato de intercambio común para escaneos láser. Aspose.3D carga un archivo XYZ directamente como entidad `PointCloud` y también puede guardarlo:

{{< highlight "csharp" >}}
// Load a point cloud from an XYZ file
Scene scene = Scene.FromFile("cloud.xyz");
PointCloud cloud = (PointCloud)scene.RootNode.ChildNodes[0].Entity;
Console.WriteLine("{0} points loaded", cloud.ControlPoints.Count);

// Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.Save("cloud-out.xyz", FileFormat.Xyz);
{{< /highlight >}}
