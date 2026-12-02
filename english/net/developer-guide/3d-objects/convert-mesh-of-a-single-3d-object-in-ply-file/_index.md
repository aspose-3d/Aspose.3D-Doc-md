---
title: Convert Mesh of a single 3D object in PLY file
type: docs
weight: 20
url: /net/convert-mesh-of-a-single-3d-object-in-ply-file/
description: The overloaded Encode members exposed by the PlyFormat class can be used to convert the Mesh of a 3D object to PLY file. The Encode members take the Mesh, output file name and PlySaveOptions objects as parameters. Using the PLY save options, developers can change the name of coordinate components.
---

{{% alert color="primary" %}}

[Aspose.3D for .NET](https://products.aspose.com/3d/net/) API allows developers to convert the Mesh of a single 3D object in the PLY file.

{{% /alert %}}
## **Create a 3D object and save it to PLY file**
The overloaded `Encode` members exposed by the `PlyFormat` class can be used to convert the `Mesh` of a 3D object to PLY file. The `Encode` members take the `Mesh`, output file name and `PlySaveOptions` objects as parameters. Using the PLY save options, developers can change the name of coordinate components.
### **Programming Sample**
This code example creates a 3D Cylinder object, and then encode in the PLY file.

**C#**

{{< highlight java >}}
using Aspose.ThreeD.Formats;

 // Create a cylinder object and save it to ply file

FileFormat.PLY.Encode(new Cylinder(), "cylinder.ply");

/* using Ply save options*/

//Save as binary PLY format, the default value is ASCII

PlySaveOptions opt = new PlySaveOptions(FileContentType.Binary);

//change the components to 's' and 't'

opt.TextureCoordinateComponents = new Tuple<string, string>("s", "t");

//save the mesh

FileFormat.PLY.Encode(new Cylinder(), "cylinder.ply", opt);

{{< /highlight >}}
