---
title: Arbeta med punktmoln
type: docs
weight: 110
url: /sv/net/working-with-pointcloud/
description: "Aspose.3D for .NET låter dig koda och avkoda meshar och punktmoln med Google Draco- och PLY-filer, konvertera en mesh till ett punktmoln och exportera en hel 3D-scen som ett punktmoln."
---

# **Arbeta med punktmoln**

Ett punktmoln lagrar 3D-positioner utan topologi — inga kanter eller ytor, bara punkter. Aspose.3D representerar dem med entiteten `PointCloud` (en `Geometry`-underklass som bara innehåller kontrollpunkter och vertexelement) och kan både producera och läsa dem via formaten Google Draco och PLY.

`DracoFormat` och `PlyFormat` arbetar direkt på en entitet, så ett mesh kan kodas och avkodas utan att bygga en `Scene`.

## **Koda en mesh till en Draco-fil**

Detta kodexempel kodar en sfär-mesh direkt till en Draco-fil, utan att bygga en scen:

{{< highlight "csharp" >}}
FileFormat.Draco.Encode(new Sphere(), "Sphere.drc");
{{< /highlight >}}

## **Avkoda en mesh från en Draco-fil**

Detta kodexempel avkodar en mesh direkt från en Draco-fil, utan att bygga en scen:

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.Draco.Decode("Sphere.drc");
{{< /highlight >}}

Avkodningen returnerar alltid en `Mesh` — det gäller även Draco-filer som skrivits som punktmoln, så konvertera inte resultatet till `PointCloud`.

## **Koda en mesh som punktmoln i Draco**

Ställ in flaggan `PointCloud` på `DracoSaveOptions` för att sampla entitetens yta och skriva resultatet som punktmoln:

{{< highlight "csharp" >}}
DracoSaveOptions opt = new DracoSaveOptions();
opt.PointCloud = true;
FileFormat.Draco.Encode(new Sphere(), "SpherePointCloud.drc", opt);
{{< /highlight >}}

## **Koda en mesh till en PLY-fil**

{{< highlight "csharp" >}}
FileFormat.PLY.Encode(new Sphere(), "Sphere.ply");
{{< /highlight >}}

## **Avkoda en mesh från en PLY-fil**

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.PLY.Decode("Sphere.ply");
{{< /highlight >}}

## **Exportera en mesh till PLY som punktmoln**

Ställ in flaggan `PointCloud` på `PlySaveOptions` för att skriva entiteten som punktmoln istället för en triangulerad yta:

{{< highlight "csharp" >}}
PlySaveOptions opt = new PlySaveOptions();
opt.PointCloud = true;
FileFormat.PLY.Encode(new Sphere(), "SpherePointCloud.ply", opt);
{{< /highlight >}}

## **Konvertera en mesh till ett punktmoln**

Metoden `PointCloud.FromGeometry` skapar ett `PointCloud` från vilken geometri som helst. Med ett densitetsargument samplas meshens trianglar — densiteten är antalet punkter som genereras per enhetstriangel, där en enhetstriangel är triangeln med störst yta i meshen. Detta exempel konverterar en box-mesh till ett punktmoln med 84 samplade punkter och exporterar det till OBJ som punktmoln:

{{< highlight "csharp" >}}
PointCloud cloud = PointCloud.FromGeometry(new Box(1, 8, 1).ToMesh(), 10);
Console.WriteLine("Points: " + cloud.ControlPoints.Count); // 84

Scene scene = new Scene(cloud);
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("Cloud.obj", opt);
{{< /highlight >}}

## **Exportera en hel 3D-scen som punktmoln**

En hel scen kan exporteras som punktmoln med egenskapen `PointCloud` på `ObjSaveOptions` — varje entitets yta samplas till punkter:

{{< highlight "csharp" >}}
Scene scene = new Scene(new Sphere());
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("ScenePointCloud.obj", opt);
{{< /highlight >}}

## **Importera ett punktmoln från XYZ-filer**

XYZ-formatet lagrar en `x y z`-punkt per rad — det vanliga utbytesformatet för laserskanningar. Aspose.3D läser en XYZ-fil direkt som en `PointCloud`-entitet och kan spara den tillbaka:

{{< highlight "csharp" >}}
// Load a point cloud from an XYZ file
Scene scene = Scene.FromFile("cloud.xyz");
PointCloud cloud = (PointCloud)scene.RootNode.ChildNodes[0].Entity;
Console.WriteLine("{0} points loaded", cloud.ControlPoints.Count);

// Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.Save("cloud-out.xyz", FileFormat.Xyz);
{{< /highlight >}}
