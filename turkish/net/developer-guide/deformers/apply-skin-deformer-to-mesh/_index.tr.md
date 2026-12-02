---
title: Bir mesh'e skin deformer uygulamak
type: docs
weight: 10
url: /tr/net/apply-skin-deformer-to-mesh/
description: "Aspose.3D for .NET, bir SkinDeformer ile mesh'i bir iskelete bağlamanızı sağlar — her kemik, blend ağırlıkları aracılığıyla mesh'in kontrol noktalarının bir alt kümesini kontrol eder ve bu, iskelet animasyonunu mümkün kılar."
---

# **Bir mesh'e skin deformer uygulamak**
İskelet animasyonu, bir mesh'i bir iskelete bağlayarak çalışır: bir `SkinDeformer`, mesh'in kontrol noktalarını bir veya daha fazla kemiğe bağlar ve kemik düğümlerini hareket ettirmek, onların etkilediği mesh kısımlarını kaydırır.

Deformer'daki her `Bone`, `Node` özelliği aracılığıyla sahnedeki bir `Node` ile — kemik düğümüyle — ilişkilidir. Geometrinin her kontrol noktası birden fazla kemiğe bağlanabilir; kontrol noktası başına blend ağırlıkları, her kemiğin o noktayı ne kadar etkilediğini tanımlar.

# **Skinli bir mesh oluşturmak**
Bu kod örneği uzun bir kutu mesh oluşturur, iki kemikli bir iskelet kurar ve mesh'in alt yarısını ilk kemiğe, üst yarısını ikinci kemiğe bağlar:

{{< highlight "csharp" >}}
using Aspose.ThreeD.Deformers;
// Create a scene with a tall box mesh
var scene = new Scene();
var mesh = new Box(1, 8, 1).ToMesh();

// Skeleton: bone1 at the root, bone2 as its child
var bone1Node = scene.RootNode.CreateChildNode("bone1");
var bone2Node = bone1Node.CreateChildNode("bone2");

// Create the skin deformer, each bone is linked to a skeleton node
var skin = new SkinDeformer("skin");
var bone1 = new Bone("bone1");
bone1.Node = bone1Node;
var bone2 = new Bone("bone2");
bone2.Node = bone2Node;
skin.Bones.Add(bone1);
skin.Bones.Add(bone2);

// Blend weights per control point: lower half follows bone1, upper half follows bone2
for (int i = 0; i < mesh.ControlPoints.Count; i++)
{
    var cp = mesh.ControlPoints[i];
    double weight = cp.Y >= 0 ? 1.0 : 0.0;
    bone1.SetWeight(i, 1.0 - weight);
    bone2.SetWeight(i, weight);
}

// Attach the deformer to the mesh and add the mesh to the scene
mesh.Deformers.Add(skin);
scene.RootNode.CreateChildNode("skinned-box", mesh);

// Save to FBX, the skin and its bones are written as deformer clusters
scene.Save("skinned.fbx", FileFormat.FBX7400ASCII);
{{< /highlight >}}

# **Kemikleri animasyonlu hale getirmek**
Kemikler sıradan sahne düğümleridir, bu nedenle diğer tüm düğümler gibi anahtar kare animasyonuyla animasyonlu hale getirilebilir — bir kemik düğümünün dönüşümünü animasyonlu yapmak skinli mesh'i deforme eder, bkz. [3D belgesine animasyon özelliği ekleme ve hedef kamera kurma](/3d/tr/net/add-animation-property-and-setup-target-camera-in-3d-document/).

# **Dosya formatları hakkındaki notlar**
Skin, FBX üzerinden her iki yönde de çalışır; her kemik bir deformer kümesi olarak yazılır.

{% alert color="primary" %}

glTF 2.0 dışa aktarıcısı şu anda skin yazmamaktadır — `SkinDeformer` içeren bir sahnenin glTF 2.0 olarak kaydedilmesi yalnızca geometriyi korur ve uyarı vermez. İskelete glTF'de ihtiyacınız varsa şimdilik FBX olarak dışa aktarın ve harici bir araçla dönüştürün.

{% /alert %}
