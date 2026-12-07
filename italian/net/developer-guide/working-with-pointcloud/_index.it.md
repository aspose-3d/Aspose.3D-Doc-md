---
title: Lavorare con le nuvole di punti
type: docs
weight: 110
url: /it/net/working-with-pointcloud/
description: "Aspose.3D for .NET consente di codificare e decodificare mesh e nuvole di punti con i file Google Draco e PLY, convertire una mesh in una nuvola di punti ed esportare un'intera scena 3D come nuvola di punti."
---

# **Lavorare con le nuvole di punti**

Una nuvola di punti memorizza posizioni 3D senza topologia — nessuno spigolo o faccia, solo punti. Aspose.3D le rappresenta con l'entità `PointCloud` (una sottoclasse di `Geometry` che contiene solo punti di controllo ed elementi vertice) e può produrle e consumarle tramite i formati Google Draco e PLY.

`DracoFormat` e `PlyFormat` lavorano direttamente su un'entità, quindi una mesh può essere codificata o decodificata senza costruire una `Scene`.

## **Codificare una mesh in un file Draco**

Questo esempio di codice codifica direttamente una mesh di sfera in un file Draco, senza costruire una scena:

{{< highlight "csharp" >}}
FileFormat.Draco.Encode(new Sphere(), "Sphere.drc");
{{< /highlight >}}

## **Decodificare una mesh da un file Draco**

Questo esempio di codice decodifica una mesh direttamente da un file Draco, senza costruire una scena:

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.Draco.Decode("Sphere.drc");
{{< /highlight >}}

La decodifica restituisce sempre una `Mesh` — questo vale anche per i file Draco scritti come nuvole di punti, quindi non convertire il risultato in `PointCloud`.

## **Codificare una mesh come nuvola di punti in Draco**

Impostare il flag `PointCloud` su `DracoSaveOptions` per campionare la superficie dell'entità e scrivere il risultato come nuvola di punti:

{{< highlight "csharp" >}}
DracoSaveOptions opt = new DracoSaveOptions();
opt.PointCloud = true;
FileFormat.Draco.Encode(new Sphere(), "SpherePointCloud.drc", opt);
{{< /highlight >}}

## **Codificare una mesh in un file PLY**

{{< highlight "csharp" >}}
FileFormat.PLY.Encode(new Sphere(), "Sphere.ply");
{{< /highlight >}}

## **Decodificare una mesh da un file PLY**

{{< highlight "csharp" >}}
Mesh mesh = (Mesh)FileFormat.PLY.Decode("Sphere.ply");
{{< /highlight >}}

## **Esportare una mesh in PLY come nuvola di punti**

Impostare il flag `PointCloud` su `PlySaveOptions` per scrivere l'entità come nuvola di punti invece che come superficie triangolata:

{{< highlight "csharp" >}}
PlySaveOptions opt = new PlySaveOptions();
opt.PointCloud = true;
FileFormat.PLY.Encode(new Sphere(), "SpherePointCloud.ply", opt);
{{< /highlight >}}

## **Convertire una mesh in una nuvola di punti**

Il metodo `PointCloud.FromGeometry` crea una `PointCloud` da qualsiasi geometria. Con un argomento di densità, i triangoli della mesh vengono campionati — la densità è il numero di punti generati per triangolo unitario, dove il triangolo unitario è il triangolo con la superficie maggiore nella mesh. Questo esempio converte una mesh di box in una nuvola di 84 punti campionati e la esporta in OBJ come nuvola di punti:

{{< highlight "csharp" >}}
PointCloud cloud = PointCloud.FromGeometry(new Box(1, 8, 1).ToMesh(), 10);
Console.WriteLine("Points: " + cloud.ControlPoints.Count); // 84

Scene scene = new Scene(cloud);
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("Cloud.obj", opt);
{{< /highlight >}}

## **Esportare un'intera scena 3D come nuvola di punti**

Un'intera scena può essere esportata come nuvola di punti con la proprietà `PointCloud` di `ObjSaveOptions` — la superficie di ogni entità viene campionata in punti:

{{< highlight "csharp" >}}
Scene scene = new Scene(new Sphere());
ObjSaveOptions opt = new ObjSaveOptions();
opt.PointCloud = true;
scene.Save("ScenePointCloud.obj", opt);
{{< /highlight >}}

## **Importare una nuvola di punti da file XYZ**

Il formato XYZ memorizza un punto `x y z` per riga — è il formato di scambio comune per la scansione laser. Aspose.3D carica un file XYZ direttamente come entità `PointCloud` e può salvarlo nuovamente:

{{< highlight "csharp" >}}
// Load a point cloud from an XYZ file
Scene scene = Scene.FromFile("cloud.xyz");
PointCloud cloud = (PointCloud)scene.RootNode.ChildNodes[0].Entity;
Console.WriteLine("{0} points loaded", cloud.ControlPoints.Count);

// Point clouds can be saved back to XYZ (also available: PCD / PCD binary)
scene.Save("cloud-out.xyz", FileFormat.Xyz);
{{< /highlight >}}
