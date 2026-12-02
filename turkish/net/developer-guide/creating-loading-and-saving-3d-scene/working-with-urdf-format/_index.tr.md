---
title: URDF Formatıyla Çalışmak
type: docs
weight: 122
url: /tr/net/working-with-urdf-format/
description: "Aspose.3D for .NET, ROS ve robotik simülatörlerinin robotları tanımlamak için kullandığı URDF (Unified Robot Description Format) dosyalarını içe ve dışa aktarabilir."
---

{% alert color="primary" %}

Bu özellik 26.8 veya daha yeni sürümlerde desteklenir.

{% /alert %}
# **URDF nedir?**
URDF (Unified Robot Description Format), ROS ile Gazebo gibi robotik simülatörlerin robotları tanımlamak için kullandığı bir XML formatıdır: bağlantıları, eklemleri ve bunlara bağlı geometriyi içerir. Bir URDF dosyasını içe aktardığınızda glTF, FBX veya desteklenen herhangi bir biçime dönüştürebileceğiniz normal bir Aspose.3D sahnesi elde edersiniz.

# **URDF dosya formatını açmak**
Aspose.3D her bağlantının `<visual>` geometrisini içe aktarır. Robotların fizik simülasyonu için kullandığı `<collision>` geometrisini de içe aktarmak için `UrdfLoadOptions.LoadCollisionGeometry` değerini `true` yapın.

{{< highlight "csharp" >}}
using Aspose.ThreeD.Formats;
// Create a new scene
var scene = new Scene();
// Build a simple robot link
var link = scene.RootNode.CreateChildNode("link1");
link.Entity = new Box();
// Save the scene as URDF file
scene.Save("output.urdf", FileFormat.URDF);

// Load it back with URDF options
var loadOptions = new UrdfLoadOptions();
// Load collision geometry from the URDF file
loadOptions.LoadCollisionGeometry = true;
var loaded = new Scene();
loaded.Open("output.urdf", loadOptions);
{{< /highlight >}}

# **URDF formatında kaydetmek**
Sahneler `URDF` dosya formatıyla URDF'ye aktarılır. Geometrisi mesh olan bağlantılar URDF dosyasının yanına ayrı mesh dosyaları olarak yazılır — `UrdfSaveOptions.MeshFormat` özelliği kullanılacak mesh formatını seçer, `Indented` ise girintili XML çıktısını etkinleştirir.

{{< highlight "csharp" >}}
using Aspose.ThreeD.Formats;
// Load the scene to save
var scene = Scene.FromFile("output.urdf");
// Save with options: pretty-printed XML, meshes exported as OBJ
var saveOptions = new UrdfSaveOptions();
saveOptions.Indented = true;
saveOptions.MeshFormat = FileFormat.WavefrontOBJ;
scene.Save("output_indented.urdf", saveOptions);
{{< /highlight >}}

`link1` adlı, geometrisi mesh olan bir bağlantı içeren sahne için bu, dışa aktarılan meshe atıf yapan bir URDF dosyası üretir:

{{< highlight "xml" >}}
<?xml version="1.0" encoding="utf-8"?>
<robot name="RootNode">
  <link name="link1">
    <visual>
      <geometry>
        <mesh filename="link1_visual0.obj" />
      </geometry>
    </visual>
  </link>
</robot>
{{< /highlight >}}
